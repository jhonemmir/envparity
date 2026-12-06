# envparity

[![CI](https://github.com/jhonemmir/envparity/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/jhonemmir/envparity/actions/workflows/ci.yml)
[![NuGet](https://img.shields.io/nuget/v/envparity)](https://www.nuget.org/packages/envparity)
[![NuGet downloads](https://img.shields.io/nuget/dt/envparity)](https://www.nuget.org/packages/envparity)
![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)
[![License: MIT](https://img.shields.io/github/license/jhonemmir/envparity)](https://github.com/jhonemmir/envparity/blob/main/LICENSE)

A .NET global tool that validates a `.env` file against a reference file
(`.env.example` by default) and reports variables that are **missing**, **empty**
or **extra**. Values are never printed, so it is safe to run in shared CI logs.

![envparity demo](https://raw.githubusercontent.com/jhonemmir/envparity/main/docs/demo.gif)

## Contents

- [Why envparity](#why-envparity)
- [Features](#features)
- [Install](#install)
- [Usage](#usage)
- [Options](#options)
- [Exit codes](#exit-codes)
- [Use in CI](#use-in-ci)
- [How it works](#how-it-works)
- [How files are compared](#how-files-are-compared)
- [Parser rules](#parser-rules)
- [JSON output](#json-output)
- [Security](#security)
- [Development](#development)
- [Troubleshooting](#troubleshooting)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)
- [Resumen en español](#resumen-en-español)

## Why envparity

A missing or empty environment variable is a common cause of broken deployments
and confusing startup errors. `envparity` checks the shape of a `.env` file
before the application starts, and it keeps `.env.example` honest: new keys must
be documented and obsolete ones removed. It is a one-purpose tool: no value
comparison, no interpolation, no cascading `.env.local` files.

## Features

- **Name-level validation:** reports missing, empty and extra variables; never prints a value.
- **Two output contracts:** a grouped text report for humans and versioned JSON for automation.
- **Stable exit codes:** `0` valid, `1` validation problems, `2` usage or I/O error, `130` interrupted.
- **Strict mode:** `--strict` turns extra variables and parser warnings into errors.
- **Explicit parser:** comments, optional `export`, quoting, duplicate keys and strict UTF-8, backed by a 43-case executable specification.
- **Safe by default:** fixed messages, no stack traces, no network requests and no writes.
- **Portable:** .NET 10, Linux/macOS/Windows and a single runtime dependency (`System.CommandLine` 3.0.0).
- **Tested:** 151 tests, coverage targets and a three-OS CI matrix.

## Install

### Global tool

```bash
dotnet tool install -g envparity
```

Requires the .NET 10 SDK to install (it includes the runtime). The installed
tool runs on the .NET 10 runtime. Make sure the global tools directory is on your
`PATH`:

| Platform | Directory |
|---|---|
| Linux / macOS | `$HOME/.dotnet/tools` |
| Windows | `%USERPROFILE%\.dotnet\tools` |

`dotnet` prints the exact command after installing. To pin a version, add
`--version`:

```bash
dotnet tool install -g envparity --version 1.0.1
envparity --version
# envparity 1.0.1
```

To update or remove:

```bash
dotnet tool update -g envparity
dotnet tool uninstall -g envparity
```

### Local tool

A local tool keeps the version pinned in `.config/dotnet-tools.json`, so every
developer and CI job uses the same version:

```bash
dotnet new tool-manifest
dotnet tool install envparity
dotnet envparity --version
```

Commit the manifest. Teammates and CI jobs only need:

```bash
dotnet tool restore
dotnet envparity --env .env.ci --example .env.example --strict
```

This path requires the .NET 10 SDK. To update or remove the local tool:

```bash
dotnet tool update envparity
dotnet tool uninstall envparity
```

### Build from source

```bash
git clone https://github.com/jhonemmir/envparity.git
cd envparity
dotnet restore
dotnet build -c Release
dotnet run --project src/EnvParity -- --version
```

### Requirements

| Scenario | Requirement |
|---|---|
| Global tool | .NET 10 SDK to install; .NET 10 runtime to run |
| Local tool or build from source | .NET 10 SDK |
| Operating systems | Linux, macOS and Windows |
| Runtime dependencies | `System.CommandLine` 3.0.0 only |

## Usage

From a directory containing `.env` and `.env.example`:

```bash
envparity
```

A valid file exits with code `0`:

```text
✓ .env is valid (12 variables checked against .env.example)
```

Problems are grouped and the exit code is `1`:

```text
✗ 2 missing variables:
  API_KEY
  DATABASE_URL

✗ 1 empty variable:
  SECRET_KEY

⚠ 1 extra variable (use --strict to treat it as an error):
  DEBUG

envparity: 3 problems, 1 warning
```

Parser problems include the file and line number, never the line text:

```text
✗ .env:12 invalid line (expected KEY=VALUE)
✗ .env:20 unterminated quoted value

envparity: 2 problems
```

With `--strict`, extra variables and parser warnings count as errors:

```bash
envparity --strict
```

Use different paths, JSON output, or disable colors:

```bash
envparity --env .env.ci --example .env.example
envparity --format json
envparity --no-color
```

Colors are disabled automatically when the output is redirected or when
`NO_COLOR` is set to a non-empty value ([no-color.org](https://no-color.org)).
On consoles that cannot use UTF-8, the status markers fall back to `OK`, `X`
and `!`.

## Options

| Option | Description |
|---|---|
| `--env <path>` | File to validate (default `.env`) |
| `--example <path>` | Reference file (default `.env.example`) |
| `--strict` | Treat extra variables and parser warnings as errors |
| `--format <text\|json>` | Output format (default `text`) |
| `--no-color` | Disable colors (also honors `NO_COLOR`) |
| `--version` | Print the version and exit `0` |
| `-h`, `--help` | Print help and exit `0` |

## Exit codes

| Code | Meaning | When |
|---|---|---|
| `0` | Valid | No problems, or warnings only in non-strict mode |
| `1` | Validation problems | Missing, empty, parse errors; plus extras and duplicates under `--strict` |
| `2` | Usage or I/O error | Invalid argument, missing or unreadable file, invalid UTF-8 |
| `130` | Interrupted | Ctrl+C |

Results go to `stdout`; usage and I/O errors go to `stderr`. With exit code `2`
nothing is written to `stdout`, so consumers can rely on *empty `stdout` + code
`2`* instead of parsing a partial document. `--help` and `--version` always exit
`0`, and a stack trace is never shown.

## Use in CI

A complete GitHub Actions example:

```yaml
- uses: actions/setup-dotnet@v4
  with:
    dotnet-version: '10.0.x'
- name: Validate environment
  run: |
    dotnet tool install -g envparity --version 1.0.1
    envparity --env .env.ci --example .env.example --strict
```

If you use a local tool manifest instead:

```yaml
- uses: actions/setup-dotnet@v4
  with:
    dotnet-version: '10.0.x'
- run: dotnet tool restore
- run: dotnet envparity --env .env.ci --example .env.example --strict
```

A common pattern is to generate `.env.ci` from repository secrets or variables
in an earlier step, then let `envparity` fail the job when a required variable
is missing or empty. Add `--format json` when a later step needs machine-readable
output.

## How it works

```text
.env ---------+
              +--> parse (strict UTF-8) --> compare key sets --> format --> exit code
.env.example -+
```

1. Both files are read as bytes and decoded as strict UTF-8.
2. Each file is parsed into unique variables and a list of issues.
3. The two key sets are compared.
4. The result is formatted as text or JSON.
5. The process exits with `0`, `1`, `2` or `130` if interrupted.

The parser and comparer are pure; the CLI is the only I/O boundary. That keeps
the 43 parser cases and the JSON contract testable without a filesystem.

## How files are compared

Let `E` be the keys in the file under validation and `X` the keys in the
reference file:

| Bucket | Definition | Effect |
|---|---|---|
| `missing` | `X \ E` | Error |
| `empty` | `{ k ∈ E ∩ X : value(k).Length == 0 }` | Error |
| `extra` | `E \ X` | Warning; error only with `--strict` |

The three buckets are disjoint, so every variable is reported once, and each
list is sorted in ordinal order. `empty` only applies to keys present in both
files: a key that exists on one side only is `missing` or `extra`, never `empty`.

Values are opaque. The parser keeps them raw for the emptiness check and never
compares or emits them. Parser issues from both files are merged and ordered by
file and line.

### Parser rules

| Rule | Behavior |
|---|---|
| Comments | `#` starts a comment at line start, at value start, or after whitespace in unquoted values. After a closing quote, `#` starts a comment with or without whitespace. |
| Keys | ASCII `[A-Za-z_][A-Za-z0-9_]*`, case-sensitive |
| `export` | Optional prefix, stripped only when followed by whitespace |
| Whitespace | Trimmed around the key and the unquoted value; quoted values are never trimmed |
| Quotes | Single or double quotes delimit the value; the content stays raw |
| Escaped quote | In double quotes, `\"` does not close the value (odd backslash parity) |
| Duplicate keys | Last definition wins and emits a `duplicate-key` warning |
| Invalid lines | `invalid-line`, `invalid-key` and `unterminated-quote` are errors |
| Encoding | Strict UTF-8; only a leading BOM is ignored (a BOM elsewhere is a normal character), and UTF-16 or invalid bytes exit `2` |
| Line endings | LF, CRLF and CR are accepted; empty files are valid |

The parser never throws for content problems: every problem becomes an issue.
The full executable specification is [`docs/parser-cases.md`](https://github.com/jhonemmir/envparity/blob/main/docs/parser-cases.md)
with 43 cases, one test per case. The rationale for each decision is in
[ADR 0001](https://github.com/jhonemmir/envparity/blob/main/docs/adr/0001-design-decisions.md).

## JSON output

`--format json` writes a versioned document to `stdout` (no colors, no status
symbols):

```json
{
  "schemaVersion": 1,
  "toolVersion": "1.0.1",
  "valid": false,
  "strict": false,
  "files": {
    "env": ".env",
    "example": ".env.example"
  },
  "summary": {
    "variables": 10,
    "missing": 2,
    "empty": 1,
    "extra": 1,
    "errors": 0,
    "warnings": 1
  },
  "missing": [
    "API_KEY",
    "DATABASE_URL"
  ],
  "empty": [
    "SECRET_KEY"
  ],
  "extra": [
    "DEBUG"
  ],
  "issues": [
    {
      "severity": "warning",
      "code": "duplicate-key",
      "file": ".env",
      "line": 12,
      "message": "Duplicate key; the last definition wins (first defined on line 11)."
    }
  ]
}
```

Contract rules:

- Property order is fixed as shown; variable arrays are sorted in ordinal order.
- `schemaVersion` changes only for breaking changes; additive changes keep `1`.
- `summary.variables` counts the variables in the file under validation (`--env`), not the union.
- `summary.errors` and `summary.warnings` count `issues`, not variables.
- `issues` merges parser issues from both files, ordered by file and line.
- `valid` is the same value used for the exit code: `0` when true, `1` when false.
- `toolVersion` is the version reported by `envparity --version`.
- File names are exactly the strings passed with `--env` and `--example`.
- No value or file line text is ever serialized.

## Security

`envparity` is designed to be safe in shared and public CI logs:

- Variable values are never printed, logged or serialized. Only variable names appear in results.
- Issue objects carry the file name and line number; messages are fixed templates and never quote the offending line, key or value.
- Exceptions are mapped to fixed messages; no stack trace or exception text reaches the user.
- The tool reads the two files it is given. It makes no network requests, starts no subprocesses, reads no environment variables other than `NO_COLOR`, and writes nothing to disk.
- The file label is the path exactly as typed by the user, never content read from a file.

See [SECURITY.md](https://github.com/jhonemmir/envparity/blob/main/SECURITY.md) for the reporting process.

## Development

Requirements: .NET 10 SDK and Git.

```bash
dotnet restore
dotnet build -c Release
dotnet test
dotnet format --verify-no-changes
```

The suite has 151 tests. The parser cases in `docs/parser-cases.md` are the
executable specification (43 cases, one test per case). Coverage targets are 95%
branch coverage for the parser and 90% global coverage. CI runs on Ubuntu,
Windows and macOS with build, tests, coverage collection and
`dotnet format --verify-no-changes`. Releases verify the tag against the project
version and, on tag push, publish to NuGet with OIDC trusted publishing; see
[CONTRIBUTING.md](https://github.com/jhonemmir/envparity/blob/main/CONTRIBUTING.md).

### Project layout

```text
src/EnvParity/
├── Cli/          # command definition, help and exit codes
├── Parsing/      # .env parser and strict UTF-8 reader
├── Comparison/   # missing, empty and extra buckets
└── Output/       # text and JSON formatters
tests/EnvParity.Tests/
docs/parser-cases.md
docs/adr/0001-design-decisions.md
```

The README demo is generated with [VHS](https://github.com/charmbracelet/vhs)
from `docs/demo.tape`; do not record it manually.

## Troubleshooting

- **`envparity: command not found`:** add `$HOME/.dotnet/tools` (Linux/macOS) or `%USERPROFILE%\.dotnet\tools` (Windows) to `PATH`, reopen the terminal, and verify with `dotnet tool list -g`.
- **The .NET 10 runtime is missing:** install the .NET 10 SDK (it includes the runtime). Installing a global tool requires the SDK; the installed tool runs on the .NET 10 runtime.
- **Exit code `2` with empty `stdout`:** this is intentional. Read `stderr`; check the file paths, permissions and encoding.
- **UTF-16 or invalid UTF-8:** convert the file to UTF-8. The tool rejects UTF-16 and invalid bytes instead of guessing.
- **Extra variables do not fail the run:** they are warnings by default. Use `--strict` to make them errors; duplicate keys are also warnings and become errors under `--strict`.
- **Colors in a script:** use `--no-color` or `NO_COLOR=1`. Colors are also disabled automatically when output is redirected.

## Roadmap

Out of scope for 1.0, in rough priority order:

- Value validation (URLs, ports, booleans, regex).
- Cascading files such as `.env.local` and `.env.{environment}`.
- `${VAR}` interpolation and escape interpretation.
- Multiline values.
- `envparity init` to generate `.env.example` from `.env` without values.
- A reusable GitHub Action and SARIF output for Code Scanning.
- `--ignore <pattern>` for exempt variables.

See [CHANGELOG.md](https://github.com/jhonemmir/envparity/blob/main/CHANGELOG.md)
for released changes; versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Contributing

Build, test, formatting and release instructions are in
[CONTRIBUTING.md](https://github.com/jhonemmir/envparity/blob/main/CONTRIBUTING.md). Issues and pull requests are welcome;
CI must be green on Ubuntu, Windows and macOS. The changelog follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## License

[MIT](https://github.com/jhonemmir/envparity/blob/main/LICENSE)

## Author

**Jhon Emmir Cundumi Riascos**

- GitHub: [jhonemmir](https://github.com/jhonemmir)
- LinkedIn: [emmir](https://www.linkedin.com/in/emmir)

---

## Resumen en español

`envparity` es una herramienta global o local de .NET que valida un archivo
`.env` contra un archivo de referencia (`.env.example` por defecto) y reporta
las variables **faltantes**, **vacías** y **sobrantes**. Nunca imprime valores,
así que es segura para logs de CI.

```bash
dotnet tool install -g envparity
envparity
```

- **Instalación local:** `dotnet new tool-manifest`, `dotnet tool install envparity`, `dotnet envparity`.
- **Salida:** `text` o `json` versionado, resultados en `stdout` y errores en `stderr`; nunca se muestra un stack trace.
- **Códigos:** `0` correcto, `1` problemas de validación, `2` error de uso o E/S (con `stdout` vacío) y `130` interrupción.
- **`--strict`** convierte los sobrantes y los warnings del parser en errores.
- **Comparación:** conjuntos disjuntos `missing`/`empty`/`extra`, ordenados alfabéticamente; «vacía» solo aplica a claves presentes en ambos archivos.
- **Parser:** UTF-8 estricto, comentarios solo fuera de comillas, comillas simples o dobles con valor crudo y `\"` que no cierra, última clave repetida gana con warning. Los 43 casos están en
  [`docs/parser-cases.md`](https://github.com/jhonemmir/envparity/blob/main/docs/parser-cases.md).
- **Calidad:** 151 tests, objetivos de cobertura y CI en Ubuntu, Windows y macOS.
- **Decisiones:** el razonamiento completo está en
  [ADR 0001](https://github.com/jhonemmir/envparity/blob/main/docs/adr/0001-design-decisions.md).

Fuera de alcance en 1.0: comparar o validar valores, interpolación, archivos en
cascada y valores multilínea.
