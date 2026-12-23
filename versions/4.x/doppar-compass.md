---
title: Doppar Compass
description: Doppar Compass documentation — full-text search for models with database, Meilisearch, Typesense, Elasticsearch, Algolia and TNTSearch drivers
meta:
  - name: keywords
    content: Compass, Full-Text Search, Meilisearch, Typesense, Elasticsearch, Algolia, TNTSearch, Doppar
---

## Compass

Doppar Compass adds full-text search to your models. You choose which fields of a model can be searched, and Compass keeps the search index up to date as records are created, updated, deleted and restored. Searching returns your own models, best match first, with filters, sorting and pagination.

Compass is a driver-based system. By default it searches your own MySQL, PostgreSQL or SQLite database, so there is no extra server to run. When your application outgrows that, you can move to Meilisearch, Typesense, Elasticsearch, Algolia or TNTSearch by changing one setting, without changing your search code.

Compass finds records by the *words* they contain. To find records by their *meaning*, see [Embeds](/versions/4.x/doppar-embeds).

## Supported Drivers
Doppar Compass ships with eight drivers. Each one stores and searches the index differently, so you can choose the one that fits your application:

| Driver | Searches in | Best for |
| --- | --- | --- |
| `database` | Your MySQL, PostgreSQL or SQLite database | Getting started. This is the default. Always up to date, with nothing to import. |
| `meilisearch` | A Meilisearch server | Fast search that tolerates typing mistakes. |
| `typesense` | A Typesense server | Fast search that tolerates typing mistakes. |
| `elasticsearch` | An Elasticsearch server | Large datasets, and teams that already run Elasticsearch. |
| `algolia` | Algolia's hosted service | Hosted search with no server to manage. |
| `tnt` | Index files on the local disk | Applications that run on a single server. |
| `memory` | The current PHP process | Tests. The index is lost when the process ends. |
| `null` | Nothing | Turning search and indexing off. |

## Installation
You may install Doppar Compass via the composer require command:
```bash
composer require doppar/compass
```

### Register Launcher
Next, register the Compass launcher so that Doppar can initialize it properly. Open your `runtime/config/app.php` file and add the `CompassLauncher` to the launchers array:
```php
'launchers' => [
    // Other launchers
    \Doppar\Compass\CompassLauncher::class,
],
```

This step ensures that Doppar knows about Compass and can load its functionality when the application boots.

### Publish Configuration
Now we need to publish the configuration file by running this pool command.
```bash
php pool vendor:publish --launcher="Doppar\Compass\CompassLauncher"
```

This creates `runtime/config/compass.php`, where you choose the driver and change its settings.

## Quick Start
To make a model searchable, add the `Searchable` trait and mark its fields with the `#[Indexed]` attribute. You then create the index once and start searching.

### Make Your Model Searchable
The following `Post` model can be searched by its title and body. A match in the title counts three times as much as a match in the body:
```php
<?php

namespace App\Models;

use Doppar\Compass\Attributes\Indexed;
use Doppar\Compass\Concerns\Searchable;
use Phaseolies\Database\Entity\Model;

#[Indexed('title', weight: 3)]
#[Indexed('body')]
#[Indexed('status', searchable: false, filterable: true)]
#[Indexed('views', type: 'integer', searchable: false, filterable: true, sortable: true)]
class Post extends Model
{
    use Searchable;
}
```

The `status` and `views` fields are not searched for words. They are declared so that results can be filtered and sorted by them.

### Import Existing Records
Create the index and send the records you already have to it:
```bash
php pool compass:import Post
```

New and changed records are indexed automatically from now on.

### Search Your Model
Call the `locate()` method with the words to search for:
```php
<?php

namespace App\Http\Controllers;

use App\Models\Post;
use Phaseolies\Http\Request;
use Phaseolies\Support\Router\Attributes\Route;

class PostController extends Controller
{
    #[Route(uri: 'posts/search')]
    public function search(Request $request)
    {
        return Post::locate($request->input('q'))
            ->where('status', 'published')
            ->paginate(15);
    }
}
```

## The Indexed Attribute
The `#[Indexed]` attribute describes one field of the search index. It accepts the following arguments:

| Argument | Type | Default | Description |
| --- | --- | --- | --- |
| `field` | string | | The name of the field. |
| `weight` | int | `1` | How much a match in this field counts towards relevance. |
| `type` | string | From the model's casts | `string`, `string[]`, `integer`, `float`, `boolean` or `datetime`. |
| `searchable` | bool | `true` | Match search words against this field. |
| `filterable` | bool | `false` | Allow the field in `where()`, `whereIn()` and `whereNotIn()`. |
| `sortable` | bool | `false` | Allow the field in `orderBy()`. |

### Using the Attribute on a Property
You can also place the attribute on a property. The field name is then the name of the property:
```php
#[Indexed(weight: 3)]
protected $title;
```

> With a declared property, `$this->title` *inside* the model reads that empty property instead of the column. Put the attribute on the class if the model's own methods read the field.

## Searching
The `locate()` method starts a search. Every word must match in one of the searchable fields. The last word also matches as a prefix, so results appear while a visitor is still typing. An empty term matches every record.

### Retrieving Results
Use `get()` to retrieve the matching models, best match first:
```php
$posts = Post::locate('fast framework')->get();
```

Use `first()` to retrieve only the best match, or `null` when nothing matches:
```php
$post = Post::locate('fast framework')->first();
```

Use `count()` for the number of matches, and `keys()` for the primary keys without loading the models:
```php
$total = Post::locate('fast framework')->count();

$keys = Post::locate('fast framework')->keys();
```

### Paginating Results
The `paginate()` method returns the same structure as the query builder's `paginate()`, and reads the page number from the request:
```php
$posts = Post::locate('fast framework')->paginate(15);
```

### Filtering Results
Narrow the results with `where()`, `whereIn()` and `whereNotIn()`. Every field you filter by must be declared `filterable`:
```php
$posts = Post::locate('framework')
    ->where('status', 'published')
    ->where('views', '>=', 100)
    ->get();

$posts = Post::locate('framework')
    ->whereNotIn('status', ['draft', 'archived'])
    ->get();
```

The supported operators are `=`, `!=`, `>`, `>=`, `<` and `<=`.

> Records that have no value in the field are kept by `!=` and `whereNotIn()`.

### Sorting and Limiting Results
Results are ordered by relevance. To order them by a field instead, declare it `sortable` and call `orderBy()`:
```php
$posts = Post::locate('framework')
    ->orderBy('views', 'desc')
    ->limit(10)
    ->get();
```

Without a limit, you get as many records as the model's `$pageSize`.

### Loading Relations
Use the `query()` method to adjust the database query that loads the matching models, for example to embed a relation:
```php
$posts = Post::locate('framework')
    ->query(fn ($query) => $query->embed('user'))
    ->get();
```

> Use filters, not `query()`, to narrow the results. Search engines count and paginate before the models are loaded.

### Using Another Driver
The `using()` method runs a single search on a driver other than the default one:
```php
$posts = Post::locate('framework')->using('meilisearch')->get();
```

### Passing Options to the Search Engine
The `options()` method adds parameters to the request that is sent to the search engine, and `raw()` returns the engine's own response:
```php
$response = Post::locate('framework')
    ->options(['showRankingScore' => true])
    ->raw();
```

## Drivers and Configuration
Set the default driver in your `env.toml` file:
```toml
COMPASS_DRIVER = "meilisearch"
```

After switching to another driver, run `compass:import` for each searchable model. The `database` driver does not need it.

> Set `COMPASS_PREFIX` when several applications or environments share one search server. It is added to the name of every index.

### Database Driver
The `database` driver searches the model's own table, so results are always up to date.

MySQL needs a full-text index on the searchable fields. Create it with a pool command:
```bash
php pool compass:index Post
```

Or add it in a migration:
```php
$table->fullText(['title', 'body']);
```

If your fields have different weights, MySQL also needs one full-text index per field. The `compass:index` command adds them for you. MySQL ignores very common words and, by default, words shorter than three letters.

> MySQL blocks writes to the table while it builds a full-text index. On a large table, create it at a quiet time.

PostgreSQL works without an index, but large tables need one. Create it with the same command:
```bash
php pool compass:index Post
```

The command stores the prepared text of your records in a separate table, whose name starts with `compass_text_`. Database triggers keep that table up to date, and your application can keep writing while the command runs. The table takes extra disk space, which can be more than the size of the original table when the text is long. Run the command again after you change the searchable fields or recreate the table.

> `$table->fullText()` also works on PostgreSQL, but a search that matches many records is much slower than with `compass:index`. If you ran `compass:index` with Compass 4.0.2 or earlier, run it again to get the faster index.

SQLite needs its FTS5 extension, and Compass creates everything else on the first search.

### Meilisearch Driver
Add the address and key of your server to `env.toml`:
```toml
COMPASS_DRIVER = "meilisearch"
MEILISEARCH_HOST = "http://127.0.0.1:7700"
MEILISEARCH_KEY = "your-key"
```

> If you created an index with Compass 4.0.2 or earlier, run `compass:index` for the model once. Without it, Meilisearch counts and paginates only the first 1,000 results.

### Typesense Driver
Add the address and key of your server to `env.toml`:
```toml
COMPASS_DRIVER = "typesense"
TYPESENSE_HOST = "http://127.0.0.1:8108"
TYPESENSE_KEY = "your-key"
```

### Elasticsearch Driver
Add the address of your server to `env.toml`, with either an API key or a username and password:
```toml
COMPASS_DRIVER = "elasticsearch"
ELASTICSEARCH_HOST = "http://127.0.0.1:9200"
ELASTICSEARCH_KEY = "your-key"
# ELASTICSEARCH_USERNAME = "elastic"
# ELASTICSEARCH_PASSWORD = "your-password"
```

To tolerate typing mistakes, set `fuzziness` to `AUTO` in `runtime/config/compass.php`. Only the first 10,000 results of a search can be paginated.

### Algolia Driver
Add your application ID and key to `env.toml`:
```toml
COMPASS_DRIVER = "algolia"
ALGOLIA_APP_ID = "your-app-id"
ALGOLIA_SECRET = "your-key"
```

Algolia's default Write key is not enough, because Compass also creates and configures the index. Use the Admin key, or a key with the `search`, `addObject`, `deleteObject`, `deleteIndex`, `settings` and `editSettings` permissions.

A search can be ordered by one field only, and only the first 1,000 results can be paginated.

> Algolia sorts through replicas, which are copies of the index. Compass creates two for every `sortable` field, and they count towards your Algolia usage.

### TNTSearch Driver
Install the TNTSearch package, then select the `tnt` driver:
```bash
composer require teamtnt/tntsearch
```

The index files are stored in `storage/compass`. Filters and sorting run on your database table.

> Each server keeps its own index files, so do not use this driver when your application runs on several servers.

This driver suits small and medium tables. Every search reads all of its matches before it returns a page, so with more than about 100,000 records choose the `database` driver or a search server.

## Keeping the Index Up to Date
A search engine keeps its own copy of your records, called the index. Your database holds the real data, and the index is only used for searching. Compass updates the index for you whenever a searchable model changes:

| Change | What happens to the index |
| --- | --- |
| `Post::create([...])` | The record is added, so it can be found. |
| `$post->update([...])` | The old copy is replaced, so only the new text is found. |
| `$post->delete()` | The record is removed, so it is no longer found. |
| `$post->restore()` | A soft deleted record is added again. |

> Search engines process changes in the background, so a change can take a moment to appear in the results. With Elasticsearch this is about one second by default.

The `database` driver has no separate index. It searches your table directly, so its results are always up to date and nothing in this section is needed for it.

### Database Transactions
Inside a database transaction, Compass waits for the commit before it updates the index. If the transaction is rolled back, the index is not changed, so a record that was never saved cannot appear in the results:
```php
use Phaseolies\Support\Facades\DB;

DB::beginTransaction();

Post::create(['title' => 'Doppar framework', 'body' => 'Fast']);

DB::rollBack(); // the post is not saved and not indexed
```

This also means that a record you create inside a transaction can only be found after the commit.

### Bulk Operations
An `update()` or `delete()` on a query, and bulk methods such as `saveMany()`, do not fire [model hooks](/versions/4.x/hooks), so Compass does not notice the change. For a query, call `withHooks()` to keep the index up to date:
```php
Post::query()
    ->where('user_id', 5)
    ->withHooks()
    ->update(['status' => 'published']);
```

This loads and saves every matching record one by one. For a large number of records, run the bulk query first and then refresh them with the `Compass` facade:
```php
use Doppar\Compass\Facades\Compass;

Post::query()->where('user_id', 5)->update(['status' => 'published']);

Compass::sync(Post::query()->where('user_id', 5)->get());
```

After a bulk delete the records can no longer be loaded, so pass their primary keys to `syncKeys()` instead. Keys that no longer exist in the database are removed from the index:
```php
Compass::syncKeys(Post::class, [1, 2, 3]);
```

### Pausing Index Updates
Use `withoutSyncing()` to change records without updating the index:
```php
Compass::withoutSyncing(function () {
    Post::find(1)->update(['title' => 'New title']);
});
```

### Updating in the Background
With an external search engine, you can move index updates to the [queue](/versions/4.x/doppar-queue), so that requests do not wait for them. Install `doppar/queue`, then enable it in `env.toml`:
```toml
COMPASS_QUEUE = true
COMPASS_QUEUE_NAME = "search"
```

Now run a worker for that queue:
```bash
php pool queue:run --queue=search
```

The worker reads each record again before indexing it, so a job that runs late still stores the latest version. A job that fails is tried again after 10 seconds, then after 1, 5, 15 and 60 minutes.

### When the Search Engine Is Down
Saving a record never fails because the search engine is down. The record is stored in your database, and Compass writes the error to your log.

What happens to the index depends on the queue. With the queue enabled, the change is indexed once the search engine is back. Without it, the change is missing from the index, and the request waits until the connection times out. Use the queue for every external search engine in production.

To index changes that were missed, import the model again:
```bash
php pool compass:import Post
```

An import adds and updates records, but it does not remove records that were deleted during the outage. Use `--fresh` to rebuild the index completely. The index is empty at first, so searches are incomplete until the import finishes.

> Searching, `compass:import` and `Compass::sync()` still throw a `DriverException` when the search engine cannot be reached. An import first tries again for about 30 seconds.

## Customizing the Index
You can override the following methods on a searchable model. The `database` driver searches the table directly, so these methods have no effect there and every indexed field must be a column.

### Customizing the Indexed Data
Override `toSearchDocument()` to change the values stored in the index, for example to add the name of the author:
```php
#[Indexed('author')]
class Post extends Model
{
    use Searchable;

    /**
     * Get the values stored in the search index.
     *
     * @return array<string, mixed>
     */
    public function toSearchDocument(): array
    {
        return [...$this->indexedAttributes(), 'author' => $this->user?->name];
    }
}
```

> A change to the author does not change the post. Call `Compass::sync()` with the author's posts when you need them refreshed.

### Conditionally Indexing Records
Override `shouldBeSearchable()` to decide which records belong in the index. A record that stops matching is removed from it:
```php
/**
 * Determine if the record belongs in the search index.
 *
 * @return bool
 */
public function shouldBeSearchable(): bool
{
    return $this->status === 'published';
}
```

### Customizing the Import Query
Override `searchIndexQuery()` to adjust the query that loads records for indexing, for example to embed the relations used in `toSearchDocument()`:
```php
/**
 * Adjust the query that loads records for indexing.
 *
 * @param Builder $query
 * @return Builder
 */
public function searchIndexQuery(Builder $query): Builder
{
    return $query->embed('user');
}
```

### Customizing the Index Name
By default the index is named after the model's table. Override `searchIndexName()` to change it:
```php
/**
 * Get the name of the model's search index.
 *
 * @return string
 */
public function searchIndexName(): string
{
    return 'blog_posts';
}
```

## Compass Commands
Doppar provides a set of pool commands to manage your search indexes. Each command accepts several models at once, and looks up short names in `App\Models`.

### Import Records
Creates the index and sends every record of the model to it.
```bash
# Import all posts
php pool compass:import Post

# Import several models, 1000 records at a time
php pool compass:import Post Product --chunk=1000

# Empty the index first
php pool compass:import Post --fresh
```

> Run the command with `--fresh` after you change the `#[Indexed]` fields of a model.

### Create an Index
Creates the index and applies its settings, without importing any records.
```bash
php pool compass:index Post
```

### Empty an Index
Removes every record of the model from the index. Your database is not changed.
```bash
php pool compass:flush Post
```

## Custom Drivers
You can add your own search engine by implementing `Doppar\Compass\Contracts\SearchDriver` and registering it, for example in a launcher:
```php
use Doppar\Compass\Facades\Compass;

Compass::extend('solr', function (array $config) {
    return new SolrDriver($config);
});
```

Then add its settings to `runtime/config/compass.php`:
```php
'drivers' => [
    'solr' => ['host' => env('SOLR_HOST', 'http://127.0.0.1:8983')],
],
```

The driver receives these settings as `$config`. Select it with `COMPASS_DRIVER = "solr"`.

## Testing
The `memory` driver keeps the index in the current process, so tests do not need a search server. In your test environment's `env.toml`:
```toml
COMPASS_DRIVER = "memory"
```

Then in a test:
```php
Post::create(['title' => 'Doppar framework', 'body' => 'Fast', 'status' => 'published']);

$this->assertSame(1, Post::locate('doppar')->count());
```

Use the `null` driver when search does not matter to the test.
