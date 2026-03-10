# Lexware Professional - Database Access & Export Skill

## Overview

This CLAUDE.md provides AI assistants with complete knowledge of the Lexware Professional database structure, credentials, and access methods. Place it in your project directory to enable Claude Code (or similar AI tools) to query and export data from your Lexware Professional installation.

Lexware Professional uses **SAP SQL Anywhere 17** (formerly Sybase SQL Anywhere) as its database engine.
The database runs as a Windows service and stores business data across multiple .db files.

> **Note:** The credentials below are Lexware default values, identical across all installations. They are embedded in Lexware's own DLLs and are required for any programmatic database access.

---

## 1. Database Engine

- **Engine**: SAP SQL Anywhere 17
- **Server binary**: `C:\Program Files (x86)\SQL Anywhere 17\Bin32\dbsrv17.exe`
- **Personal engine** (for manually starting individual DBs): `C:\Program Files (x86)\SQL Anywhere 17\Bin32\dbeng17.exe`
- **Windows service**: `Lexware_Professional_Datenbank` (display name: "Lexware Professional Datenbank")
- **Server name** (on network): `lxdbsrv`
- **Port**: 2638 (TCP/IP)
- **ODBC driver**: `SQL Anywhere 17` (32-bit, registered in the system)
- **ODBC DSN**: `LXSYDSN` (System DSN, 32-bit)

### Key Tools in the Bin32 Directory

| Tool | Purpose |
|------|---------|
| `dbsrv17.exe` | Database server (network, runs as service) |
| `dbeng17.exe` | Personal database engine (local, start individual DBs) |
| `dblocate.exe` | Find running servers/databases |
| `dbping.exe` | Test connections |
| `dbunload.exe` | Export data/schema |
| `dbinit.exe` | Create new database |

---

## 2. Credentials

### Company Databases (lxcompany.db) and LXOffice.DB

```
UID = _login_
PWD = 92ab346d1c02cffc
```

### Master Data Databases (LX.db, LG.db, etc.)

```
UID = dba
PWD = sql
```

### Credential Origin

These are Lexware-standard credentials, identical across all installations:
- `C:\Program Files (x86)\Lexware\professional\<YEAR>\HaufeFeedback.dll` contains `UID=_login_;PWD=92ab346d1c02cffc`
- The default SA credentials `dba/sql` only work for the module master data databases (LX.db, LG.db), NOT for LXOffice.DB or the company databases.

---

## 3. Database Structure & Files

### Base Path

```
C:\ProgramData\Lexware\professional\Datenbank\
```

### Global / Admin Databases

| File | Purpose | Running on Server | Credentials |
|------|---------|-------------------|-------------|
| `LXOffice.DB` | User management, company list, licenses, permissions | Yes (as `LXOFFICE` on `lxdbsrv`) | `_login_ / 92ab346d1c02cffc` |

### Module Master Data Databases (Reference Data, Templates)

| File | Purpose | Credentials |
|------|---------|-------------|
| `LX.db` | Inventory/trade master data (Warenwirtschaft) — countries, currencies, keys | `dba / sql` |
| `LG.db` | Payroll master data (Lohn+Gehalt) | `dba / sql` |
| `LexKonto.db` | Accounting master data (Buchhaltung) — chart of accounts | `dba / sql` |
| `LexKK.DB` | Cash book master data (Kassenbuch) | `dba / sql` |
| `RK.db` | Travel expenses master data (Reisekosten) | `dba / sql` |
| `UK.db` | Leave/absence master data (Urlaubskonto/Fehlzeiten) | `dba / sql` |
| `LexTransfer.DB` | Data exchange/transfer | `dba / sql` |
| `LxCatalog.db` | Catalog/master data | `dba / sql` |

These databases are **NOT** automatically loaded by lxdbsrv — they must be started manually via `dbeng17.exe`.

### Company Databases (the actual business data!)

Each company has its own `lxcompany.db` in a subdirectory:

| Directory | Description | Credentials |
|-----------|-------------|-------------|
| `F0\LxCompany.db` | Template/default company | `_login_ / 92ab346d1c02cffc` |
| `F1\lxcompany.db` | Your Company 1 | `_login_ / 92ab346d1c02cffc` |
| `F2\lxcompany.db` | Your Company 2 | `_login_ / 92ab346d1c02cffc` |
| ... | Additional companies as needed | `_login_ / 92ab346d1c02cffc` |

### Company Mapping (from LXG_FIRMA in LXOffice.DB)

| lID_Firma | szName | szOwner | szPath |
|-----------|--------|---------|--------|
| 1 | Company Name 1 | F1 | F1 |
| 2 | Company Name 2 | F2 | F2 |
| ... | ... | ... | ... |

> Query `LXG_FIRMA` in `LXOffice.DB` to discover all companies in your installation.

---

## 4. Table Schema of Company Databases

Tables in each `lxcompany.db` follow a prefix system by Lexware module:

### Inventory / Invoicing — Warenwirtschaft / Faktura (FK_*)

| Table | Content |
|-------|---------|
| `FK_Kunde` | Customers (Kunden) |
| `FK_Auftrag` | Orders/documents (Aufträge/Belege) |
| `FK_AuftragPos` | Order line items (Auftragspositionen) |
| `FK_Vorgang` | Transactions — quotes, invoices, delivery notes (Vorgänge) |
| `FK_Projekt` | Projects (Projekte) |
| `FK_ProjektNachkalk` | Project post-calculation (Projekt-Nachkalkulation) |
| `FK_ProjektAdresse` | Project addresses (Projekt-Adressen) |
| `FK_Artikel` | Products/articles (Artikel) |
| `FK_Lieferant` | Suppliers (Lieferanten) |
| `FK_Kontakt` | Contacts (Kontakte) |
| `FK_KundeKontakt` | Customer-contact mapping (Kunde-Kontakt-Zuordnung) |
| `FK_Kontaktperson` | Contact persons (Kontaktpersonen) |
| `FK_Kunde2Kontaktperson` | Customer-contact person mapping |
| `FK_Anschrift` | Addresses (Anschriften) |
| `FK_Dokument` | Documents (Dokumente) |
| `FK_Text` | Texts (associated with orders) |
| `FK_PosSum` | Position totals (Positionssummen) |
| `FK_KalkAuftragPos` | Calculation order positions (Kalkulations-Auftragspositionen) |
| `FK_KalkStammdaten` | Calculation master data (Kalkulations-Stammdaten) |
| `FK_Nachkalkulation` | Post-calculation (Nachkalkulation) |
| `FK_Preismatrix` | Price matrix (Preismatrix) |
| `FK_AuftragKontakt` | Order-contact mapping (Auftrag-Kontakt-Zuordnung) |
| `FK_Menge` | Quantities (Mengenangaben) |
| `FK_Warengruppe` | Product groups (Warengruppen) |
| `FK_Einheiten` | Units of measure (Einheiten) |
| `FK_Zahlungsbed` | Payment terms (Zahlungsbedingungen) |
| `FK_Textbaustein` | Text templates (Textbausteine) |
| `FK_Nummerkreis` | Number ranges (Nummernkreise) |
| `FK_Bearbeiter` | Processors/staff (Bearbeiter) |
| `FK_Firma` | Company master data (Firmenstammdaten) |

### Accounting — Buchhaltung (BH_*)

| Table | Content |
|-------|---------|
| `BH_JOURNAL` | Posting journal (Buchungsjournal) |
| `BH_OFFENEPOSTEN` | Open items / accounts receivable (Offene Posten) |
| `BH_SALDEN` | Account balances (Kontensalden) |
| `BH_ISTSALDEN` | Actual balances (Ist-Salden) |
| `BH_KONTENPLAN` | Chart of accounts (Kontenplan) |
| `BH_OP_AUSBUCHUNG` | Open item write-offs (OP Ausbuchungen) |
| `BH_BUDGET` | Budgets |
| `BH_STEUERSCHLUESSEL` | Tax codes (Steuerschlüssel) |
| `BH_STEUERAUTOMATIK` | Automatic tax posting rules (Steuerautomatik) |
| `BH_KONTIERUNG` | Account assignments (Kontierungen) |
| `BH_WIRTSCHAFTSJAHRE` | Fiscal years (Wirtschaftsjahre) |
| `BH_FIRMA` | Accounting company master data |

### Payroll — Lohn + Gehalt (LG_*)

| Table | Content |
|-------|---------|
| `LG_ABRECH` | Payroll runs (Abrechnungen) |
| `LG_LART` | Pay types (Lohnarten) |
| `LG_MPERS1/2/3` | Personnel data (Personaldaten) |
| `LG_OUTWERTE` | Output values (Ausgabewerte) |
| `LG_OUTSUMMEN` | Output totals (Ausgabesummen) |
| `LG_MELDESUMMEN` | Social insurance reporting totals (Meldesummen) |
| `LG_FEHLZEIT` | Absences (Fehlzeiten) |
| `LG_FIRMA` | Payroll company master data |

### General / Cross-Module — Allgemein (LX_*)

| Table | Content |
|-------|---------|
| `LX_MITARBEITER` | Employees (Mitarbeiter) |
| `LX_MIT_ADRESSE` | Employee addresses (Mitarbeiter-Adressen) |
| `LX_MIT_BANKKONTO` | Employee bank accounts (Mitarbeiter-Bankkonten) |
| `LX_FIRMA` | Company master data (Firmenstammdaten) |
| `LX_FIRMA_ADRESSE` | Company address (Firmen-Adresse) |
| `LX_FIRMA_BANKKONTO` | Company bank account (Firmen-Bankkonto) |
| `LX_KOSTENSTELLE` | Cost centers (Kostenstellen) |
| `LX_KOSTENTRAEGER` | Cost objects (Kostenträger) |
| `LX_GOBD_LOG` | GoBD audit log (GoBD-Protokoll) |
| `LX_DSGVOProtokoll` | GDPR log (DSGVO-Protokoll) |

### Fixed Assets — Anlagenverwaltung (AV_*)

| Table | Content |
|-------|---------|
| `AV_Anlagegut_HR` | Fixed assets (Anlagegüter) |
| `AV_Bewegung_HR` | Asset movements (Anlagen-Bewegungen) |
| `AV_AfAPlan_HR` | Depreciation schedules (AfA-Pläne) |

### Travel Expenses — Reisekosten (RK_*)

| Table | Content |
|-------|---------|
| `RK_BS` | Travel expense receipts (Reisekosten-Belege) |
| `RK_KONTIERUNGEN` | Account assignments (Kontierungen) |
| `RK_PAUSCH_STD` | Standard per diems (Pauschalen Standard) |

---

## 5. How to Read the Database

### Prerequisites

- 32-bit ODBC access required (the SA17 driver is 32-bit only)
- PowerShell scripts **must** run via 32-bit PowerShell:
  `C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe`

### Step 1: Check if the service is running

```bash
sc.exe query Lexware_Professional_Datenbank
```

### Step 2: Find running databases

```bash
"C:/Program Files (x86)/SQL Anywhere 17/Bin32/dblocate.exe" -dv
```

By default only `LXOFFICE` runs on the server. Company databases must be started manually.

### Step 3a: Connect to LXOffice (global DB, already running)

```powershell
# Use 32-bit PowerShell!
$cs = "DRIVER={SQL Anywhere 17};ENG=lxdbsrv;DBN=LXOFFICE;UID=_login_;PWD=92ab346d1c02cffc"
$conn = New-Object System.Data.Odbc.OdbcConnection($cs)
$conn.Open()
```

### Step 3b: Manually start and connect to a company DB

```bash
# Start DB temporarily (separate engine process, different port!)
"C:/Program Files (x86)/SQL Anywhere 17/Bin32/dbeng17.exe" \
  -n f1_export \
  -x tcpip{port=2639} \
  "C:/ProgramData/Lexware/professional/Datenbank/F1/lxcompany.db" &
```

Then connect:

```powershell
$cs = "DRIVER={SQL Anywhere 17};ENG=f1_export;DBN=lxcompany;UID=_login_;PWD=92ab346d1c02cffc"
$conn = New-Object System.Data.Odbc.OdbcConnection($cs)
$conn.Open()
```

**Important**: Stop the engine process after export:

```bash
taskkill //F //IM dbeng17.exe
```

### Step 4: List tables

```powershell
$cmd = $conn.CreateCommand()
$cmd.CommandText = "SELECT u.user_name, t.table_name, t.count FROM sys.systable t JOIN sys.sysuser u ON t.creator = u.user_id ORDER BY t.table_name"
$reader = $cmd.ExecuteReader()
while ($reader.Read()) {
    Write-Host "$($reader[0]).$($reader[1]) (rows: $($reader[2]))"
}
$reader.Close()
```

### Step 5: Query data

```powershell
$cmd.CommandText = "SELECT * FROM F1.FK_Kunde"
$reader = $cmd.ExecuteReader()
# Read schema:
$schema = $reader.GetSchemaTable()
foreach ($row in $schema.Rows) { Write-Host "$($row.ColumnName) ($($row.DataType))" }
# Read data:
while ($reader.Read()) {
    # ... process rows
}
$reader.Close()
```

### Step 6: Export to CSV (example)

```powershell
# Complete PowerShell script for CSV export of a table
$cmd.CommandText = "SELECT * FROM F1.FK_Kunde"
$adapter = New-Object System.Data.Odbc.OdbcDataAdapter($cmd)
$dt = New-Object System.Data.DataTable
$adapter.Fill($dt)
$dt | Export-Csv -Path "C:\Export\FK_Kunde.csv" -NoTypeInformation -Encoding UTF8 -Delimiter ";"
```

---

## 6. Known Pitfalls

1. **32-bit vs 64-bit**: The ODBC driver is 32-bit ONLY. Standard PowerShell (64-bit) cannot find it. Always use `C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe`.

2. **SQL strings in PowerShell**: Single quotes in SQL (`WHERE col = 'value'`) do not work reliably when embedded in PowerShell strings. Prefer filtering values in code or using parameterized queries.

3. **Do not open company DBs while Lexware is running**: If Lexware has a company open, it may hold locks. Either close Lexware first or use read-only access.

4. **Table owner/schema**: In company databases, the schema owner is `F1`, `F2`, etc. Tables may need to be schema-qualified: `F1.FK_Kunde`.

5. **dbping vs. real connection**: `dbping` without the `-d` flag and without `DBN=` only tests the server, not database authentication. Always test with `DBN=` and `-d`.

6. **Character encoding**: The database likely uses Windows-1252 or ISO-8859-1. When exporting to CSV, pay attention to encoding (UTF-8 with BOM for Excel compatibility).

7. **dbeng17.exe port conflicts**: When starting manually, always use a different port than 2638 (e.g., 2639, 2640), as the main server already runs on 2638.

---

## 7. Additional Data Sources

- **PostgreSQL**: ODBC DSN `LxPostgreSQL` may be configured (Port 15432, User `pguser`), but the PostgreSQL service may not be running. Possibly intended for newer Lexware modules.
- **Lexware API Service**: HTTP endpoint at `http://localhost:9711/` (may be running, but returns 404 on root).
- **Lexware Backups**: Directory `C:\ProgramData\Lexware\professional\Datenbank\LXBACKUP\` contains data backups.
