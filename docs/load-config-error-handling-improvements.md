# Load Config Error Handling Improvements

This document captures the improvements made to `lib/load-config.js` and related tests.

## Background

`load-config.js` had a couple of weak spots:
- `findRepoRoot()` used `catch {}` in a loop, which suppressed all errors and made it hard to diagnose failures such as permission errors.
- `loadConfigFile()` did not log or preserve rich context for non-`ENOENT` failures.
- `loadConfig()` had no trace-level diagnostics on path/config resolution.

## Changes made

### 1. Added `debug` logger

- Added dependency import: `import debug from 'debug';`
- Added two loggers:
  - `log = debug('ava:load-config')`
  - `logError = debug('ava:load-config:error')`

### 2. Improved `findRepoRoot()`

- Replaced silent catch with explicit handling:
  - `ENOENT` / `ENOTDIR`: continue searching (i.e., config not found in this folder).
  - all others: log error and throw a new `Error` with the original error as `cause`.
- Added trace logs on found marker and root completion.

### 3. Improved `loadConfigFile()`

- Added logging for:
  - attempt to load config
  - successful load
  - missing file (ENOENT)
  - other error conditions
- Re-throws non-ENOENT errors with enriched `Error` including `cause`.

### 4. Added start/end telemetry in `loadConfig()`

- Log function entry with options.
- Log resolved `projectDir`, `repoRoot`, and package path.

## Test coverage added

File: `test/config/loader.js`

### New tests

1. `findRepoRoot throws on unexpected FS errors`
   - stubbed `fs.promises.stat` to throw `EACCES`
   - asserts `loadConfig()` rejects with message `Failed to find repository root...`
   - asserts `error.cause.code === 'EACCES'`

2. `throws a descriptive error if config file access fails with EIO`
   - stubbed `fs.promises.access` to throw `EIO`
   - asserts `loadConfig({configFile: 'missing.js'})` rejects with message containing `Error loading missing.js`
   - asserts `error.cause.code === 'EIO'`

## Validation

- `node -e "import('./lib/load-config.js')..."` passes after installing dependencies.
- AVA test run (`npx ava test/config/loader.js --verbose`) lands a runtime engine mismatch currently in local env (Node `22.13.1` vs required `^22.20`) and fails in worker startup, not in code logic.

## Usage

To view logs for this code path, run with debug env:

```bash
DEBUG=ava:load-config* npx ava test/config/loader.js
```
