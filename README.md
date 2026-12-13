# Курсова робота з NVBD, варіант 6 «Поліклініка»

**Дисципліна:** Надвеликі бази даних
**Тема:** Розробка та аналіз надвеликої бази даних з використанням технологій Microsoft SQL Server
**Студент:** Яриновський Дмитро Валерійович, група ПМ-42

У роботі зроблено базу даних поліклініки (пацієнти, лікарі, візити, діагнози, рецепти), сховище даних до неї, OLAP-куб і звіти. Дані згенеровані, реальних пацієнтів тут немає.

Пояснювальна записка, скріншоти та відео ще в роботі, посилання додам сюди, коли все буде готово.

## Як воно влаштовано

```mermaid
flowchart LR
    A[(PolyclinicOLTP<br/>11 таблиць<br/>близько 2 млн рядків)] -->|SSIS| C[(PolyclinicDW<br/>7 вимірів, 3 факти)]
    B[/Архів Філії №2<br/>10 CSV, 40 044 рядки/] -->|SSIS| C
    C -->|SSAS| D{{Куб Polyclinic DW<br/>9 вимірів, 30 мір}}
    D -->|SSRS| E[[7 звітів]]
```

Дані беруться з двох місць: основної бази та старого архіву філії у CSV. SSIS чистить їх і складає у сховище, по сховищу будується куб, а звіти беруть дані вже з куба.

## Що зроблено

| Етап | Коротко | Папка |
|---|---|---|
| 1. База даних | 11 таблиць у 3НФ, обмеження, індекси, 7 тригерів, 3 функції, 5 процедур | [Database](Database/) |
| 2. Дані | 60 000 пацієнтів, 551 883 візити, 574 952 діагнози, 607 834 рецепти за 2016–2025 роки | [DataGeneration](DataGeneration/) |
| 3. SSIS | сховище «зірка» (SCD1 і SCD2), 6 пакетів, інкрементальне завантаження, відновлення після збою | [SSIS_Projects](SSIS_Projects/) |
| 4. SSAS | куб: 30 мір, 24 обчислювані міри, 2 KPI, партиції, агрегації | [SSAS_Projects](SSAS_Projects/) |
| 5. SSRS | 5 звітів за варіантом, ще реєстр пацієнтів і підзвіт з рецептами | [SSRS_Projects](SSRS_Projects/) |

Звіти за варіантом:

1. Список лікарів та їх пацієнтів
2. Історія хвороби пацієнта
3. Завантаженість лікарів по місяцях
4. Аналіз ефективності лікування
5. Статистика захворювань

## На чому робилось

- SQL Server 2025 Enterprise Developer, collation `Ukrainian_CI_AS`
- Integration Services (каталог `SSISDB`)
- Analysis Services у режимі Multidimensional
- Reporting Services 2022
- Visual Studio 2026 з розширеннями для SSIS, SSAS і SSRS, SSMS 22

## Як запустити

У проєктах прописане ім'я мого сервера `DESKTOP-I5COGTD`. На іншому комп'ютері його треба замінити:

- SSIS: у двох файлах `*.conmgr`, а також шляхи `ArchiveFolder` і `CheckpointFolder` у `Project.params`
- SSAS: у `Polyclinic DW.ds`
- SSRS: у `PolyclinicOLAP.rds` і адресу сервера у властивостях проєкту

Далі по черзі:

1. **База і дані.** У SSMS виконати `CREATE_DATABASE.sql`, `CREATE_TABLES.sql`, `CREATE_CONSTRAINTS.sql`, `CREATE_TRIGGERS.sql`, `CREATE_PROCEDURES.sql` з папки `Database`, потім `GENERATE_DATA.sql` і `VERIFY_DATA.sql` з папки `DataGeneration`. Або все одразу:
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\tools\deploy.ps1
   ```
2. **Сховище.** `Database/CREATE_DW.sql`, потім `Database/RUN_ETL_PIPELINE.sql`.
3. **SSIS.** Відкрити `Polyclinic_ETL.slnx`, зробити Deploy у `SSISDB\Polyclinic`, запустити `RUN_SSIS_CATALOG.sql` з `@LoadType = 'Full'`.
4. **SSAS.** Виконати `SETUP_SSAS_PERMISSIONS.sql`, відкрити `Polyclinic_OLAP.slnx`, зробити Deploy і Process Full.
5. **SSRS.** Відкрити `Polyclinic_Reports.slnx`, зробити Deploy. Звіти будуть на порталі в папці `Поліклініка/Звіти`.

Докладніше про кожен крок написано в README відповідної папки.

## Перевірка

Для кожного етапу є скрипт, який сам перевіряє результат і пише PASS або FAIL:

| Скрипт | Що перевіряє | Результат |
|---|---|---|
| `DataGeneration/VERIFY_DATA.sql` | обсяги, якість даних, обмеження, тригери, індекси | 42 з 42 |
| `Database/VERIFY_DW.sql` | чи збігається сховище з базою, SCD2 | 42 з 42 |
| `SSIS_Projects/TEST_SSIS_INCREMENTAL.sql` | інкрементальне завантаження | 12 з 12 |
| `SSIS_Projects/TEST_SSIS_CHECKPOINT.sql` | відновлення після збою | 12 з 12 |
| `SSAS_Projects/VERIFY_CUBE.sql` | чи збігається куб зі сховищем, обчислення | 35 з 35 |
| `SSRS_Projects/VERIFY_REPORTS.sql` | параметри і цифри у звітах | 27 з 27 |

Щодо швидкості: один і той самий запит до куба без агрегацій виконувався 1763 мс, з агрегаціями 243 мс, а з прогрітого кешу 37 мс.
