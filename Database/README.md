# База даних і сховище

Тут усе, що стосується структури: основна база `PolyclinicOLTP` (етап 1) і сховище `PolyclinicDW` (частина етапу 3).

| Файл | Що робить |
|---|---|
| `CREATE_DATABASE.sql` | створює базу `PolyclinicOLTP` |
| `CREATE_TABLES.sql` | 11 таблиць |
| `CREATE_CONSTRAINTS.sql` | 18 DEFAULT, 11 UNIQUE (з них 2 фільтровані індекси), 23 CHECK, 13 FOREIGN KEY, 10 звичайних індексів |
| `CREATE_TRIGGERS.sql` | 7 тригерів |
| `CREATE_PROCEDURES.sql` | 3 функції і 5 процедур |
| `CREATE_DW.sql` | сховище `PolyclinicDW` |
| `RUN_ETL_PIPELINE.sql` | процедури `etl.*`, які використовує SSIS |
| `VERIFY_DW.sql` | перевірка сховища, 42 тести |

Запускати в тому ж порядку. Між `CREATE_PROCEDURES.sql` і `CREATE_DW.sql` треба згенерувати дані (папка [DataGeneration](../DataGeneration/)), а `VERIFY_DW.sql` виконувати вже після завантаження через SSIS.

## Предметна область

Пацієнт приходить до лікаря на прийом. За один візит лікар ставить один або кілька діагнозів за МКХ-10 і, якщо треба, виписує рецепти. Частина ліків протипоказана при певних хворобах, а ще в пацієнта може бути алергія, тому кожен рецепт перевіряється.

Основні правила і де вони реалізовані:

| Правило | Де |
|---|---|
| Не можна виписати ліки, на які в пацієнта алергія або які абсолютно протипоказані при його хворобі | `TR_Prescriptions_CheckContraindications` |
| Візит не може бути раніше народження пацієнта чи прийому лікаря на роботу, до звільненого лікаря записатись не можна | `TR_Visits_ValidateBusinessRules` |
| Діагноз не може бути раніше візиту | `TR_Diagnoses_ValidateBusinessRules` |
| В одному візиті тільки один основний діагноз, і хвороби не повторюються | `UX_Diagnoses_OnePrimaryPerVisit`, `UQ_Diagnoses_Visit_Disease` |
| Поки лікування «В процесі», дати одужання немає | `CK_Diagnoses_OutcomeRecovery` |
| У працюючого лікаря немає дати звільнення, у звільненого вона є | `CK_Doctors_ActiveStatus`, `CK_Doctors_DismissalDate` |

Вартість прийому в таблиці не зберігається, бо вона залежить від тривалості та ставки спеціальності (інакше порушилась би 3НФ). Її рахує функція `ufn_CalculateVisitCost`, а для безкоштовних прийомів НСЗУ вона повертає 0.

## ER-діаграма

```mermaid
erDiagram
    Departments ||--o{ Doctors : "має"
    Specialties ||--o{ Doctors : "спеціальність"
    Specialties ||--o{ Diseases : "профільна"
    Patients ||--o{ Visits : "звертається"
    Doctors ||--o{ Visits : "приймає"
    Visits ||--|{ Diagnoses : "містить"
    Diseases ||--o{ Diagnoses : "діагноз"
    Diagnoses ||--o{ Prescriptions : "призначення"
    Medications ||--o{ Prescriptions : "препарат"
    Medications ||--o{ MedicationDiseaseContraindications : ""
    Diseases ||--o{ MedicationDiseaseContraindications : "протипоказання"
    Patients ||--o{ PatientContraindications : "алергії"
    Medications ||--o{ PatientContraindications : ""

    Departments { int DepartmentID PK
        nvarchar DepartmentName
        tinyint FloorNumber }
    Specialties { int SpecialtyID PK
        nvarchar SpecialtyName
        tinyint StandardConsultMinutes
        decimal HourlyRate }
    Doctors { int DoctorID PK
        int DepartmentID FK
        int SpecialtyID FK
        varchar LicenseNumber UK
        nvarchar QualificationCategory
        date HireDate
        date DismissalDate
        bit IsActive }
    Patients { int PatientID PK
        varchar MedicalCardNumber UK
        char TaxCode UK
        date BirthDate
        char Gender
        nvarchar DistrictName
        nvarchar AddressLine }
    Diseases { int DiseaseID PK
        varchar ICD10Code UK
        nvarchar DiseaseName
        nvarchar DiseaseCategory
        bit IsChronic
        int ProfileSpecialtyID FK }
    Medications { int MedicationID PK
        varchar RegistrationCode UK
        nvarchar TradeName
        nvarchar ActiveSubstance
        nvarchar PharmacologicalGroup
        decimal UnitPrice }
    Visits { bigint VisitID PK
        int PatientID FK
        int DoctorID FK
        datetime2 VisitDateTime
        nvarchar VisitType
        smallint DurationMinutes
        bit IsFreeNSZU }
    Diagnoses { bigint DiagnosisID PK
        bigint VisitID FK
        int DiseaseID FK
        bit IsPrimary
        nvarchar Severity
        nvarchar TreatmentOutcome
        date RecoveryDate
        smallint SickLeaveDays }
    Prescriptions { bigint PrescriptionID PK
        bigint DiagnosisID FK
        int MedicationID FK
        smallint DurationDays
        tinyint QuantityPackages }
    MedicationDiseaseContraindications { int ContraindicationID PK
        int MedicationID FK
        int DiseaseID FK
        nvarchar SeverityLevel }
    PatientContraindications { int PatientContraID PK
        int PatientID FK
        int MedicationID FK
        nvarchar ReactionType }
```

Зв'язки «препарат і хвороба» та «пацієнт і препарат» типу багато до багатьох, тому для них є окремі таблиці протипоказань.

## Індекси, функції, процедури

Індекси зроблені під запити, які найчастіше потрібні звітам: пошук візитів за датою і лікарем, візити одного пацієнта, діагнози за хворобою, рецепти за діагнозом. Наскільки вони допомагають, можна побачити в розділі 5 скрипта `DataGeneration/VERIFY_DATA.sql`: там той самий запит виконується з індексом і без нього.

Функції:
- `ufn_GetPatientAge` рахує вік пацієнта
- `ufn_CalculateVisitCost` рахує вартість прийому
- `ufn_GetPatientContraindicatedMedications` повертає список ліків, які пацієнту не можна

Процедури:
- `usp_RegisterVisitAndDiagnosis` записує візит разом з діагнозом
- `usp_PrescribeMedication` виписує рецепт
- `usp_CloseDiagnosisCase` закриває випадок (результат лікування і дата одужання)
- `usp_GetDoctorMonthlyWorkload` показує завантаженість лікаря за місяць
- `usp_GetPatientMedicalHistory` показує історію хвороби пацієнта

## Сховище

Сховище побудоване за схемою «зірка».

```mermaid
erDiagram
    DimDate ||--o{ FactVisits : "дата візиту / дата результату"
    DimPatient ||--o{ FactVisits : ""
    DimDoctor ||--o{ FactVisits : ""
    DimDisease ||--o{ FactVisits : ""
    DimAgeGroup ||--o{ FactVisits : ""
    DimClinicalOutcome ||--o{ FactVisits : ""
    DimDate ||--o{ FactPrescriptions : ""
    DimPatient ||--o{ FactPrescriptions : ""
    DimDoctor ||--o{ FactPrescriptions : ""
    DimDisease ||--o{ FactPrescriptions : ""
    DimMedication ||--o{ FactPrescriptions : ""
    DimAgeGroup ||--o{ FactPrescriptions : ""
    DimDoctor ||--o{ FactDoctorMonthlySummary : ""
    DimDate ||--o{ FactDoctorMonthlySummary : "місяць"

    FactVisits { bigint VisitFactKey PK
        nvarchar SourceSystem "OLTP або BRANCH2"
        tinyint VisitCount
        smallint DurationMinutes
        decimal ConsultationCostUAH
        decimal ConsultationCostEUR
        smallint TreatmentDurationDays
        smallint SickLeaveDays
        tinyint IsRecoveredFlag }
    FactPrescriptions { bigint PrescriptionFactKey PK
        tinyint QuantityPackages
        smallint CourseDurationDays
        decimal TotalMedicationCostUAH
        decimal SubsidizedAmountUAH
        decimal PatientPaidUAH }
    FactDoctorMonthlySummary { int SummaryKey PK
        int TotalVisitsCount
        int UniquePatientsCount
        decimal AvgVisitDurationMinutes
        decimal TotalRevenueUAH
        tinyint WorkingDaysInMonth }
    DimPatient { int PatientKey PK
        int PatientID_Source
        date ValidFrom "SCD2"
        date ValidTo
        bit IsCurrent }
    DimDoctor { int DoctorKey PK
        int DoctorID_Source
        date ValidFrom "SCD2"
        date ValidTo
        bit IsCurrent }
```

| Таблиця | Що в ній |
|---|---|
| `DimDate` | дати: рік, квартал, місяць, день, день тижня, номер тижня, свята |
| `DimPatient` | пацієнти, SCD2 для району й адреси |
| `DimDoctor` | лікарі, SCD2 для відділення, спеціальності, категорії і ставки |
| `DimDisease` | хвороби за МКХ-10, SCD1 |
| `DimMedication` | препарати, SCD1 |
| `DimAgeGroup` | вікові групи |
| `DimClinicalOutcome` | поєднання типу візиту, тяжкості й результату лікування |
| `FactVisits` | візити, один рядок на один діагноз (613 800 рядків разом з архівом філії) |
| `FactPrescriptions` | рецепти |
| `FactDoctorMonthlySummary` | підсумки по лікарю за місяць |
| `RefExchangeRate` | курс євро для перерахунку |

Якщо для факту не знайшлось значення у вимірі, ставиться спеціальний «невідомий» запис з ключем `-1` (для дати `19000101`).

У схемі `etl` лежать журнали завантажень (`PackageExecutionLog`, `TaskLog`), позначки, до якого місця вже завантажено (`Watermarks`), список оброблених файлів (`ProcessedFiles`) і відхилені рядки з причиною (`ErrorRecords`).
