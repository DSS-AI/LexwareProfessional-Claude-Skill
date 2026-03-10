# Lexware Professional Database Access Skill for Claude Code

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill (`CLAUDE.md`) that gives AI assistants complete knowledge of the Lexware Professional database structure, enabling direct data access, export, and migration.

## The Story

Our company recently switched to a new ERP system after **25 years of using Lexware Professional**. That's 25 years of customer records, invoices, projects, accounting data, payroll history — essentially our entire business history.

When we looked into migrating this data, the quotes we received were... substantial. Paying thousands of euros just to access our own data didn't sit right.

So I took a different approach: I reverse-engineered the Lexware Professional database structure — the SAP SQL Anywhere 17 engine, the credential system, the table schemas across all modules — and packaged everything into a Claude Code skill.

With this skill, Claude Code can directly connect to and query any Lexware Professional database. I used it to build a custom application that serves as a **Lexware data viewer**, giving us continued access to all our historical business data even after our Lexware license expired.

This `CLAUDE.md` is the foundation that makes it all possible.

## What This Skill Covers

- **Database engine details** — SAP SQL Anywhere 17 configuration, service names, ports, tools
- **Authentication** — Default Lexware credentials for all database types (these are universal across installations)
- **Complete file structure** — Global databases, module master data, per-company databases
- **Full table schema** — Every table across all Lexware modules:
  - Inventory & Invoicing (FK_\*)
  - Accounting (BH_\*)
  - Payroll (LG_\*)
  - General/Cross-module (LX_\*)
  - Fixed Assets (AV_\*)
  - Travel Expenses (RK_\*)
- **Step-by-step access guide** — From checking the service to exporting CSV files
- **Known pitfalls** — 32-bit ODBC quirks, encoding issues, port conflicts, and more

## Usage

1. Copy `CLAUDE.md` into your project directory
2. Open [Claude Code](https://docs.anthropic.com/en/docs/claude-code) in that directory
3. Ask Claude to query your Lexware database — it knows the structure, credentials, and how to connect

### Example Prompts

```
"Export all customers from company F1 as CSV"
"Show me all invoices from 2023 with open balances"
"List all employees and their cost centers"
"What tables are available in the payroll module?"
```

## Requirements

Claude Code should be installed **directly on the Lexware server** (the Windows machine running the Lexware database service), since it needs local access to the SQL Anywhere 17 ODBC driver and database files.

### Install on the Lexware Server

1. **Git** — Install [Git for Windows](https://git-scm.com/download/win)
2. **Node.js** — Install [Node.js LTS](https://nodejs.org/) (required for Claude Code)
3. **Claude Code** — Follow the [Claude Code Windows installation guide](https://docs.anthropic.com/en/docs/claude-code/setup) to install and set up Claude Code

> Claude Code on Windows runs via Git Bash (bundled with Git for Windows). No WSL required.

### Additional Requirements

- **Lexware Professional** installed (or at least the database files and SQL Anywhere 17 engine)
- The Lexware database service running (`Lexware_Professional_Datenbank`)
- **32-bit PowerShell** (`C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe`) — the SQL Anywhere 17 ODBC driver is 32-bit only

## Important Notes

- The credentials in this skill are **Lexware default values**, identical across all installations. They are embedded in Lexware's own DLLs.
- **Do not run queries while Lexware is actively using a company database** — this can cause lock conflicts. Close Lexware first or use read-only access.
- Company databases (`F1/lxcompany.db`, `F2/lxcompany.db`, ...) must be **started manually** with `dbeng17.exe` before they can be queried — only `LXOffice.DB` runs automatically.

## License

MIT
