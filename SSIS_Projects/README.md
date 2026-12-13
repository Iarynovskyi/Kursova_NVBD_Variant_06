# SSIS: завантаження сховища

Етап 3. Проєкт `Polyclinic_ETL` переносить дані з бази `PolyclinicOLTP` і CSV-архіву Філії №2 у сховище `PolyclinicDW`.

| Файл | Що це |
|---|---|
| `Polyclinic_ETL/Polyclinic_ETL.slnx` | проєкт для Visual Studio, 6 пакетів |
| `RUN_SSIS_CATALOG.sql` | запуск `Master.dtsx` з каталогу SSISDB |
| `TEST_SSIS_INCREMENTAL.sql` | тест інкрементального завантаження, 12 перевірок |
| `TEST_SSIS_CHECKPOINT.sql` | тест відновлення після збою, 12 перевірок |

## Як запустити

1. Створити сховище: `CREATE_DW.sql` і `RUN_ETL_PIPELINE.sql` з папки [Database](../Database/).
2. Відкрити `Polyclinic_ETL.slnx`. У `Project.params` перевірити шляхи `ArchiveFolder` (папка `BranchArchive`) і `CheckpointFolder`, бо там прописані мої.
3. Зробити Deploy у `SSISDB\Polyclinic`.
4. Запустити `RUN_SSIS_CATALOG.sql` з `@LoadType = 'Full'`. Повне завантаження займає приблизно 2,5 хвилини. Щоб довантажити тільки зміни, треба поставити `'Incremental'`.
5. Перевірити результат скриптом `VERIFY_DW.sql`.

## Пакети

```mermaid
flowchart TB
    subgraph Master.dtsx
        A[SQL Початок аудиту] --> B[SQL Повне перезавантаження<br/><i>лише LoadType = Full</i>]
        B --> C
        subgraph C[SEQ Виміри]
            C1[EPT Dim_Reference] --> C2[EPT Dim_Patient_Doctor]
        end
        C --> D
        subgraph D[SEQ Факти]
            D1[EPT Fact_Visits] --> D2[EPT Fact_Prescriptions]
        end
        D --> E
        subgraph E[SEQ Агрегати]
            E1[EPT Fact_DoctorMonthly]
        end
        E --> F[SQL Завершення аудиту]
    end
    X[[OnError → SQL Журнал помилки]] -.-> Master.dtsx
```

| Пакет | Що робить |
|---|---|
| `Master.dtsx` | запускає решту пакетів по черзі й веде журнал |
| `Dim_Reference.dtsx` | хвороби та препарати (SCD1) |
| `Dim_Patient_Doctor.dtsx` | пацієнти й лікарі (SCD2), беруться тільки змінені рядки |
| `Fact_Visits.dtsx` | візити з бази та з архіву філії |
| `Fact_Prescriptions.dtsx` | рецепти |
| `Fact_DoctorMonthly.dtsx` | підсумки по лікарях за місяць |

## Fact_Visits

Це найбільший пакет. Спочатку ForEach Loop проходить по CSV-файлах, Script Task перевіряє кожен файл, і сирі рядки потрапляють у проміжну таблицю. Потім працює такий потік:

```mermaid
flowchart LR
    S1[OLE DB Source<br/>OLTP візити і діагнози] --> F1[Derived Column<br/>формат OLTP]
    S2[OLE DB Source<br/>сирі рядки архіву] --> T1[Sort<br/>видалення дублікатів] --> T2[Derived Column<br/>очищення] --> T3[Data Conversion<br/>типи] --> T4{Conditional Split<br/>валідація}
    T4 -->|коректні| L1[Lookup пацієнт / лікар / МКХ-10]
    T4 -->|помилки| ERR
    L1 -->|no match| ERR[Union All помилок → etl.ErrorRecords]
    L1 --> F2[Derived Column]
    F1 --> U[Union All<br/>OLTP + Філія 2]
    F2 --> U
    U --> K[Lookup DimPatient / DimDoctor<br/>поточна версія або версія на дату SCD2] --> M[Lookup DimDisease, DimAgeGroup,<br/>DimClinicalOutcome, курс EUR]
    M --> C[Derived Column<br/>вартість UAH / EUR] --> MC{Multicast}
    MC --> D1[OLE DB Destination<br/>stg.FactVisits]
    MC --> AG[Aggregate<br/>статистика за джерелом] --> D2[etl.TaskLog]
```

## Що з вимог де шукати

| Вимога | Де |
|---|---|
| Типи трансформацій (треба 5, є 9) | Sort, Derived Column, Data Conversion, Conditional Split, Lookup, Aggregate, Union All, Multicast, Row Count |
| OLE DB Source і Destination | у всіх пакетах, крім `Master`; для архіву ще Flat File Source |
| Інкрементальне завантаження | позначки в `etl.Watermarks`, оброблені файли в `etl.ProcessedFiles` |
| Завантаження без дублікатів | спочатку в таблиці `stg.*`, потім `MERGE` |
| Відновлення після збою | checkpoint у `Master.dtsx` |
| Execute SQL Task | в усіх пакетах |
| Script Task і ForEach Loop | `Fact_Visits.dtsx` |
| Sequence Container | в усіх пакетах |
| Event Handler OnError | в усіх пакетах |
| Журнал і помилкові рядки | `etl.PackageExecutionLog`, `etl.TaskLog`, `etl.ErrorRecords` |

## Результати

- З архіву філії завантажено 38 847 рядків із 40 044, решта 1 197 відхилені (дублікати й помилки).
- Інкрементальний тест: 12 з 12. Беруться тільки змінені рядки, для пацієнта й лікаря створюється нова версія, архів удруге не завантажується.
- Тест на збій: 12 з 12. Пакет `Fact_Prescriptions` спеціально «падає», а після повторного запуску робота продовжується з цього місця.
