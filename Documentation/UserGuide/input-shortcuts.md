# SQL shortcuts and the input module

<!-- standalone-reason: One reference for fixed-schema SQL shortcuts, with their exact result columns and a comparison to the full provider interface. -->

Use a **SQL shortcut** for a common query with a predictable set of columns. Use the **`input` module** or the CLI's provider options when you need more columns, custom parsing, or finer control of the source.

> These shortcuts are available in Windows builds that include the SQL table functions. The `input` module is still available without them. If a shortcut returns `no such table`, use the full provider example below and check which build is installed.

## Quick start

Use a shortcut like any other table in a `SELECT`:

```sql
SELECT SourcePath, line_number, Text
FROM text_lines('*.txt')
WHERE Text LIKE '%timeout%'
ORDER BY SourcePath, line_number;
```

Arguments can change which rows you get, never which columns you get. The examples below show the visible columns returned by `SELECT *`.

## Shortcut reference

| Shortcut | What it reads and defaults | Result columns |
| --- | --- | --- |
| `dir('*.txt;*.log', 1)` | Files in the current working directory. An omitted glob matches all filenames. Separate patterns with semicolons; the optional second argument is `0` for the current directory only (default) or `1` for recursion. Recursion does not follow directory junctions or other reparse points. Does not return directory rows. | `name`, `extension`, `path`, `size` (bytes) |
| `numbers(5, 8)` | An inclusive integer range. Omit the bounds for 1 through 100; a reversed range returns no rows. | `value` |
| `text_lines('*.txt')` | The existing TextLine reader and source matching, including file globs. A source is required. Line numbers and paths come from the reader, including when a scan spans more than one file. | `line_number`, `Text`, `SourcePath`, `Metadata` |
| `win_events('System', 'last 7 days')` | Local Windows Event Log records. The first argument is one or more comma-separated channels; omit it or pass `NULL` for Application and System. The second argument is an optional time period or cutoff. | `channel_name`, `record_id`, `time_created`, `event_id`, `level`, `provider_name`, `message` |
| `processes('1234')` | A snapshot of local processes. Omit the selector for all local processes, or pass a process ID or name. | `process_id`, `process_name`, `working_set_bytes`, `thread_count`, `total_processor_seconds` |
| `threads('1234')` | A snapshot of local threads. The optional selector is the owning process ID or name; the default covers all local processes. | `process_id`, `process_name`, `thread_id`, `state`, `base_priority`, `total_processor_seconds` |
| `dates('2024-02-28', '2024-03-01')` | One row per day, with inclusive ISO date bounds. Omitted bounds use the Dates provider defaults. | [Date columns](#date-columns) |
| `registry('HKCU\Environment', 0)` | Read-only Registry values under a specific local key. Recursion is off by default; `1` includes descendant keys. `LastWriteTime` describes the key, not the individual value. | `Path`, `ValueName`, `ValueType`, `Value`, `KeyName`, `LastWriteTime`, `ComputerName` |
| `source_symbols('*.cs')` | Finds symbols in C# and VB.NET source. Takes a SourceCode input expression. Returns locations and the existing metadata JSON, but not full source bodies. | `Kind`, `Name`, `FullName`, `SourcePath`, `StartLine`, `EndLine`, `Column`, `Language`, `Metadata` |

### Date columns

`DatesTableRowNo`, `Date`, `DateKey`, `DateInt`, `YearKey`, `QuarterOfYear`, `MonthOfYear`, `DayOfMonth`, `MonthName`, `MonthInCalendar`, `QuarterInCalendar`, `DayOfWeekName`, `DayInWeek`, `LongDate`, `ShortDate`, `IsoDate`, `HalfYearKey`, `QuarterKey`, `MonthKey`, `MonthOfHalfYear`, `MonthOfQuarter`, `QuarterOfHalfYear`, `HalfYearOfYear`, `DayOfYear`, `DayOfWeekMon`, `WeekOfYearISO`, `DaysInMonth`, `DaysInYear`, `IsLeapYear`, `IsDaylightSavingTime`.

### Windows event time ranges

Use `today`, `yesterday`, `this week`, `last week`, `this month`, `last month`, or `last 7 days`. Calendar periods use the Windows local time zone, with Monday as the start of the week. The start is inclusive and the end is exclusive. `last 7 days` is a rolling 168-hour window. An ISO date (`2026-12-17`) starts at local midnight; an ISO timestamp with `Z` or an offset specifies an absolute start.

Channels and providers are different: a channel stores the event; a provider writes it. Use a `WHERE provider_name = ...` clause to select a provider. The shortcut takes explicit local channel names, not `*`. Order the combined result explicitly if you want a single timeline:

```sql
SELECT time_created, channel_name, event_id, message
FROM win_events(NULL, 'yesterday')
ORDER BY julianday(time_created) DESC;
```

## Use the full input module when you need more

Create a table with `USING input(source, provider_options)`. The selected provider and its options determine the table's columns. This route is useful for provider-specific filters, custom schemas, checkpoints, or supported remote sources. See [Input and Output Formats](inputs-and-outputs.md) and use `ulp --help-provider <name>` for the exact options.

```sql
CREATE VIRTUAL TABLE system_log
USING input('System', '-i:EVT -IncludeEventXml:ON');

SELECT LogName, TimeCreated, EventId, EventXml
FROM system_log
LIMIT 20;
```

Use `USING input(...)` in new queries; the deprecated `ParsingModule` name remains an alias for older SQL.

### The grouped System provider

`System` is a full input provider, not a shortcut with one fixed output. Its `View` option selects `Processes`, `Threads`, `Connections`, `Services`, `Environment`, or `Computer`. `Processes` is the default. Each view defines its columns when the virtual table is created. Existing names such as `Processes`, `Threads`, `NetworkConnections`, and `Services` still work in saved queries.

```sql
CREATE VIRTUAL TABLE listeners
USING input('*', '-i:System -View:Connections');

SELECT Protocol, LocalAddress, LocalPort, State
FROM listeners
WHERE State = 'Listen';
```

`Details:ON` adds ordinary optional fields for views that support them. It never exposes environment values. The `Environment` view returns names by default. To read a value, name one exact variable and explicitly select `IncludeValues:ON`. Never export that result to an untrusted client. These views read local snapshots; they don't write to Windows.

See [the SQLite Guide](sqlite-guide.md) for joins, ordering, and techniques for materializing streaming inputs before repeated scans.
