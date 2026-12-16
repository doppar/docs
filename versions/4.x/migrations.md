---
title: Database Migration
description: Database Migration documentation
meta:
  - name: keywords
    content: Database Migration
---

## Database Migration

Managing database schema changes manually is error-prone and difficult to coordinate 
across teams and environments. The migration system solves this by providing a 
structured, version-controlled way to evolve your database schema over time — keeping 
development, staging, and production environments in sync without the risk of 
inconsistency or data loss.

## Creating a Migration

Migrations are generated using the `make:migration` command from the command line. 
Each migration file is automatically timestamped and stored in the `schema/migrations` 
directory, ensuring they are executed in the correct order.

To generate a new empty migration file:
```bash
php pool make:migration create
```

To create a migration with a specific name and target table:
```bash
php pool make:migration create_users_table --create=users
```

- `create_users_table` — the name of the migration file
- `--create=users` — indicates this migration will create a `users` table

## Defining a Schema

Each migration file returns an anonymous class extending `Migration` with two methods. 
The `up()` method applies the schema change, and the `down()` method reverses it. 
This allows you to both migrate forward and roll back changes safely.
```php
<?php

use Phaseolies\Support\Facades\Schema;
use Phaseolies\Database\Migration\Blueprint;
use Phaseolies\Database\Migration\Migration;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('users', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->string('email')->unique();
            $table->string('password', 100);
            $table->string('remember_token', 100)->nullable();
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('users');
    }
};
```

## Running Migrations

Once your migration files are defined, you can apply all pending migrations with a 
single command. The system tracks which migrations have already been run, so only 
new ones are executed each time.

Run all pending migrations:
```bash
php pool migrate
```

Run migrations on a specific database connection:
```bash
php pool migrate --connection=mysql
```

Each migration is reported with the time it took:
```text
  2025_04_19_184307_create_users_table ................ 12ms DONE
  2025_04_19_184412_create_posts_table ................ 8ms DONE
```

### Batches

Migrations that run together share a **batch** number, which is what 
[`migrate:rollback`](#rolling-back-migrations) reverts. Pass `--step` to give every 
migration its own batch, so each one can be rolled back on its own:
```bash
php pool migrate --step
```

### Options

| Option | Description |
| --- | --- |
| `--connection=` | Run on a specific database connection |
| `--path=` | Run a single migration file |
| `--step` | Give every migration its own batch |
| `--pretend` | Print the SQL without running it. See [`Previewing the SQL`](#previewing-the-sql) |
| `--seed` | Run `db:seed` after migrating |
| `--force` | Skip the confirmation prompt in production |

> **Note:** In production (`app.env` is `production` or not set) the command asks for 
> confirmation before it runs. Without a terminal, such as in a deploy script, it 
> refuses unless you pass `--force`.

## Adding Columns to an Existing Table

As your application evolves, you will often need to add new columns to tables that 
already exist in the database. Rather than modifying the original migration, you 
create a new migration that targets the existing table, preserving your migration 
history.

Generate a migration targeting an existing table:
```bash
php pool make:migration add_company_name --table=users
```

Then use `Schema::table()` to modify the existing table:
```php
Schema::table('users', function (Blueprint $table) {
    $table->string('company_name', 50)->after('email');
});
```

> **Note:** The `after()` modifier is not supported by PostgreSQL. When used with 
> a PostgreSQL connection, it will be silently ignored.

You may add several columns, indexes, drops and renames in a single `Schema::table()` 
call. Each generated statement is executed separately, so this works the same on 
every driver. See [`Modifying Columns`](#modifying-columns), [`Dropping and Renaming Columns`](#dropping-and-renaming-columns) 
and [`Indexes`](#indexes) below.

## Running a Specific Migration

There are situations where you only want to execute one particular migration file 
without running the entire pending batch. This is useful when testing a single 
schema change or applying a hotfix to a specific table.

Run a single migration file:
```bash
php pool migrate --path=/schema/migrations/your_migration_file.php
```

Run a specific migration on a specific connection:
```bash
php pool migrate --connection=mysql --path=/your_migration_file.php
```

## Rolling Back Migrations

Roll back the last batch of migrations:
```bash
php pool migrate:rollback
```

This runs the `down()` method of every migration in the most recent batch, newest 
first, and removes their records so they can be run again.

Roll back a specific number of migrations, regardless of batch:
```bash
php pool migrate:rollback --step=2
```

Roll back one specific batch:
```bash
php pool migrate:rollback --batch=1
```

Roll back every migration:
```bash
php pool migrate:reset
```

> **Note:** Before anything is reverted, every migration to roll back is looked up 
> on disk. If the file of one of them no longer exists, the command stops with an 
> error and nothing is rolled back.

> **Note:** Batches are assigned when migrations run. Migrations that ran before 
> this behaviour was introduced each have their own batch, so rolling them back 
> goes one migration at a time.

## Migration Status

See which migrations have run, in which batch, when, and how long they took:
```bash
php pool migrate:status
```
```text
+--------------------------------------+---------+-------+---------------------+------+
| Migration                            | Status  | Batch | Ran at              | Time |
+--------------------------------------+---------+-------+---------------------+------+
| 2025_04_19_184307_create_users_table | Ran     | 1     | 2025-04-19 18:43:07 | 12ms |
| 2025_04_20_091500_create_posts_table | Pending | -     | -                   | -    |
+--------------------------------------+---------+-------+---------------------+------+
```

Show only the pending migrations:
```bash
php pool migrate:status --pending
```

With `--pending` the command exits with status `1` when anything is pending, which 
makes it usable as a check in CI or a deploy script. Use `--json` for 
machine-readable output.

### Modified and missing migrations

The status also warns about migrations that no longer match what was run:

| Status | Meaning |
| --- | --- |
| `Ran (modified)` | The migration file changed after it ran |
| `Ran (file missing)` | The migration ran, but its file is gone |

Changes to line endings are ignored when comparing files. Migrations that ran 
before this feature existed have no recorded checksum and are never reported as 
modified.

> **Note:** The `migrations` table gets three nullable columns (`checksum`, 
> `execution_time` and `ran_at`) the first time you migrate after upgrading. This 
> happens automatically.

## Previewing the SQL

Add `--pretend` to see the SQL a migration or rollback would run, without changing 
the database:
```bash
php pool migrate --pretend
php pool migrate:rollback --pretend
```
```text
  2025_04_19_184307_create_users_table
    CREATE TABLE `users` (id INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL, ...);
```

> **Note:** `--pretend` captures statements issued through the schema builder and 
> `DB::execute()`. Statements sent through `DB::statement()` are not captured.

## Transactions

On PostgreSQL and SQLite, each migration runs inside a transaction together with its 
record in the `migrations` table. If a migration fails halfway, nothing it did is 
kept, and you can fix it and run it again.

MySQL commits schema changes implicitly, so migrations cannot be wrapped there and 
run without a transaction.

Some statements cannot run inside a transaction, for example PostgreSQL's 
`CREATE INDEX CONCURRENTLY`. A migration can opt out:
```php
return new class extends Migration
{
    public bool $withinTransaction = false;

    public function up(): void
    {
        //
    }

    public function down(): void
    {
        //
    }
};
```

## Concurrent Runs

On MySQL and PostgreSQL, running or rolling back migrations takes a database lock. If 
two deployments start at the same time, the second one stops with the message 
`Another migration process is already running` instead of running the same 
migrations twice. The lock is released automatically when the command finishes. 
SQLite has a single writer and is not locked.

## Refreshing Migrations

The `migrate:fresh` command is a powerful tool for resetting your entire database 
schema. It drops all existing tables and re-runs every migration from the beginning, 
giving you a completely clean database state. This is particularly useful during 
development when you need to rebuild the schema from scratch.

Reset and re-run all migrations:
```bash
php pool migrate:fresh
```

Refresh a specific database connection:
```bash
php pool migrate:fresh --connection=mysql
```

Run the seeders afterwards:
```bash
php pool migrate:fresh --seed
```

`migrate:refresh` is the gentler option. It rolls back your migrations with their 
`down()` methods and runs them again, so tables that are not managed by your 
migrations are left alone:
```bash
php pool migrate:refresh
```

Roll back and re-run only the last few migrations:
```bash
php pool migrate:refresh --step=3
```

To drop every table without running any migration:
```bash
php pool db:wipe
```

| Command | Effect |
| --- | --- |
| `migrate:fresh` | Drops all tables, then runs every migration |
| `migrate:refresh` | Rolls back with `down()`, then runs every migration |
| `migrate:reset` | Rolls back every migration |
| `db:wipe` | Drops all tables |

> **Warning:** `migrate:fresh`, `migrate:refresh`, `migrate:reset` and `db:wipe` are 
> destructive. They always ask for confirmation, in every environment. Pass `--force` 
> to skip the question; without a terminal they refuse to run unless you do.

## Column Types

The migration system provides a comprehensive set of column types to cover every 
common data storage need. Each type maps to the most appropriate native database 
type for the active driver, so your migrations remain portable across MySQL, 
PostgreSQL, and SQLite.

Table and column names are quoted for you, so SQL keywords such as `from`, `to`, 
`order` or `groups` work as names:
```php
Schema::create('messages', function (Blueprint $table) {
    $table->id();
    $table->string('from');
    $table->string('to')->index();
});
```

Queries and models quote these names too. Only raw SQL, such as `whereRaw()` or 
`storedAs()`, needs you to quote them yourself.

### Primary Key

A primary key uniquely identifies each row in a table. The `id()` method creates 
an auto-incrementing unsigned big integer column and sets it as the primary key. 
For use cases that require a non-integer identifier, a UUID primary key is also 
supported.

Auto-incrementing unsigned big integer primary key
```php
$table->id();
```

With a custom column name
```php
$table->id('user_id');
```

UUID primary key
```php
$table->uuid('id')->primary();
```
This stored as CHAR(36) on MySQL, UUID on PostgreSQL, TEXT on SQLite

### String Types

String columns are used for storing text data of varying lengths. Choose the 
appropriate type based on the expected size of the content — using a more 
specific type can improve storage efficiency and query performance.

Variable-length string, default maximum of 255 characters
```php
$table->string('title');
```
With a custom length
```php
$table->string('title', 100);
```
Fixed-length string, padded to the defined length
```php
$table->char('code', 10);
```

Text columns for progressively larger content
```php
$table->tinyText('excerpt');    // up to 255 characters
$table->text('body');           // up to 65,535 characters
$table->mediumText('content');  // up to 16MB
$table->longText('article');    // up to 4GB
```

### Numeric Types

Numeric columns store integer and floating point data. Signed types can hold both 
positive and negative values, while unsigned types are restricted to non-negative 
values and offer a higher positive range. For financial data, always prefer 
`decimal` over `float` or `double` to avoid rounding errors.

Signed integers, ranging from smallest to largest storage size
```php
$table->tinyInteger('score');       // 1 byte
$table->smallInteger('views');      // 2 bytes
$table->mediumInteger('clicks');    // 3 bytes
$table->integer('count');           // 4 bytes
$table->bigInteger('total');        // 8 bytes
```

Unsigned integers — non-negative values only, larger positive range
```php
$table->unsignedTinyInteger('level');
$table->unsignedSmallInteger('rank');
$table->unsignedMediumInteger('hits');
$table->unsignedInteger('votes');
$table->unsignedBigInteger('user_id');
```

Floating point and exact numeric types
```php
$table->float('rate', 8, 2); // approximate, 8 digits total, 2 decimal places
$table->double('coefficient', 15, 8); // higher precision float
$table->decimal('amount', 10, 2);   // exact numeric, recommended for currency
```

### Auto-Incrementing Keys

Besides `id()` and `bigIncrements()`, smaller auto-incrementing primary keys are available. 
They are unsigned on MySQL and map to `SERIAL` / `SMALLSERIAL` on PostgreSQL.
```php
$table->increments('id');         // INT UNSIGNED
$table->tinyIncrements('id');     // TINYINT UNSIGNED
$table->smallIncrements('id');    // SMALLINT UNSIGNED
$table->mediumIncrements('id');   // MEDIUMINT UNSIGNED
```

### Boolean

Boolean columns store binary true/false values and are commonly used for feature 
flags, status indicators, and permission checks. The underlying storage type 
varies by driver but behaves consistently as `true` or `false` at the application 
level.
```php
$table->boolean('is_active');
```

This Stored as TINYINT(1) on MySQL, BOOLEAN on PostgreSQL, INTEGER on SQLite

### Date and Time Types

Date and time columns cover the full range of temporal data needs, from storing 
just a date or time value to full timestamps with timezone awareness. Choose 
timezone-aware variants when your application serves users across multiple 
time zones.
```php
$table->date('published_on');           // Date only (YYYY-MM-DD)
$table->time('opens_at');               // Time only (HH:MM:SS)
$table->timeTz('opens_at_tz');          // Time only, with timezone
$table->dateTime('scheduled_at');       // Date and time, no timezone
$table->dateTimeTz('scheduled_at_tz'); // Date and time, with timezone
$table->timestamp('processed_at');      // Timestamp, no timezone
$table->timestampTz('processed_at_tz'); // Timestamp, with timezone
$table->year('graduation_year');        // Year value only
```

Shorthand timestamp columns. Adds nullable `created_at` and `updated_at` columns
```php
$table->timestamps();
```

Same as timestamps() but with timezone awareness
```php
$table->timestampsTz();
```

Adds a nullable deleted_at column for soft deletion. See [`Soft Deletes`](/versions/4.x/soft-deletes) for how to use it with models.
```php
$table->softDeletes();
```

### Binary Types

Binary columns store raw binary data such as files, images, or serialized content. 
Use the most appropriately sized type for your data to avoid unnecessary storage 
overhead. For very large files, consider storing them on the filesystem and saving 
only the path in the database.
```php
$table->binary('data');         // BLOB, up to 65,535 bytes
$table->tinyBlob('thumbnail');  // Up to 255 bytes
$table->blob('image');          // Up to 65,535 bytes
$table->mediumBlob('document'); // Up to 16MB
$table->longBlob('video');      // Up to 4GB
```

### JSON

JSON columns allow you to store structured data — such as configuration objects, 
arrays, or key-value pairs — directly in the database without requiring a separate 
table. This is particularly useful for data with a flexible or variable structure.

Standard JSON column
```php
$table->json('settings');
```

Binary JSON on PostgreSQL; falls back to JSON on other drivers
```php
$table->jsonb('metadata');
```

Array-compatible JSON column
```php
$table->jsonArray('tags');
```

### Special Types

These column types handle specific data formats that don't fit neatly into the 
standard string or numeric categories. They provide built-in validation semantics 
at the database level and improve both clarity and data integrity.

 A column restricted to a predefined set of string values
```php
$table->enum('status', ['active', 'inactive', 'pending']);
```

You can define nullable enum
```php
$table->enumNullable('role', ['admin', 'editor', 'viewer']);
```

Allows storing multiple values from a predefined set in one column (MySQL only). Falls back to TEXT on other drivers
```php
$table->set('permissions', ['read', 'write', 'delete']);
```

UUID stored as CHAR(36) on MySQL, UUID on PostgreSQL, TEXT on SQLite
```php
$table->uuid('reference_id');
```

Network address types
```php
$table->ipAddress('last_login_ip');  // Stores IPv4 and IPv6 addresses
$table->macAddress('device_mac');    // Stores MAC addresses
```

Bit flag column, useful for compact storage of multiple boolean flags
```php
$table->bit('flags', 8);
```

ULID stored as CHAR(26)
```php
$table->ulid('reference');
```

Common helper columns
```php
$table->rememberToken();                 // nullable VARCHAR(100) remember_token
$table->softDeletes();                   // nullable deleted_at timestamp
$table->softDeletes('removed_at');       // custom column name
$table->softDeletesTz();                 // timezone aware variant
$table->nullableTimestamps();            // alias of timestamps()
```

Polymorphic relation columns. `morphs()` creates `{name}_type` and `{name}_id` together 
with a composite index on both:
```php
$table->morphs('taggable');
$table->nullableMorphs('taggable');
$table->uuidMorphs('taggable');
$table->ulidMorphs('taggable');
```

### Fractional Seconds Precision

`timestamp`, `timestampTz`, `dateTime`, `dateTimeTz`, `time`, `timeTz` and `timestamps()` 
accept an optional precision (MySQL and PostgreSQL):
```php
$table->timestamp('processed_at', 3);   // TIMESTAMP(3)
$table->timestamps(6);
```

### Spatial / GIS Types

Spatial columns store geometric and geographic data for use with GIS (Geographic 
Information System) operations. These types enable advanced spatial queries such 
as distance calculations, boundary checks, and region overlaps. Full spatial 
support depends on your database driver and installed extensions.
```php
$table->geometry('shape');                       // Any geometry type
$table->point('location');                       // A single coordinate point
$table->lineString('route');                     // A sequence of points forming a line
$table->polygon('boundary');                     // A closed shape defined by multiple points
$table->geometryCollection('regions');           // A collection of mixed geometry objects
$table->multiPoint('stops');                     // Multiple point geometries
$table->multiLineString('paths');                // Multiple linestring geometries
$table->multiPolygon('zones');                   // Multiple polygon geometries
```

## Column Modifiers

Column modifiers refine the behavior and constraints of a column definition. They 
are chained directly onto the column method and can be combined as needed. Modifiers 
affect nullability, default values, indexing, and column positioning.

Allow the column to store NULL values
```php
$table->string('middle_name')->nullable();
```

Set a default value when none is provided
```php
$table->boolean('is_active')->default(true);
$table->string('role')->default('editor');
$table->integer('score')->default(0);
```

Enforce uniqueness across all rows for this column
```php
$table->string('email')->unique();
```

Add a plain (non-unique) index to improve query performance
```php
$table->string('slug')->index();
```

Give the index or unique constraint a custom name
```php
$table->string('slug')->index('posts_slug_lookup');
$table->string('email')->unique('users_email_uq');
```

Add a full text or spatial index on a single column
```php
$table->text('body')->fullText();
$table->point('location')->spatialIndex();
```

Position the column immediately after another column, or first in the table (MySQL only).
```php
$table->string('company')->after('email');
$table->string('uuid')->first();
```
>  Silently ignored on PostgreSQL and SQLite

Add a comment to the column (MySQL and PostgreSQL, ignored on SQLite)
```php
$table->integer('votes')->comment('Total votes received');
```

Mark a numeric column `UNSIGNED` (MySQL only, ignored elsewhere)
```php
$table->integer('votes')->unsigned();
```

Use the current time as the default, and optionally refresh it on every update (`useCurrentOnUpdate` is MySQL only)
```php
$table->timestamp('created_at')->useCurrent();
$table->timestamp('updated_at')->useCurrent()->useCurrentOnUpdate();
```

Make an integer column auto-incrementing (it must also be a key on MySQL)
```php
$table->integer('sequence')->autoIncrement()->unique();
```

Set the character set (MySQL only) and collation
```php
$table->string('code')->charset('utf8mb4')->collation('utf8mb4_bin');
```

Generated columns, calculated by the database from other columns
```php
$table->integer('price');
$table->integer('price_with_tax')->storedAs('price * 1.2');   // stored on disk
$table->integer('price_double')->virtualAs('price * 2');      // computed on read
```
> Generated columns cannot have a default value. `storedAs()` cannot be added to an existing table on SQLite.

Hide the column from `SELECT *` (MySQL 8+ only)
```php
$table->string('internal_notes')->nullable()->invisible();
```

Explicitly make a column `NOT NULL` again, for example when modifying it
```php
$table->string('title')->nullable(false);
```

## Modifying Columns

Use `change()` inside `Schema::table()` to alter an existing column. Every attribute 
of the column must be restated: anything you do not declare (such as `nullable()` 
or `default()`) is reset.
```php
Schema::table('posts', function (Blueprint $table) {
    $table->string('title', 100)->nullable()->change();
});
```

> **Note:** `change()` is supported on MySQL (`MODIFY COLUMN`) and PostgreSQL 
> (`ALTER COLUMN`). SQLite cannot modify columns, so a `RuntimeException` is thrown. 
> On SQLite, create a new table, copy the data, and drop the old table instead.

## Dropping and Renaming Columns
```php
Schema::table('users', function (Blueprint $table) {
    $table->dropColumn('legacy');                  // one column
    $table->dropColumn(['phone', 'fax']);          // several columns
    $table->renameColumn('name', 'full_name');
});
```

Helpers for the common column groups
```php
$table->dropTimestamps();            // created_at and updated_at
$table->dropSoftDeletes();           // deleted_at (pass a name for a custom column)
$table->dropRememberToken();
$table->dropMorphs('taggable');      // columns and their composite index
$table->dropConstrainedForeignId('user_id');   // foreign key and column
```

The same operations are available directly on the `Schema` facade:
```php
Schema::dropColumns('users', ['phone', 'fax']);
Schema::renameColumn('users', 'name', 'full_name');
```

> **Note:** SQLite refuses to drop a column that is indexed, unique, or part of a 
> primary or foreign key. Drop the index first.

## Indexes

Besides the column modifiers above, indexes can be declared at table level. This is 
required for composite indexes (spanning several columns).
```php
Schema::table('posts', function (Blueprint $table) {
    $table->index('slug');
    $table->index(['author_id', 'published_at']);              // composite
    $table->index('slug', 'posts_slug_lookup');                // custom name
    $table->index('payload', null, 'hash');                    // algorithm (MySQL / PostgreSQL)
    $table->unique(['author_id', 'slug']);
    $table->fullText('body');                                  // MySQL and PostgreSQL
    $table->spatialIndex('location');                          // MySQL and PostgreSQL
    $table->primary(['post_id', 'tag_id']);                    // composite primary key
});
```

`index()` returns an object you can chain: `$table->index(['a', 'b'])->name('my_idx')->algorithm('hash');`

When no name is given, one is generated: `idx_{table}_{columns}` for indexes and 
`{table}_{columns}_unique`, `_fulltext`, `_spatial` for the others (shortened with 
a hash if longer than 63 characters).

### Dropping Indexes

Pass the index name, or the same column array used to create it:
```php
Schema::table('posts', function (Blueprint $table) {
    $table->dropIndex('posts_slug_lookup');
    $table->dropIndex(['author_id', 'published_at']);
    $table->dropUnique(['author_id', 'slug']);
    $table->dropFullText(['body']);
    $table->dropSpatialIndex(['location']);
    $table->dropPrimary();
    $table->renameIndex('old_name', 'new_name');   // not supported on SQLite
});
```

### Driver Notes

| Feature | MySQL | PostgreSQL | SQLite |
|---|---|---|---|
| Composite index / unique | Yes | Yes | Yes (unique is created as a unique index) |
| Full text index | `FULLTEXT` | GIN `to_tsvector('english', ...)` | Not supported |
| Spatial index | `SPATIAL` | GiST | Not supported |
| Add / drop primary key on existing table | Yes | Yes | Not supported |
| Rename index | Yes | Yes | Not supported |

## Table Options

Set options on the blueprint inside `Schema::create()`:
```php
Schema::create('posts', function (Blueprint $table) {
    $table->engine('InnoDB');              // MySQL
    $table->charset('utf8mb4');            // MySQL
    $table->collation('utf8mb4_unicode_ci'); // MySQL
    $table->comment('Blog posts');         // MySQL and PostgreSQL
    $table->id();
});
```

Create a temporary table that is dropped when the connection closes:
```php
Schema::create('scratch', function (Blueprint $table) {
    $table->temporary();
    $table->id();
});
```

## Checking If a Table Exists

Before modifying a table or running conditional schema logic, you may want to 
verify that a table actually exists in the database. The `hasTable()` method 
returns a boolean and works with any configured connection, making it safe to 
use in both migrations and application code.
```php
use Phaseolies\Support\Facades\Schema;

if (Schema::hasTable('users')) {
    // The table exists — safe to proceed
}
```

## Inspecting the Schema

Besides `hasTable()`, the schema builder can check columns and indexes:
```php
Schema::hasColumn('users', 'email');                 // bool
Schema::hasColumns('users', ['email', 'name']);      // bool, true only if all exist
Schema::getColumnListing('users');                   // ['id', 'name', 'email', ...]
Schema::hasIndex('users', 'users_email_unique');     // by name
Schema::hasIndex('users', ['email']);                // by column list
```

## Renaming and Dropping Tables with Schema
```php
Schema::rename('posts', 'articles');
Schema::drop('articles');            // fails if the table does not exist
Schema::dropIfExists('articles');
```

## Dropping and Truncating Tables

Sometimes you need to completely remove a table or clear all its data during 
development or as part of a migration rollback. The following methods allow you 
to drop or truncate tables directly using an expressive, chainable syntax.

### Dropping a Table

Dropping a table removes it entirely from the database along with all its data 
and structure. This operation is irreversible, so use it with caution in 
production environments.
```php
use Phaseolies\Support\Facades\DB;

DB::table('users')->drop();
```

### Truncating a Table

Truncating a table removes all rows but keeps the table structure intact. This 
is faster than individually deleting all rows and is commonly used to reset 
data during testing or local development.

Remove all rows but preserve the table structure
```php
DB::table('users')->truncate();
```

Remove all rows and reset the auto-increment counter back to 1
```php
DB::table('users')->truncate(true);
```

## Foreign Key Constraints

Foreign keys enforce referential integrity between tables by ensuring that a 
value in one table must correspond to an existing value in another. The migration 
system provides a clean, expressive API for defining and managing foreign key 
constraints that works consistently across all supported database drivers.

### Disabling and Enabling Constraints

When performing bulk operations such as seeding, truncating, or importing data, 
you may need to temporarily disable foreign key constraint checks to avoid 
integrity errors. Always re-enable constraints immediately after your operation 
completes to maintain data integrity.
```php
use Phaseolies\Support\Facades\Schema;

Schema::disableForeignKeyConstraints();
// ... perform bulk operation
Schema::enableForeignKeyConstraints();
```

### Defining Foreign Keys

There are two ways to define a foreign key: a shorthand method that infers the 
column name and referenced table from a model class, or an explicit definition 
that gives you full control over every aspect of the constraint.

Shorthand — infers column name and referenced table from the model
```php
use App\Models\User;

Schema::create('posts', function (Blueprint $table) {
    $table->id();
    $table->foreignIdFor(User::class)->nullable();
});
```

Fluent definition with `foreignId()` and `constrained()`. The referenced table is 
guessed from the column name (`user_id` → `users`, `category_id` → `categories`); 
pass a table and column to override it. Call `nullable()` before `constrained()`.
```php
Schema::create('posts', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->cascadeOnDelete();
    $table->foreignId('editor_id')->nullable()->constrained('users')->nullOnDelete();
    $table->foreignId('owner_id')->constrained('people', 'pk');
});
```

`foreignUuid()` and `foreignUlid()` work the same way for UUID and ULID keys.

Explicit definition — full control over column and reference
```php
use App\Models\User;

Schema::create('posts', function (Blueprint $table) {
    $table->id();
    $table->unsignedBigInteger('user_id');
    $table->foreign('user_id')->references('id')->on('users');
});
```
Composite foreign keys and custom constraint names
```php
$table->foreign(['tenant_id', 'user_id'])
    ->references(['tenant_id', 'id'])
    ->on('users')
    ->name('fk_posts_tenant_user');
```

### Dropping Foreign Keys

Pass the constraint name, or the column array (resolved to `fk_{table}_{columns}`):
```php
Schema::table('posts', function (Blueprint $table) {
    $table->dropForeign(['user_id']);
    $table->dropForeign('fk_posts_tenant_user');
    $table->dropConstrainedForeignId('editor_id');   // constraint and column
});
```

> **SQLite:** foreign keys are written inside `CREATE TABLE` because SQLite cannot add 
> them afterwards. Adding or dropping a foreign key on an existing SQLite table throws 
> a `RuntimeException`; declare it in the original create migration instead.

### Cascade Actions

Cascade actions define what happens to related rows when a referenced record is 
updated or deleted. Setting the appropriate cascade action is important for 
maintaining data consistency and avoiding orphaned records in your database.

Via foreignIdFor shorthand (first bool = onDeleteCascade, second = onUpdateCascade)
```php
$table->foreignIdFor(User::class, true, true);
```

Inline cascade definition
```php
$table->foreign('user_id')
    ->references('id')
    ->on('users')
    ->onDelete('CASCADE');
```

Named shortcut methods for common cascade behaviors
```php
$table->foreign('user_id')->references('id')->on('users')->cascadeOnDelete();
$table->foreign('user_id')->references('id')->on('users')->restrictOnDelete();
$table->foreign('user_id')->references('id')->on('users')->nullOnDelete();
$table->foreign('user_id')->references('id')->on('users')->cascadeOnUpdate();
$table->foreign('user_id')->references('id')->on('users')->restrictOnUpdate();
$table->foreign('user_id')->references('id')->on('users')->nullOnUpdate();
$table->foreign('user_id')->references('id')->on('users')->noActionOnDelete();
$table->foreign('user_id')->references('id')->on('users')->noActionOnUpdate();
```

The same methods are available after `constrained()`:
```php
$table->foreignId('user_id')->constrained()->cascadeOnDelete()->cascadeOnUpdate();
```

## Running Migrations on a Specific Connection

For applications that use multiple databases — such as multi-tenant systems, 
modular architectures, or reporting databases — you can target any configured 
connection when running migrations. The `Schema::connection()` method returns 
a schema builder instance configured for the specified connection, and all 
operations chain naturally from it.
```php
return new class extends Migration
{
    public function up(): void
    {
        Schema::connection('mysql_second')->create('reports', function (Blueprint $table) {
            $table->id();
            $table->string('title');
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::connection('mysql_second')->dropIfExists('reports');
    }
};
```

All schema operations support connection chaining, giving you full control over 
which database each operation targets:

Check whether a table exists on a specific connection
```php
use Phaseolies\Support\Facades\Schema;

if (Schema::connection('mysql_second')->hasTable('users')) {
    //
}
```

Drop a table on a specific connection
```php
Schema::connection('archive_db')->dropIfExists('logs');
```

Manage foreign key constraints on a specific connection
```php
Schema::connection('tenant_db')->disableForeignKeyConstraints();

Schema::connection('tenant_db')->create('orders', function (Blueprint $table) {
    $table->id();
    $table->timestamps();
});

Schema::connection('tenant_db')->enableForeignKeyConstraints();
```