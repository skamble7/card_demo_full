# CardDemo Minimal (All File Types)

This repository is a **minimal sample** of the AWS CardDemo mainframe application.  It demonstrates how a typical legacy mainframe project organizes multiple kinds of assets—COBOL programs, copybooks, screen maps, assembler modules, job control language (JCL), control cards, VSAM catalog listings, sample data, macro libraries, JCL procedures and scheduler definitions—while keeping the footprint small.  The goal is to provide a concise example that still touches on all of these file types so that teams can explore them without the overhead of the full CardDemo code base.

## Included Components

- **CICS COBOL programs** (`app/cbl`)
  - `COSGN00C.cbl` – sign‑on program that displays a logon screen, prompts for a user ID and password and validates them【777163490623054†L0-L6】.
  - `COUSR00C.cbl` – program that lists users from the security file and allows navigation【553804404425848†L0-L5】.
  - `COTRN00C.cbl` – program that lists transactions from the transaction file with paging【513896394048670†L0-L5】.

- **Copybooks** (`app/cpy`)
  - `COCOM01Y.cpy` – defines the common communication area used across programs【28030202909301†L18-L44】.
  - `COTTL01Y.cpy` – defines screen titles such as *AWS Mainframe Modernization* and *CardDemo*【635469195507899†L16-L22】.
  - `CSDAT01Y.cpy` – date/time structure for screen display【50238827582458†L16-L55】.
  - `CSMSG01Y.cpy` – common message constants used by multiple modules【345186583566845†L16-L22】.
  - `CSUSR01Y.cpy` – defines the user record format with fields for ID, name and credentials【682211302085508†L16-L23】.
  - `CVTRA05Y.cpy` – transaction record layout including account number, timestamp and amounts【529134947365700†L5-L35】.

- **BMS copybooks** (`app/cpy-bms`) – BMS map definitions for the sign‑on, user list and transaction list screens.  These are included so that the COBOL programs can assemble and link the screen layouts.

- **BMS macro** (`app/bms/COSGN00.bms`) – the macro source that defines the sign‑on screen, including field attributes, positions and initial labels【135477282975792†L0-L97】.

- **Assembler program** (`app/asm/MVSWAIT.asm`) – a short assembler module that invokes the `STIMER` instruction to wait a specified interval, used in the original CardDemo to pause between operations【411435948803470†L16-L28】.

- **JCL** (`app/jcl/ACCTFILE.jcl`) – example JCL that deletes and defines the account master VSAM file and loads initial data using IDCAMS `DELETE`, `DEFINE` and `REPRO` commands.  This file illustrates how datasets and VSAM clusters are managed via batch jobs【553804404425848†L0-L5】.

- **Control card** (`app/ctl/REPROCT.ctl`) – a single statement `REPRO INFILE(FILEIN) OUTFILE(FILEOUT)` used by IDCAMS to copy data between datasets.

- **VSAM catalog listing** (`app/catlg/LISTCAT.txt`) – sample output from the IDCAMS `LISTCAT` command showing how VSAM clusters, data and index components are cataloged.

- **Sample data** (`app/data/dailytran_sample.txt`) – the first few lines of the daily transactions input file.  It contains comma‑free fixed‑width records for transactions such as purchases and returns.

- **Macro library** (`app/maclib/ASMWAIT.mac`) – an assembler macro that expands to an `STIMER` wait call; included to show how macro libraries are structured.

- **Procedure** (`app/proc/REPROC.prc`) – a JCL procedure that runs IDCAMS `REPRO` to load or unload a VSAM file.  Procedures are reusable sets of JCL statements that can be called from jobs.

- **Scheduler definitions** (`app/scheduler`) – truncated examples of CA‑7 and Control‑M schedule files defining when jobs such as `CLOSEFIL`, `TRANBKP`, `WAITSTEP` and `OPENFIL` should run and how they trigger each other.  These illustrate how batch jobs are orchestrated in an enterprise scheduler.

## How to Use This Sample

This repository is not intended to run as‑is; it serves as a reference for file structure and coding techniques in the CardDemo application.  To build or run the programs you would need a mainframe or mainframe emulator with CICS, COBOL and supporting utilities installed.  Nevertheless, by examining these files you can see how the various components interact:

1. **Programs** depend on copybooks for data structures and BMS maps for screen layouts.
2. **JCL** and **procedures** manage VSAM datasets and call utility programs like IDCAMS.
3. **Scheduler files** define the execution schedule and dependencies for batch jobs.

## License and Notice

This sample retains the original Apache‑2.0 `LICENSE` and `NOTICE` files from the AWS CardDemo project.  See those files for details on copyright and licensing.