---
title: Temporal Time-Travel ORM
description: Doppar Temporal Time-Travel ORM documentation
meta:
- name: keywords
content: Temporal, Time-Travel, ORM, History, Audit, Snapshot
---

## Temporal ORM

Doppar’s Temporal Time-Travel ORM brings automatic history tracking and time-travel capabilities directly to your models. By marking a model with the `#[Temporal]` attribute, Doppar automatically records a complete snapshot of the model whenever a record is created, updated, or deleted. These snapshots are stored in a dedicated history table, allowing you to inspect how a record changed over time without requiring additional audit logic in your controllers or services.

Temporal ORM is designed to make historical data easy to work with while keeping the normal model workflow unchanged. Once enabled, Doppar handles the lifecycle hooks and history capture automatically, recording the state of each record together with metadata such as the action performed, the exact timestamp of the change, the columns that were modified, and optionally the authenticated user responsible for the change.

The recorded history can then be accessed through Doppar’s time-travel API. You can retrieve a record as it existed at a specific point in time, inspect its complete chronological history, compare two historical states, or create a temporary model instance representing an earlier state. When a historical state needs to become the current state again, Doppar also provides a restore operation that persists the selected state back to the database while recording the restoration as a new history entry.

Temporal ORM is particularly useful when your application needs reliable audit trails, historical reporting, debugging capabilities, compliance records, or the ability to undo changes. It works across Doppar’s supported database drivers and automatically adapts the history table structure and timestamp representation to the configured database.

No extra code is required in your controllers or services. The history is built silently and automatically.

## Marking a Model as Temporal

Add the `#[Temporal]` attribute to any model class:

```php
<?php

namespace App\Models;

use Phaseolies\Database\Entity\Model;
use Phaseolies\Database\Temporal\Attributes\Temporal;

#[Temporal]
class Contract extends Model
{
    protected $table = 'contracts';

    protected $creatable = ['title', 'status', 'amount', 'client_id'];

    protected $timeStamps = true;
}
```

That single attribute is everything Doppar needs. No trait to pull in, no interface to implement, no observer to register — the framework handles the rest automatically.

## Attribute Options

The `#[Temporal]` attribute accepts three optional parameters.

### Suffix

Controls the name of the history table. By default it is `_history`, so a model backed by the `contracts` table will use `contracts_history`.

```php
#[Temporal(suffix: '_audit')]
class Contract extends Model
{
    //
}
```

With this configuration the history table will be named `contracts_audit` instead.

### TrackActor

When set to `true`, Doppar records the authenticated user's primary key in the `actor` column of every history row. This lets you answer the question *"who made this change?"* without a separate audit service.

```php
#[Temporal(trackActor: true)]
class Contract extends Model
{
    //
}
```

> **Note:** The `actor` column must exist in the history table. Run `php pool migrate:temporal` after enabling `trackActor: true` — Doppar will add the column to any existing history table automatically.

Both options can be combined:

```php
#[Temporal(suffix: '_audit', trackActor: true)]
class Contract extends Model
{
    //
}
```

### Branches

When set to `true`, the model can keep named branches alongside its main timeline: proposed versions of a record that you can review, compare and restore without touching the live row. See [`Branches`](#branches).

```php
#[Temporal(branches: true)]
class Invoice extends Model
{
    //
}
```

> **Note:** Branches need a `branch` column in the history table. Run `php pool migrate:temporal` after enabling `branches: true`. Until you do, normal writes to the model are still recorded on the main timeline, but every branch operation throws a `RuntimeException` asking you to run the migration.

## Running the Migration

The `migrate:temporal` command scans your `src/Models` directory, finds every model marked with `#[Temporal]`, and creates the corresponding history table.

```bash
php pool migrate:temporal
```

Example output:

```
🕐 Temporal Migration — connection: pgsql

  Model        : App\Models\Contract
  Base table   : contracts
  History table: contracts_history
  → Created successfully.

  Model        : App\Models\User
  Base table   : users
  History table: users_history
  → Created successfully.

Done. Created: 2
```

The command is **idempotent** — running it again on a table that already exists simply skips it. If a table exists but a new `actor` column is needed (because you added `trackActor: true` after the initial migration), the command adds the column without recreating the table. The same applies to the `branch` column and its index when you add `branches: true`:

```
  Model        : App\Models\User
  Base table   : users
  History table: users_history
  → Added missing `actor` column.
```

### Available Options

| Option | Description |
|--------|-------------|
| `--connection=` | Use a specific database connection (defaults to `database.default`) |
| `--show` | Dry-run: print the SQL statements without executing them |
| `--path=` | Path to scan for models (defaults to `src/Models`) |

Preview the SQL that would be executed
```bash
php pool migrate:temporal --show
```

Use a secondary database connection
```bash
php pool migrate:temporal --connection=pgsql_reports
```

Scan a non-default models directory
```bash
php pool migrate:temporal --path=src/Domain/Models
```

## History Table Structure

For each temporal model, Doppar creates a history table with the following columns:

| Column | Type | Description |
|--------|------|-------------|
| `history_id` | auto-increment integer | Unique identifier for each history row |
| `record_id` | integer | The primary key of the original record |
| `action` | varchar(10) | One of: `created`, `updated`, `deleted`, `restored` |
| `valid_from` | high-precision datetime | When this state became current (microsecond precision) |
| `snapshot` | JSON / JSONB / TEXT | The full row state at the time of the write |
| `changed_cols` | JSON / JSONB / TEXT | (updates only) Array of column names that changed |
| `actor` | varchar(255) | (optional) PK of the authenticated user who made the change |
| `branch` | varchar(50) | (optional, `branches: true`) The timeline the row belongs to. Defaults to `main` |

The exact column types vary by database driver:

| Column | MySQL | PostgreSQL | SQLite |
|--------|-------|------------|--------|
| `history_id` | `BIGINT UNSIGNED AUTO_INCREMENT` | `BIGSERIAL` | `INTEGER AUTOINCREMENT` |
| `record_id` | `BIGINT UNSIGNED` | `BIGINT` | `INTEGER` |
| `valid_from` | `DATETIME(6)` | `TIMESTAMPTZ` | `TEXT` |
| `snapshot` | `JSON` | `JSONB` | `TEXT` |
| `changed_cols` | `JSON` | `JSONB` | `TEXT` |

Two indexes are created automatically: one on `record_id` for fast per-record lookups, and one on `valid_from` for fast time-range queries. Models with `branches: true` also get an index on `(record_id, branch, valid_from)`.

## Time-Travel Queries

Use the static `::at($datetime)` method to get a query builder scoped to a specific point in time. All results come from the history table and are reconstructed from JSON snapshots — they reflect exactly what the record looked like at that moment.

### Finding a Record at a Point in Time
What did contract 42 look like on 1 January 2024?
```php
$contract = Contract::at('2024-01-01')->find(42);

echo $contract->status; // 'draft'
echo $contract->amount; // 500
```

If the record did not exist at the given datetime (or was deleted before it), `find()` returns `null`.

### Getting All Records at a Point in Time
All contracts that existed and were not deleted as of 1 June 2024
```php
$contracts = Contract::at('2024-06-01')->get();
```

### Filtering with `where`

All standard `where` conditions work on the time-travel builder. Conditions are applied in PHP after the snapshots are loaded from the history table, since the historical state lives inside a JSON column.

```php
$activeContracts = Contract::at('2024-06-01')
    ->where('status', 'active')
    ->get();
```

Supported operators: `=`, `!=`, `<>`, `>`, `>=`, `<`, `<=`, `IS NULL`, `IS NOT NULL`, `IN`, `NOT IN`, `BETWEEN`, `NOT BETWEEN`, `LIKE`, `NOT LIKE`.

#### Combining conditions

`where()` and `orWhere()` follow the same rules as SQL: `AND` binds tighter than `OR`, and the boolean on the first condition is ignored.

```php
$contracts = Contract::at('2024-06-01')
    ->where('status', 'active')
    ->orWhere('status', 'pending')
    ->where('amount', '>', 500)
    ->get();
```

Use a closure to group conditions:

```php
$contracts = Contract::at('2024-06-01')
    ->where(function ($query) {
        $query->where('status', 'active')
            ->orWhere('status', 'pending');
    })
    ->where('amount', '>', 500)
    ->get();
```

> Raw conditions (`whereRaw()`) and relationship checks (`present()`, `absent()`) cannot be evaluated against a snapshot. A time-travel query that contains one throws a `LogicException` instead of returning unfiltered rows. The same goes for `whereColumn()`, `whereExists()` and `whereIn()` with a subquery, and a temporal query cannot be used as a subquery or in a `union()`.

### Ordering and Limiting
You can also add orderBy and limit as like the normal entity orm query in the following way
```php
$topContracts = Contract::at('2024-06-01')
    ->where('status', 'active')
    ->orderBy('amount', 'DESC')
    ->limit(10)
    ->get();
```

### First Match
Getting the first match is also available
```php
$contract = Contract::at('2024-01-15')
    ->where('client_id', 7)
    ->first();
```

### Counting and Aggregates
`count()`, `exists()`, `sum()`, `avg()`, `min()` and `max()` are calculated from the snapshots, so they describe the past and not the live table:

```php
$total = Contract::at('2024-06-01')
    ->where('status', 'active')
    ->sum('amount');
```

A time-travel query is read-only. Writes such as `update()` and `delete()` throw a `LogicException`, and so do joins, `groupBy()`, `having()`, `orderByRaw()` and other aggregates.

### Datetime Formats

`::at()` accepts any of the following formats:

| Input | Interpreted as |
|-------|---------------|
| `'2024-01-01'` | `2024-01-01 23:59:59.999999` (end of day) |
| `'2024-01-01 15:00'` | `2024-01-01 15:00:59.999999` (end of minute) |
| `'2024-01-01 15:00:00'` | `2024-01-01 15:00:00.999999` (end of second) |
| `'2024-01-01 15:00:00.123456'` | `2024-01-01 15:00:00.123456` (exact) |
| `'2024-01-01T15:00:00'` | Same as with a space instead of `T` |
| `'2024-01-01T15:00:00+02:00'` | That exact moment, converted from its offset |

Date-only strings default to end-of-day so that `::at('2024-01-01')` captures everything that happened on that date.

## Querying History

Call `->history()` on any loaded model instance to retrieve its full chronological audit trail. Each item in the returned collection is an instance of the same model class, populated from the stored snapshot, with additional metadata properties attached.

```php
$contract = Contract::find(42);

foreach ($contract->history() as $entry) {
    echo $entry->__action;       // 'created' | 'updated' | 'deleted' | 'restored'
    echo $entry->__valid_from;   // '2024-01-15 09:23:11.482910+00'
    echo $entry->__history_id;   // 3
    echo $entry->status;         // value at that point in time
    echo $entry->amount;         // value at that point in time

    // For 'updated' entries only — which columns changed
    print_r($entry->__changed_cols); // ['status', 'amount']

    // Only present when trackActor: true
    echo $entry->__actor;        // 1  (the user ID who made the change)
}
```

### Virtual Metadata Properties

Each history entry carries these read-only virtual properties:

| Property | Type | Description |
|----------|------|-------------|
| `__history_id` | int | The row's ID in the history table |
| `__action` | string | `created`, `updated`, `deleted`, or `restored` (soft-deletable models only) |
| `__valid_from` | string | High-precision timestamp of when this state was recorded |
| `__changed_cols` | array\|null | Columns that changed (updates only, `null` otherwise) |
| `__actor` | mixed\|null | PK of the user who triggered the change (requires `trackActor: true`) |
| `__branch` | string | The branch the entry belongs to (`main` unless `branches: true`) |

Example: Rendering an Audit Timeline

```php
$contract = Contract::find(42);

foreach ($contract->history() as $entry) {
    $label = match ($entry->__action) {
        'created' => 'Contract was created',
        'updated' => 'Contract was updated — changed: ' . implode(', ', $entry->__changed_cols ?? []),
        'deleted' => 'Contract was deleted',
        'restored' => 'Contract was restored',
    };

    echo "[{$entry->__valid_from}] {$label}" . PHP_EOL;
}
```

Output:
```
[2024-01-15 09:23:11.482910+00] Contract was created
[2024-03-02 14:05:33.119204+00] Contract was updated — changed: status, amount
[2024-06-18 11:47:55.804312+00] Contract was updated — changed: status
```

## Diffing Two Points in Time

The `->diff($from, $to)` method compares the state of a record at two different points in time and returns a structured diff.

```php
$contract = Contract::find(42);

$diff = $contract->diff('2024-01-01', '2024-06-01');
```

The return value is an associative array with the following keys:

| Key | Description |
|-----|-------------|
| `from` | The `$from` datetime string as provided |
| `to` | The `$to` datetime string as provided |
| `branch` | The branch that was compared (`main` unless you pass one, see [`Branches`](#branches)) |
| `changes` | Columns whose value changed, each with a `from` and `to` sub-key |
| `added` | Columns present in the `to` snapshot but absent in `from` |
| `removed` | Columns present in the `from` snapshot but absent in `to` |

```php
$diff = $contract->diff('2024-01-01', '2024-06-01');
```
Output:
```php
[
  'from'    => '2024-01-01',
  'to'      => '2024-06-01',
  'branch'  => 'main',
  'changes' => [
    'status' => ['from' => 'draft',  'to' => 'active'],
    'amount' => ['from' => 500,      'to' => 750],
  ],
  'added'   => [],
  'removed' => [],
]
```

### How values are compared

`diff()` compares the stored snapshot values, not their string forms:

| Values | Counted as changed? |
|--------|---------------------|
| Arrays (JSON or array columns) | Yes, if any item differs. Arrays are compared deeply, and the order of keys in an object does not matter |
| `null` and `''` | Yes. `null` only equals `null` |
| `false` and `null`, or `false` and `''` | Yes |
| `1`, `'1'` and `true` | No. These are the same value, the way a database returns them |
| `false`, `0` and `'0'` | No |

If no snapshot exists at either datetime (e.g. the record was created after `$from`, or deleted before `$to`), `diff()` returns `null`:

```php
$diff = $contract->diff('2020-01-01', '2024-06-01');

if ($diff === null) {
    echo 'No snapshot found for one or both dates.';
}
```

Practical example: showing a change summary

```php
$contract = Contract::find(42);
$diff = $contract->diff('2024-01-01', '2024-12-31');

if ($diff) {
    foreach ($diff['changes'] as $column => $change) {
        echo "{$column}: {$change['from']} → {$change['to']}" . PHP_EOL;
    }
}
```

Output:
```
status: draft → active
amount: 500 → 750
```

## Rewinding a Record

`->rewindTo($datetime)` returns a **new, unsaved** model instance populated with the state of the record at the given point in time. The original model is not modified.

```php
$contract = Contract::find(42);

// Get an unsaved clone of the record as it was on 1 January 2024
$old = $contract->rewindTo('2024-01-01');

if ($old === null) {
    echo 'No snapshot found at that date.';
}

echo $old->status; // 'draft'
echo $old->amount; // 500

// The live record is unchanged
echo $contract->status; // 'active' (current live value)
```

The rewound instance is a fully hydrated model — you can inspect its properties, serialize it to JSON, or pass it anywhere a model is expected. All original attributes are marked as dirty, which means calling `->save()` on the rewound instance will perform a full `UPDATE` of the live record to the historical state.

> **Note:** `->rewindTo()` does not persist anything. It is a read-only operation that gives you the historical state as a usable model object. To persist the rollback, use `->restoreTo()`.

## Restoring a Record

`->restoreTo($datetime)` rewinds the record to a past state and **immediately saves it** to the database. It is equivalent to calling `->rewindTo($datetime)->save()`.

```php
$contract = Contract::find(42);

// Roll the record back to its state on 1 January 2024 and save it
$success = $contract->restoreTo('2024-01-01');

if ($success) {
    echo 'Contract restored successfully.';
} else {
    echo 'No snapshot found at that date, or save failed.';
}
```

`restoreTo()` returns `true` on success and `false` if no snapshot existed at the given datetime or if the underlying `save()` call failed.

Because `restoreTo()` goes through the normal `save()` path, all model hooks run normally — including the temporal `after_updated` hook, which means the restoration itself is recorded as a new history entry.

### Full Undo Example
This example shows how to roll back a contract to its state from yesterday:
```php
// The contract was incorrectly updated — roll it back to yesterday
$contract = Contract::find(42);
$contract->restoreTo(now()->subDay()->toDateString());

// The history table now has an additional 'updated' entry
// showing the record returned to its previous state
foreach ($contract->history() as $entry) {
    echo "[{$entry->__action}] {$entry->__valid_from}" . PHP_EOL;
}
```

Output:
```
[created] 2024-01-15 09:23:11.482910+00
[updated] 2024-06-18 11:47:55.804312+00   ← the bad change
[updated] 2024-06-19 08:02:44.113900+00   ← the restoration
```

### Restoring a Specific Version

`->restoreVersion($historyId)` restores the record to one exact history entry, identified by its `__history_id`. Like `restoreTo()`, it saves through the normal `save()` path, so the restoration is recorded as a new history entry.

```php
$contract = Contract::find(42);

$entry = $contract->history()->first();

$contract->restoreVersion($entry->__history_id);
```

`restoreVersion()` returns `false` when the id does not exist, belongs to another record, or `save()` fails. It throws a `RuntimeException` when the entry is a `deleted` snapshot, because restoring a deletion you picked by id is always a mistake.

## Branches

Branches let you keep a proposed version of a record next to its live state. A reviewer can see exactly what would change before anything goes live. Enable them with `#[Temporal(branches: true)]` and run `php pool migrate:temporal`.

The live record always lives on the `main` branch. Every API in this section that takes a branch name defaults to `main`, so existing code keeps working unchanged.

### Creating a Branch

`->branch($name, $fromDatetime)` forks a new branch from the record's main timeline as it was at `$fromDatetime`:

```php
$invoice = Invoice::find(42);

$invoice->branch('proposed', '2026-03-01 10:00:00');
```

It returns `false` if no main snapshot exists at that point, and throws if a branch with the same name already exists for the record.

> **Note:** A branch's timeline starts when it is forked, not at `$fromDatetime`. `Invoice::at($earlier, 'proposed')` returns `null` for any time before the fork was created.

### Saving to a Branch

`->saveToBranch($name)` records the model's current in-memory values as a new version on an existing branch. The live row is **not** written:

```php
$invoice = Invoice::find(42);
$invoice->total = 150;

// the live total is still 100
$invoice->saveToBranch('proposed');
```

The model stays dirty afterwards. Calling `->save()` next makes the proposed values live, as it would for any other unsaved change. Writing to a branch that has not been forked throws a `RuntimeException`.

### Reading a Branch

`::at()`, `->history()`, `->diff()`, `->rewindTo()` and `->restoreTo()` all take an optional branch name:

```php
Invoice::at('2026-03-02', 'proposed')->find(42);

// entries on the 'proposed' branch
$invoice->history('proposed');

// entries on every branch
$invoice->history(null);

$invoice->diff('2026-03-01', '2026-03-05', 'proposed');
$invoice->rewindTo('2026-03-05', 'proposed');

// make the proposal live
$invoice->restoreTo('2026-03-05', 'proposed');
```

The `branch` key of the `diff()` result names the branch that was compared.

### Comparing a Branch with the Live Record

`->diffAgainstBranch($name)` compares the latest main state with the latest state on the branch:

```php
$diff = $invoice->diffAgainstBranch('proposed');
```

Output:
```php
[
  'at'      => '2026-03-05 12:00:00.000000',
  'main'    => ['id' => 42, 'total' => 100, ...],
  'branch'  => ['name' => 'proposed', 'snapshot' => ['id' => 42, 'total' => 150, ...]],
  'changes' => ['total' => ['from' => 100, 'to' => 150]],
  'added'   => [],
  'removed' => [],
]
```

It returns `null` when the live record has been deleted, or when either side has no snapshot.

### Branch Names

- Branch names must be 1 to 50 characters long and use only lowercase letters, digits, `_` and `-`. Anything else throws an `InvalidArgumentException` from every method that takes a branch name.
- `main` is reserved for the live timeline. You can read from it, but you cannot fork or save to a branch named `main`.
- Passing any branch name other than `main` to a model without `branches: true` throws a `RuntimeException`.

## Actor Tracking

When `trackActor: true` is set on the attribute, Doppar automatically resolves the currently authenticated user and stores their primary key in the `actor` column of every history row.

```php
#[Temporal(trackActor: true)]
class Contract extends Model
{
    //
}
```

After adding `trackActor: true` to an existing model, run the migration command to add the `actor` column to the existing history table:

```bash
php pool migrate:temporal
```

The actor is resolved by calling `auth()->user()->getKey()` at the moment the snapshot is written. If no user is authenticated (e.g. during a console command or a job), the `actor` column is stored as `null`.

### Reading the Actor from History

```php
$contract = Contract::find(42);

foreach ($contract->history() as $entry) {
    if ($entry->__actor) {
        $user = User::find($entry->__actor);
        echo "{$entry->__action} by {$user->name} at {$entry->__valid_from}" . PHP_EOL;
    }
}
```

Output:
```
created by alice at 2024-01-15 09:23:11.482910+00
updated by bob at 2024-03-02 14:05:33.119204+00
updated by alice at 2024-06-18 11:47:55.804312+00
```

### Resilient Actor Detection

If your application does not use authentication or the auth system throws during a console command, Doppar catches the exception silently and stores `null` for the actor. Your application will never crash because of actor resolution.

## Utility Methods

### `isTemporal()`

Returns `true` if the model class is marked with `#[Temporal]`.

```php
$contract = Contract::find(42);

if ($contract->isTemporal()) {
    echo 'This model has time-travel enabled.';
}
```

### `historyTable()`

Returns the name of the history table for the model.

```php
$contract = new Contract();

echo $contract->historyTable(); // 'contracts_history'
```

## Driver Support

The Temporal ORM works with all three database drivers supported by Doppar. The history table DDL and the `valid_from` timestamp format are adjusted automatically per driver — no configuration needed.

| Feature | MySQL | PostgreSQL | SQLite |
|---------|-------|------------|--------|
| History table | `CREATE TABLE IF NOT EXISTS` | `CREATE TABLE IF NOT EXISTS` | `CREATE TABLE IF NOT EXISTS` |
| Timestamp precision | `DATETIME(6)` — microseconds | `TIMESTAMPTZ` — microseconds with timezone | `TEXT` — microseconds as ISO string |
| JSON column | `JSON` | `JSONB` (indexed binary JSON) | `TEXT` |
| Auto-increment | `BIGINT AUTO_INCREMENT` | `BIGSERIAL` | `INTEGER AUTOINCREMENT` |
| Column introspection (actor check) | `SHOW COLUMNS` | `information_schema.columns` | `PRAGMA table_info` |
| Table existence check | `SHOW TABLES LIKE ?` | `to_regclass()` | `sqlite_master` |

> **PostgreSQL tip:** Because the history table uses `JSONB`, you can query the `snapshot` column directly with native PostgreSQL JSON operators (`->`, `->>`, `@>`) if you ever want to build custom history queries outside of Doppar.

## Important Notes

### `withoutHook()` disables temporal snapshots

If you use `Model::withoutHook()->create(...)` or `Model::withoutHook()->save()`, Doppar's lifecycle hooks are suppressed — which means the temporal snapshot for that operation is **not** recorded. Use `withoutHook()` only when you intentionally want to bypass all hooks, including the history capture.

Temporal snapshot IS recorded
```php
User::create([
    'name' => 'Alice',
    'email' => 'alice@example.com'
]);
```

Temporal snapshot is NOT recorded
```php
User::withoutHook()->create([
    'name' => 'Alice',
    'email' => 'alice@example.com'
]);
```

### Deleted records are excluded from time-travel queries

`::at()`, `->rewindTo()`, and `->restoreTo()` automatically exclude records whose last action before the requested datetime was `deleted`. A deleted record will not appear in `::at()->get()`, and `::at()->find($id)` will return `null` for it.

The `->history()` method is the only API that includes `deleted` entries, since it returns the full raw audit trail without filtering.

### Encrypted properties

A snapshot stores the same values as the table. Properties returned by `getEncryptedProperties()` are encrypted when you read them through `::at()` or `->history()`, as they are on a normal query.

### Soft-deletable models

When a model carries both `#[Temporal]` and `#[SoftDeletes]`, a soft delete is recorded as a `deleted` snapshot and a `restore()` is recorded as a `restored` snapshot. Time-travel queries therefore treat the record as absent while it was trashed and present again once it was restored:

```php
#[Temporal]
#[SoftDeletes]
class Contract extends Model
{
    //
}

// 2026-01-01: created
// 2026-01-02: $contract->delete();   // recorded as 'deleted'
// 2026-01-03: $contract->restore();  // recorded as 'restored'

Contract::at('2026-01-01 12:00:00')->find(42); // the contract
Contract::at('2026-01-02 12:00:00')->find(42); // null, it was trashed
Contract::at('2026-01-03 12:00:00')->find(42); // the contract again
```

`->restoreTo()` also carries over the soft delete state of the snapshot. Restoring a trashed record to a moment before it was deleted brings it back as a live record, and the restoration is recorded as a `restored` entry:

```php
$contract = Contract::withTrashed()->find(42);

$contract->restoreTo('2026-01-01 12:00:00'); // live again
```

See [`Soft Deletes`](/versions/4.x/soft-deletes) for the full soft delete API.

### The `created` snapshot is recorded before the primary key is written back

Doppar fires `after_created` before the auto-increment primary key is written back to the model's attributes. The Temporal system handles this transparently by falling back to `PDO::lastInsertId()` so that the `record_id` in the history table is always correct.

### History table rows are append-only

The Temporal system never modifies or deletes history rows. Every state transition is a new insert. This guarantees the integrity of your audit trail — you can always trust that the history reflects exactly what happened.
