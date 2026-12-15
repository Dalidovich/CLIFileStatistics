**English** | [Русский](README.md)

# CLIFileStatistics

CLI utility for .NET 9 (Windows) that collects statistics on files and folders across disk(s) or in specified directories and saves the result to CSV (UTF-8 with BOM).

## Features

- Scanning entire disks (by default — the disk where the exe resides) or specific directories.
- Multithreaded metadata collection (number of threads is configurable).
- For each file/folder, the following are collected: full path, type, name, extension, disk, directory, creation/modification dates, size, description, associated application, owner, attributes.
- Objects that cannot be accessed (administrator rights required) are written to CSV with the `Needs admin rights = true` flag and a reason in `Note`, instead of causing the scan to crash.
- Graceful stop via Ctrl+C while preserving already collected data.
- Configurable CSV field separator.

## Requirements

- .NET 9 SDK (target `net9.0-windows`).
- Windows.

## Build

```powershell
dotnet build CLIFileStatistics.sln -c Release
```

## Usage

```powershell
CLIFileStatistics [options]
```

### Options

| Flag | Description |
|---|---|
| `-d, --drives C,D,E` | Drive letters to scan, comma-separated. If not specified — the disk where the exe is located is used. |
| `-p, --path <path>` | Scan specific directory(ies) instead of an entire disk. The flag can be repeated; multiple paths can also be listed separated by `;`. Incompatible with `-d/--drives`. |
| `-s, --separator <S>` | CSV field separator: `,` (default), `;`, `\|`, or the words `comma`/`semicolon`/`tab`/`pipe`. |
| `-o, --output <path>` | Path to save the CSV. If a folder is specified — a file `FileStats_<date>.csv` is created inside it. The `.csv` extension is added forcibly. By default — next to the exe. |
| `-t, --threads <N>` | Number of metadata collection threads (by default — the number of CPU cores). |
| `-h, --help` | Show help. |
| `--version` | Show the program version. |

### Examples

```powershell
CLIFileStatistics
CLIFileStatistics -d C,D -o D:\stats
CLIFileStatistics -p "D:\repos" -p "C:\Users\pops"
CLIFileStatistics --path="D:\repos;D:\temp" -s semicolon
CLIFileStatistics --path=D:\repos --output=D:\stats\files.csv --threads 4
```

## CSV format

Columns: `Full path`, `Type` (File/Directory), `Name`, `Extension`, `Disk`, `Directory`, `Created`, `Modified`, `Size bytes`, `Description`, `Application`, `Owner`, `Attributes`, `Needs admin rights` (true/false), `Note`.

## Project structure

- `Program.cs` — entry point, scan orchestration and progress output.
- `Cli/` — command-line argument parsing (`CliOptions`, `ParseResult`).
- `Scanning/` — file system traversal (`FileScanner`, `ScanEntry`, `ScanRoot`).
- `Metadata/` — collection of file metadata: description, associated application, owner (`DescriptionResolver`, `FileAssociationResolver`, `MetadataCollector`, `OwnerHelper`).
- `Csv/` — writing results to CSV (`CsvExporter`).
- `Models/` — data models (`FileStatRecord`, `ScanStats`).
