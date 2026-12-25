---
title: Relationships
description: Doppar Entity Relationships page
meta:
  - name: keywords
    content: Entity Relationships
---

## Relationships
Doppar Entity provides a powerful relationship system for defining and working with connections between related database records. Instead of manually managing foreign keys and separate queries, relationships allow your models to describe how their data is connected and provide an expressive interface for retrieving and querying related records.

Relationships are defined as methods on your Entity models and can represent common database associations such as one-to-one, one-to-many, and many-to-many relationships. Once defined, these relationships can be accessed through dynamic relationship properties, while the relationship methods themselves can be used as query builders to apply additional conditions, sorting, and other query constraints.

Doppar also provides flexible tools for efficiently loading and querying related data. With embed(), you can eager load relationships and nested relationships while selecting only the fields you need, applying conditions, and avoiding unnecessary database queries. Relationship existence and absence can also be used as query constraints, allowing you to retrieve records based on whether matching related records exist.

For applications that need relationship statistics, embedCount() provides a convenient way to retrieve counts of related records without loading the complete relationships. These counts can be filtered with conditions and combined with relationship loading, giving you precise control over how related data is retrieved. embedSum(), embedAvg(), embedMin() and embedMax() do the same for the values of a related column.

In the following sections, we’ll explore how to define one-to-one, one-to-many, and many-to-many relationships, work with inverse relationships and pivot data, load nested relationships efficiently, apply relationship existence constraints, and retrieve counts of related records using Doppar Entity ORM.

## Relationship Return Types
Each relationship method returns its own class from the `Phaseolies\Database\Entity\Relations` namespace, so you can declare the return type of your relationship methods:

| Method | Returns |
|---|---|
| `linkOne()` | `LinkOne` |
| `linkMany()` | `LinkMany` |
| `bindTo()` | `BindTo` |
| `bindToMany()` | `BindToMany` |

All of them extend the Entity query builder, so everything you can do on a query builder, such as `where()`, `orderBy()` or `count()`, works on a relationship method. A type hint of `Phaseolies\Database\Entity\Builder` is also valid.

```php
$user->otp()->where('used', false)->first();
```

### Conditions Stay Inside the Parent
A relationship method is always limited to the records of its parent. Whatever you add to it, including `orWhere()`, a nested group or a `whereIn()`, can only narrow the parent's own records. It can never reach the records of another parent:

```php
$post = Post::find(1);

$post->comments()
    ->where('body', 'Nice post!')
    ->orWhere('body', 'First')
    ->get();
```

This holds for `get()`, `first()`, `count()` and `exists()`, and for writes through the builder such as `update()` and `delete()`. It applies to `linkOne`, `linkMany`, `bindTo` and `bindToMany` relationships alike, and soft deleted records are still left out unless you ask for them with `withTrashed()` or `onlyTrashed()`.

If the model has no key yet, because it has not been saved, its relationships match nothing.

### Conditions Inside a Relationship Method
You can add conditions, an order or a limit to the relationship itself. They apply however you use the relationship: when you read it, embed it, count it, or check it with `present()` and `absent()`.

```php
public function approvedComments()
{
    return $this->linkMany(Comment::class, 'post_id', 'id')
        ->where('approved', true);
}
```

### Relationships and Connections
A related model declared on the same connection as its parent is read from the connection the parent came from. So `User::query('tenant')->embed('posts')` reads both tables from `tenant`. A related model declared on another connection keeps its own.

## One to One / Link One
A one-to-one relationship is one of the simplest types of database associations. For instance, a `User` model may be linked to a single `Otp` model. To define this relationship, you can add an otp method to the User model. This method should invoke the `linkOne` method and return its result. The `linkOne` method is provided by the `Phaseolies\Database\Entity\Model` base class, making it easily accessible within your model.
```php
<?php

namespace App\Models;

use Phaseolies\Database\Entity\Model;
use Phaseolies\Database\Entity\Relations\LinkOne;

class User extends Model
{
    /**
     * Get the otp associated with the user.
     */
    public function otp(): LinkOne
    {
        return $this->linkOne(Otp::class);
    }
}
```

The first argument passed to the linkOne method is the name of the related model class. Doppar works out the keys from the model names: the foreign key on the related table is `user_id` (otps.user_id) and the local key on this table is the primary key (users.id). If your columns are named differently, pass them as the second and third arguments:
```php
return $this->linkOne(Otp::class, 'owner_id', 'id');
```

| Argument | Meaning | Default |
|---|---|---|
| `$related` | The related model class | Required |
| `$foreignKey` | Foreign key on the related table | `{this_model}_{primary_key}`, for example `user_id` |
| `$localKey` | Local key on this table | This model's primary key, for example `id` |

You can pass only the foreign key and keep the default local key: `$this->linkOne(Otp::class, 'owner_id')`.

```php
$otp = User::find(1)->otp;
```

### Fetch Users with Associated OTP
In Doppar managing relationships between models is made seamless through expressive query methods. One powerful feature offered by Doppar is the `embed` method, which allows you to eager-load related models directly within your queries.

This is especially useful when you want to retrieve a primary model (like User) along with associated models (like Otp) in a single, optimized query.

To fetch all users along with their associated OTP data, you can use the embed method without any constraints:
```php
User::embed('otp')->get()
```
This is simple and useful when you need all fields from the otp table.

For better performance and cleaner results, especially in APIs, you can limit the fields returned from the related otp model. Doppar’s embed method accepts a closure to customize the subquery:

To retrieve all users along with their associated OTPs, including only specific fields from the OTP model (id, otp, and user_id), use the following query:
```php
User::query()
    ->embed('otp', function ($query) {
        $query->select('id', 'otp', 'user_id');
    })
    ->get();
```

This approach works great when you’re building APIs that require user data along with their verification details, such as OTPs, but without unnecessary fields like timestamps or status flags.

> You must always include the relational key, such as `user_id`, when selecting specific fields by passing callback. Otherwise, the relation will not work properly.

## One To One Inverse / Bind To
So, we can access the Otp model from our User model. Next, let's define a relationship on the Otp model that will let us access the user that owns the otp. We can define the inverse of a `linkOne` relationship using the `bindTo` method:
```php
<?php

namespace App\Models;

use Phaseolies\Database\Entity\Model;
use Phaseolies\Database\Entity\Relations\BindTo;

class Otp extends Model
{
    /**
     * Get the user that owns the otp.
     */
    public function user(): BindTo
    {
        return $this->bindTo(User::class);
    }
}
```

The first argument passed to the bindTo method is the name of the related model class. Doppar works out the keys: the key on the related table is its primary key (users.id) and the key on this table is `{related_model}_{primary_key}`, which is `user_id` (otps.user_id). To use other columns, pass them as the second and third arguments:
```php
return $this->bindTo(User::class, 'id', 'owner_id');
```

| Argument | Meaning | Default |
|---|---|---|
| `$related` | The related model class | Required |
| `$foreignKey` | Key on the related table | The related model's primary key, for example `id` |
| `$localKey` | Key on this table | `{related_model}_{primary_key}`, for example `user_id` |

Now you can get the user that owns the otp
```php
$otp = Otp::find(1);

$otp->user;
```

You can add extra condition like this as a method query builder.
```php
$otp = Otp::find(1);

$activeUser = $otp->user()
    ->where('status', true)
    ->first();
```

## One to Many / Link Many
A one-to-many relationship is ideal for scenarios where a single model serves as the parent to multiple related models. For example, a single blog post might have countless comments attached to it. To define this type of relationship in your model, simply create a method that represents the connection. As with all relationships in Entity, this method encapsulates the logic and structure of the association, making your code expressive and intuitive.

```php
<?php

namespace App\Models;

use Phaseolies\Database\Entity\Model;
use Phaseolies\Database\Entity\Relations\LinkMany;

class Post extends Model
{
    /**
     * Get the comments for the blog post.
     */
    public function comments(): LinkMany
    {
        return $this->linkMany(Comment::class);
    }
}
```
The first argument passed to the linkMany method is the name of the related model class. The keys default the same way as `linkOne`: the foreign key on the related table is `post_id` (comments.post_id) and the local key is this model's primary key (posts.id). Pass the second and third arguments to use different columns: `$this->linkMany(Comment::class, 'article_id', 'id')`.

Once the relationship method has been defined, we can access the collection of related comments by accessing the comments property. Remember, since Entity provides "dynamic relationship properties", we can access relationship methods as if they were defined as properties on the model:

```php
use App\Models\Post;

$comments = Post::find(1)->comments;

foreach ($comments as $comment) {
    // ...
}
```

Since all relationships also serve as query builders, you may add further constraints to the relationship query by calling the comments method and continuing to chain conditions onto the query like this:
```php
$comment = Post::find(1)
    ->comments()
    ->where('title', 'bar')
    ->first();
```
If you want to load all the posts with their associated comments, you can use `embed()` method like this. The following line demonstrates how to perform eager loading using the embed method to load related models efficiently:
```php
Post::embed('comments')->get();
```
This approach ensures that all related articles for each User are loaded in a single query, By retrieving the posts and their associated comments in one go, you significantly improve performance, especially when dealing with large datasets or nested relationships.

## One to Many Inverse / Bind To
Now that we can access all of a post's comments, let's define a relationship to allow a comment to access its parent post. To define the inverse of a `LinkMany` relationship, define a relationship method on the child model which calls the `bindTo` method:
```php
<?php

namespace App\Models;

use Phaseolies\Database\Entity\Model;
use Phaseolies\Database\Entity\Relations\BindTo;

class Comment extends Model
{
    /**
     * Get the post that owns the comment.
     */
    public function post(): BindTo
    {
        return $this->bindTo(Post::class);
    }
}
```

Once the relationship has been defined, we can retrieve a comment's parent post by accessing the post "dynamic relationship property":
```php
use App\Models\Comment;

$comment = Comment::find(1);

$comment->post?->title ?? 'default';
```
In the example above, Entity will attempt to find a Post model that has an id which matches the post_id column on the Comment model.

## Creating Related Records
Once a relationship is defined, you can create and save related records through it. Doppar sets the foreign key from the parent for you, so you never copy ids around by hand. This works on `linkOne` and `linkMany` relationships. For many-to-many relationships, see [`Creating Related Records in a Many to Many Relationship`](#creating-related-records-in-a-many-to-many-relationship).

### create()
```php
$post = Post::find(1);

$comment = $post->comments()->create([
    'body' => 'Nice post!',
]);

$comment->post_id; // 1
```

The comment is saved with `post_id` set to the post's id. If you pass a `post_id` in the attributes, it is ignored: the parent's key always wins. Hooks, watches and temporal snapshots run as they do for any model save.

### createMany()
```php
$comments = $post->comments()->createMany([
    ['body' => 'First'],
    ['body' => 'Second'],
]);
```

It returns a collection of the saved models. Each record is its own insert, so wrap the call in `DB::transaction()` when they must all succeed or none.

### store() and storeMany()
Use `store()` when you already have a model instance. It sets the foreign key and saves the model. If the model already belongs to another parent, it is moved to this one.

```php
$comment = new Comment();
$comment->body = 'Hello';

$post->comments()->store($comment);

$post->comments()->storeMany([$first, $second]);
```

A model of the wrong class throws an `InvalidArgumentException`.

### firstOrCreate() and updateOrCreate()
On a relationship these only look at the parent's own records, and create the missing one with the foreign key set:

```php
$post->comments()->firstOrCreate(['body' => 'Hello']);

$post->comments()->updateOrCreate(
    ['body' => 'Hello'],
    ['body' => 'Hello again']
);
```

### Skipping hooks
Add `withoutHook()` to skip the model hooks for the write:

```php
$post->comments()->withoutHook()->create(['body' => 'Imported']);
```

### Rules
- **The parent must be saved.** Writing through the relationship of a model that has no key yet throws a `LogicException`. Reading the relationship of a model that has no key yet returns nothing: an empty collection, or `null` for a one-to-one.
- **The foreign key must be in `$creatable`.** Doppar never writes a column the model has not listed. If `post_id` is not in `Comment::$creatable`, the call throws a `LogicException` that names the column, and nothing is inserted.

### Creating Related Records in a Many to Many Relationship
On a `bindToMany` relationship there is no foreign key on the related record. The link is a row in the pivot table. `create()`, `createMany()`, `store()` and `storeMany()` create or save the record **and** add that pivot row, so the new record is attached to the parent:

```php
$post = Post::find(1);

$tag = $post->tags()->create(['name' => 'doppar']);

$post->tags()->createMany([
    ['name' => 'php'],
    ['name' => 'orm'],
]);
```

Pass the extra pivot columns as the last argument:

```php
$post->tags()->create(['name' => 'featured'], ['created_at' => now()]);
```

To attach a model you already have, use `store()` and `storeMany()`. A model that is already linked to the post is not linked twice:

```php
$tag = new Tag();
$tag->name = 'new';

$post->tags()->store($tag);                  // saved and linked
$post->tags()->store(Tag::find(5));          // linked
$post->tags()->store(Tag::find(5));          // already linked: nothing is added
$post->tags()->storeMany([$tagA, $tagB]);
```

If you give pivot data for a model that is already linked, the stored pivot values are updated.

These rules apply:

- **One transaction.** The record and its pivot row are written together. If the pivot row cannot be written, the record is not kept. `createMany()` and `storeMany()` are all or nothing: if one record fails, none of them are kept. Inside your own `DB::transaction()`, they join it, so a rollback of your transaction removes them too.
- **The post must be saved.** Writing through the relationship of a model with no key yet throws a `LogicException`.
- **A model of the wrong class throws.** `store()` throws an `InvalidArgumentException`, and nothing is changed.
- **`firstOrCreate()` and `updateOrCreate()`** only look at the records already linked to the post. If the record is not found, it is created and linked. A tag with the same name that is linked to another post does not count.
- `withoutHook()` skips the model hooks, as it does for the other relationships.
- **Hooks run before the link exists.** The record has to be saved before it can be linked, so `after_created` and the other model hooks run first. Inside a hook the new record and its id are available, but its link to the post is not. Do work that needs the link in the code that calls `create()`, after it returns.

## Associate and Dissociate
On the inverse side (`bindTo`), `associate()` points the model at a parent, and `dissociate()` removes the link. Both only change the model. Call `save()` to store the change.

```php
$comment = Comment::find(1);

$comment->post()->associate($post);   // or associate(5), a plain id
$comment->save();

$comment->post()->dissociate();       // sets post_id to null
$comment->save();
```

Like `create()`, the foreign key (`post_id`) must be in the model's `$creatable`, and the parent passed to `associate()` must be saved.

## Default Conditions on Related Models
If a model overrides `query()` to add a condition to every query, the same condition applies when that model is reached through a relationship. A common use is hiding rows, for example records of another tenant or records that are not published.

```php
<?php

namespace App\Models;

use Phaseolies\Database\Entity\Builder;
use Phaseolies\Database\Entity\Model;

class Article extends Model
{
    public static function query(?string $connection = null): Builder
    {
        return parent::query($connection)->where('status', '!=', 'hidden');
    }
}
```

With that in place, `Article::all()`, the `articles` relationship property, the relationship method and eager loading all leave out hidden articles:

```php
$author = Author::find(1);

$author->articles;                 // hidden articles are left out
$author->articles()->count();      // counts the visible ones only
Author::embed('articles')->get();  // eager loading leaves them out too
Author::embedCount('articles')->get();
```

You can still add your own conditions on top of the relationship method, for example `$author->articles()->where('title', 'Alpha')->get()`.

> The condition filters what is read. Creating a record through a relationship, such as `$author->articles()->create(['status' => 'hidden'])`, still works.

> If your `query()` returns a custom `Builder` subclass, the relationship copies the query state (conditions, scopes and connection) into the relationship class, but methods that exist only on your subclass are not available on the relationship.

## Eager Loading, Lazy Loading
Efficiently managing related data is crucial in applications that rely on relational databases. Doppar Entity ORM provides mechanisms to control when and how related models are fetched, helping you optimize performance and avoid common pitfalls such as the `N+1` query problem.

### Lazy Loading
By default, Doppar uses lazy loading. This means that related models are only fetched when you access the relationship property. While convenient, lazy loading can lead to multiple queries when iterating over collections of parent models.

Example:
```php
$users = User::all(); // 1 query

foreach ($users as $user) {
    echo $user->posts->count(); // 1 query per user
}
```
If there are `100` users, lazy loading will execute `101` queries in total:

| Operation                 | Queries |
| ------------------------- | ------- |
| Fetch all users           | 1       |
| Fetch posts for each user | 100     |
| **Total**                 | 101     |

This is the classic `N+1` query problem, where `N` is the number of parent records.

### Eager Loading
Doppar solves this problem with eager loading using the `embed()` method. Eager loading retrieves the parent models and their related models in a single optimized query.

Example:
```php
$users = User::embed('posts')->get();

foreach ($users as $user) {
    echo $user->posts->count(); // No additional queries
}
```

With eager loading, only 2 queries are executed:

| Operation                         | Queries |
| --------------------------------- | ------- |
| Fetch all users                   | 1       |
| Fetch posts for all users (embed) | 1       |
| **Total**                         | 2       |

This approach dramatically reduces database load and improves performance, especially for large datasets.

### Loading Relationships Later
When you already have a model, `load()` embeds relationships into it and returns the same model. It accepts everything `embed()` accepts:

```php
$post->load(['comments', 'user:id,name']);
```

### Nested Eager Loading
Doppar also supports nested eager loading, allowing you to preload relationships multiple levels deep in a single, efficient workflow.

Example:
```php
$posts = Post::query()->embed('comments.user')->get();
```
This query:
- Fetches all posts (1 query)
- Fetches all related comments (1 query)
- Fetches all users associated with the comments (1 query)

Total queries: 3

Without eager loading, lazy loading would trigger 1 query for posts + N queries for comments + M queries for users, which could easily run into hundreds or thousands of queries. You can debug this situation using [doppar insight](doppar-insight) package.

By strategically using `embed()` for eager loading and nesting related relationships, Doppar Entity ORM ensures your applications remain performant while maintaining clean, readable code.

## Many to Many / Bind To Many
Many-to-many relationships are a bit more involved than linkOne or linkMany relationships. A common example is the relationship between posts and tags. A single post can have multiple tags, and each tag can be associated with multiple posts. For instance, a blog post might be tagged with "Doppar" and "PHP", and those same tags might be used on other posts as well. So, a post has many tags, and a tag belongs to many posts.

### Table Structure
To define this relationship, you'll need three database tables: posts, tags, and post_tag. The post_tag table acts as a pivot or intermediate table that links posts and tags together. It is typically named by combining the singular form of both related models in alphabetical order—hence post_tag.

This pivot table contains two foreign keys: post_id and tag_id. These columns connect the posts and tags tables.

It’s important to note that because a tag can belong to many posts (and vice versa), you cannot simply add a post_id column to the tags table. Doing so would limit each tag to a single post, defeating the purpose of a many-to-many relationship. Instead, the post_tag table provides the flexibility needed for this shared association.

Here’s a quick summary of the table structure:
```markdown
posts
    id - integer
    title - string

tags
    id - integer
    name - string

post_tag
    post_id - integer
    tag_id - integer
```

## Define Many to Many Relationships
Doppar ORM supports many-to-many relationships through an intermediate pivot table. Here's how to implement and work with them. Assume we have a Post model and a Tag model, where a many-to-many relationship exists between them. This means one post can have multiple tags, and one tag can be associated with multiple posts.
```php
<?php

namespace App\Models;

use Phaseolies\Database\Entity\Model;
use Phaseolies\Database\Entity\Relations\BindToMany;

class Post extends Model
{
    public function tags(): BindToMany
    {
        return $this->bindToMany(Tag::class);
    }
}
```

With only the related model, Doppar uses these defaults:

| Argument | Meaning | Default |
|---|---|---|
| `$related` | The related model class | Required |
| `$foreignKey` | This model's key in the pivot table | `{this_model}_{primary_key}`, for example `post_id` |
| `$relatedKey` | The related model's key in the pivot table | `{related_model}_{primary_key}`, for example `tag_id` |
| `$pivotTable` | The pivot table | Both model names, singular and in alphabetical order, for example `post_tag` |

If your pivot table or columns are named differently, pass them explicitly:
```php
return $this->bindToMany(
    Tag::class,    // Related model
    'post_id',     // This model's key in the pivot table (post_tag.post_id)
    'tag_id',      // The related model's key in the pivot table (post_tag.tag_id)
    'post_tag'     // Pivot table name
);
```

Once the relationship is defined, you may access the post's tags using the tags dynamic relationship property:

```php
use App\Models\Post;

$post = Post::find(1);

foreach ($post->tags as $tag) {
    // ...
}
```
You can also query the relationship method like a query builder. It only ever returns the tags of that post:

```php
$post->tags()->where('name', 'php')->first();

$post->tags()->orderBy('name')->get();

$post->tags()->count();
```

> Pivot table columns are available through the dynamic property (`$post->tags`) and through `embed()`. Models returned by `$post->tags()->get()` do not carry the `pivot` object.

You can easily retrieve all the related tag names of a post as a plain array using Entity’s pluck method:
```php
$tagNames = $post->tags->pluck('name')->toArray();
```

Or, you can achieve the same result using the map property shortcut:
```php
$tagNames = $post->tags->map->name->toArray();
```

This is a concise way to get just the tag names without loading entire models. Perfect for transforming data or passing it to views or APIs.

## Retrieving Pivot Table Columns
As you have already learned, working with many-to-many relations requires the presence of an pivot table. After accessing this relationship, we may access the intermediate table using the pivot attribute on the models as follows
```php
use App\Models\Post;

$post = Post::find(1);

foreach ($post->tags as $tag) {
    echo $tag->name;
    echo $tag->pivot->post_id;
}
```

## Defining the Inverse of the Relationship
To define the "inverse" of a many-to-many relationship, you should define a method on the related model which also returns the result of the `bindToMany` method. To complete our post / tag example, let's define the posts method on the Tag model:
```php
<?php

namespace App\Models;

use Phaseolies\Database\Entity\Model;
use Phaseolies\Database\Entity\Relations\BindToMany;

class Tag extends Model
{
    /**
     * The posts that belong to the tag.
     */
    public function posts(): BindToMany
    {
        return $this->bindToMany(Post::class);
    }
}
```

Now you can get the posts that belong to the tag like this way

```php
use App\Models\Tag;

$tag = Tag::find(1);

foreach ($tag->posts as $post) {
  //
}
```

Or you can load all the tags with their associated posts
```php
Tag::query()->embed('posts')->get();
```

## Many to Many Relationships
### link()
In Doppar, the `link()` method is used to associate records in a many-to-many relationship. This method adds entries to the pivot table, establishing a connection between related models
```php
$post = Post::find(1);

// Link tags with IDs 1, 2, and 3
$post->tags()->link([1, 2, 3]);
```

### unlink()
In Doppar, the `unlink()` method is used to unlink specific records from a many-to-many relationship. It removes the association between the current model (e.g., Post) and the related model (e.g., Tag) by removing the corresponding entries from the pivot table.
```php
$post = Post::find(1);

// Unlink tags with IDs 1, 2, and 3
$post->tags()->unlink([1, 2, 3]);
```

If you simply call unlink(), it will delete all the tags
```php
$post = Post::find(1);

// unlink all tags
$post->tags()->unlink();
```

### relate()
In Doppar, the `relate()` method is used to sync the relationships between models in a many-to-many relationship. The relate() method will attach the provided IDs and can optionally detach existing relationships, depending on the second argument passed.
```php
$post = Post::find(1);

$post->tags()->relate([1, 2, 3]);

$changes = $post->tags()->relate([1, 2, 4]); // 3 will be removed
```

#### link without unlinking
You can also use the `relate()` method without unlinking existing relationships by passing `false` as the second argument.
```php
$post->tags()->relate([1, 2, 3], false);
```

### Syncing with Pivot Data Using
In Doppar, the `relate()` method not only allows you to sync records in a many-to-many relationship, but also provides the ability to attach additional data to the pivot table. This is useful when you need to store extra attributes (such as timestamps or other metadata) along with the relationship between two models.
```php
$post = Post::find(1);

$post->tags()->relate([
    1 => ['created_at' => now()],
    2 => ['featured' => true],
    3 => ['meta' => ['color' => 'blue']]
]);
```

`link()` takes pivot data as its second argument: `$post->tags()->link([3], ['featured' => true])`.

Pivot column names must be plain identifiers, and pivot data cannot include the relationship's own keys (here `post_id` and `tag_id`). Either mistake throws an `InvalidArgumentException`. `relate()` checks all pivot data before it unlinks anything, so a rejected call leaves the existing links unchanged.

## Nested Relationship
In the Doppar framework, you can effortlessly retrieve deeply nested relationships using the powerful embed method. This allows you to preload related models at multiple levels, preventing the "N + 1" query issue and ensuring optimized performance across complex data structures.

For example, if you want to fetch all posts along with their comments, the replies to those comments, and the users who wrote the replies, you can use the following nested eager loading query:
```php
Post::query()->embed('comments.reply.user')->get();
```

Explanation:
- **comments:** Loads all comments related to each post.
- **reply:** Loads replies for each comment (assuming a reply is a nested relationship under a comment).
- **user:** Loads the user who authored each reply.

## Specific Column Selection
The `embed()` method in Doppar ORM allows you to eager load related models and even specify which columns to load for each relationship. This helps optimize queries by only selecting the necessary data.
```php
User::query()
    ->embed([
        'comments.reply',
        'posts' => function ($query) {
            $query->select('id', 'title', 'user_id');
        }
    ])
    ->get();
```

You can optimize your queries by fetching only the columns you need from related models. To do this, simply specify the desired columns after the relation name using the `relation:columns` syntax.

For example:
```php
User::query()
    ->embed([
        'comments.reply',
        'posts:id,title,status'
    ])
    ->get();
```
In this example:
- The `comments.reply` relationship will be fully loaded.
- The posts relationship will only retrieve the `id`, `title`, and `status` columns — reducing unnecessary data and improving query performance.

You can also select specific columns from `nested (deep) relationships` using the same syntax.
Simply include the column list after the full relation path.
```php
User::query()
    ->embed([
        'comments.reply:id,body',
        'posts:id,title,status',
    ])
    ->get();
```
In this example:
- `comments.reply:id,body`
  - Loads the reply relation of each comment, but only includes the `id` and `body` columns.
- `posts:id,title,status`
  - Loads each user's posts, selecting only the `id`, `title`, and `status` fields.

### Applying Conditions
You can also apply query constraints to your embedded relationships by passing a closure. This allows you to filter, sort, or otherwise modify the relationship query before it is executed.
```php
Post::query()
    ->embed([
        'comments:id,body' => function ($query) {
            $query->where('approved', true)
                  ->orderBy('created_at', 'DESC');
        },
    ])
    ->get();
```

In this example:
- The comments relation is embedded, but only the `id` and `body` columns are selected.
- The closure applies additional conditions:
  - Only `approved` comments are retrieved.
  - Comments are ordered by `created_at` in descending order (newest first).

### Embedding Relationships with Conditions, Limits, and Counts
You can combine multiple features — such as selecting specific columns, applying conditions, limiting results, and counting related records — all within the `embed()` and `embedCount()` methods.

For example:
```php
Post::query()
    ->where('id', 1)
    ->select('id', 'title', 'user_id', 'category_id')
    ->embed([
        'comments:id,body,created_at' => function ($query) {
            $query->where('status', true)
                  ->limit(2)
                  ->oldest('created_at');
        },
        'tags',
        'user:id,name',
        'category:id,name',
    ])
    ->embedCount('comments')
    ->where('status', true)
    ->first();
```
Explanation
 - `comments:id,body,created_at`
   - Loads only the `id`, `body`, and `created_at` columns from the comments relation.
   - The embedded query:
     - Filters comments where `status = true`
     - Limits the result to `2` comments for each post
     - Orders them by `created_at` (oldest first)

- `tags` Loads all related tags without additional constraints.
- `user:id,name` Loads the `post’s author`, selecting only the `id` and `name` columns.
- `category:id,name` Loads the category relation, selecting only the `id` and `name`.
- `embedCount('comments')`
Adds a `comments_count` attribute with the total number of related comments.
- `Final filters:`
  - The main query filters `posts where id = 1 and status = true`, then retrieves the first matching record.

This approach offers precise control over both the parent and related models — letting you build rich, optimized data responses in a single query.

### Fetching Multiple Relationships
This query retrieves users along with their related articles and address using the embed method. By embedding multiple relationships, it ensures that all necessary data is fetched in a single query, improving efficiency and reducing additional database calls.
```php
User::query()
  ->embed(['posts','address'])
  ->get();
```

## Quering Relationship Existence
When fetching model records, there are times you might want to filter results based on whether a certain relationship exists. For example, suppose you need to retrieve only the blog posts that have at least one comment attached. In such cases, you can use the present method, passing in the name of the relationship to constrain the query to only those records that have related entries. This approach ensures your results are contextually relevant and tied to meaningful relationships.

In Doppar ORM, the present() method can be used to load relationships that are present (i.e., do not exist) in the model, or when you want to ensure related data is included, even if it is not empty.
```php
Post::query()->present('comments')->get();
```
This will retrieve all posts that have at least one comment.

The `present()` method can be used to load a relationship with custom query conditions. You can define specific conditions inside the closure passed to present() to filter the related data.
```php
Post::query()
    ->present('comments', function ($query) {
        $query->where('comment', 'doppar is awesome')
            ->where('created_at', NULL);
    })
    ->get();
```

You can also use `orPresent()` like this way
```php
User::query()
    ->whereYear('created_at', 2025)
    ->orPresent('posts', function ($query) {
        $query->where('status', true);
    })
    ->get();
```

You can use `orPresent()` to add an `OR EXISTS` condition to your query. This is helpful when combining relationship existence logic with other filters.

The `present()` methods let you filter parent records depending on whether a relationship (or chain of relationships) has related records matching specific conditions.

With nested relationship support, you can now query across multiple levels using dot notation (e.g. comments.reply.user).
```php
Post::query()
    ->present('comments.reply.user', function ($query) {
        $query->where('status', true);
    })
    ->get();
```

This returns all users that have at least one `post → comment → reply` where `status = true`.

You can do the same thing using `ifExists` method. Retrieve all posts that have at least one comment...
```php
Post::query()->ifExists('comments')->get();
```
The `ifExists()` method in Doppar is used as a conditional check to determine whether a related model (e.g., posts) exists in the database for a given parent model (e.g., users). This method is useful for filtering results based on the existence of related data without requiring explicit joins or additional queries

With conditions - find users who have at least one published post
```php
User::query()
    ->ifExists('posts', function ($query) {
        $query->where('status', '=', 'published');
    })
    ->get();
```

The `ifExists()` method works similarly, filtering results based on the existence of related nested records.
```php
User::query()
    ->ifExists('posts.comments.reply', function ($query) {
        $query->where('approved', true);
    })
    ->get();
```

This returns all users that have at least one `post → comment → reply` where `approved = true`.

### Filtering by the Number of Related Records
Call `havingRaw()` inside the closure to compare a total of the related records. The records are grouped by their parent, so you do not need `groupBy()`.

This example gets the posts that have more than ten comments:
```php
Post::query()
    ->present('comments', function ($query) {
        $query->havingRaw('COUNT(*) > ?', [10]);
    })
    ->get();
```

`absent()` takes the same closure and returns the other posts, including those without comments. `embedCount()` counts records and not groups, so it throws a `LogicException` when its closure uses `having()` or `havingRaw()`.

## Quering Relationship Missing
The `absent()` method is used to fetch records where a particular relationship does not exist. This is useful when you want to retrieve records that are missing related data.

Retrieve all posts that has no comments:
```php
Post::query()->absent('comments')->get();
```

Pass a callback to look only for related records that match its conditions. Retrieve all users that have no published posts, including users with no posts at all:
```php
User::query()
    ->absent('posts', function ($query) {
        $query->where('published', true);
    })
    ->get();
```

The callback works the same way on nested relationships such as `absent('posts.comments', ...)`, and on `orAbsent()` and `ifNotExists()`.

You can also use orAbsent() like this way.
```php
User::query()
    ->whereYear('created_at', 2025)
    ->orAbsent('posts')
    ->get();
```

In the Doppar framework, the `ifNotExists()` method works similarly to the `ifExists()` method but with the inverse logic. Instead of filtering posts who that has at least one comment, it retrieves posts that don't have any related comments. This can be useful when you want to find records without any associated data.

Find posts that don't have any comments:
```php
Post::query()->ifNotExists('comments')->get();
```
`ifNotExists('comments')` Filters the Post models to only those where the comments relationship is empty or doesn't exist.

## whereLinked()
Filters models based on the existence of related records that match a given condition. This method allows you to query models that are linked (via relationships) to other models with specific field values.

Find users who have at least one published post
```php
User::query()
    ->whereLinked('posts', 'status', true)
    ->orderBy('id', 'asc')
    ->get();
```

In the example above, only users who have at least one related Post with `status = true` will be returned.

You can also use nested relationships in your `whereLinked()` method to apply conditions on deeper relationship chains.

Find posts that have at least one comment with an approved reply:
```php
Post::query()
    ->whereLinked('comments.reply', 'status', true)
    ->pluck('id');
```

his will return all `Post` records that have at least one `Comment` whose related `Reply` has `status = true`.

## Relationship Count
The `embedCount()` method is used to count related records without loading all the details. This is useful when you only need to know how many related items exist, for example, how many posts a user has, without fetching all posts from the database. Using `embedCount()` can make your queries faster and more efficient.

For example count posts for each user:
```php
User::query()->embedCount('posts')->get();
```
Or count multiple relations at once:
```php
User::query()
    ->embedCount(['posts', 'comments', 'followers'])
    ->get();
```
The count values are automatically appended to the model instance with the pattern `{relation}_count`. Access like this way
```php
$user->posts_count
$user->comments_count
$user->followers_count
```

### Conditional Counting
You can apply conditions to only count certain related records. This is useful if you want to count only “active” or “published” items.

Count only active posts for each user
```php
User::query()
    ->embedCount('posts', function ($query) {
        $query->where('status', true);
    })
    ->get();
```

Or count multiple relations with individual conditions. Count published posts and approved comments for each user
```php
User::query()->embedCount([
    'posts' => fn($q) => $q->where('published', true),
    'comments' => fn($q) => $q->where('approved', true),
])->get();
```

### Combining `embed()` and `embedCount()`
Sometimes you need to load full relations for some fields but just count others.

Load full posts and OTPs, but only count posts
```php
User::query()
    ->embed(['posts', 'otp'])
    ->embedCount(['posts'])
    ->paginate(15);
```

### Using Counts in a Foreach Loop
After counting relations, you can access the counts in your loop. This is helpful when showing counts in a UI or report.
```php
$users = User::query()->embedCount(['posts', 'comments'])->get();

foreach ($users as $user) {
    echo "User: {$user->name}\n";
    echo "Posts count: {$user->posts_count}\n";
    echo "Comments count: {$user->comments_count}\n";
}
```
`posts_count` and `comments_count` are automatically added by embedCount() and represent the number of related records.

### Nested Relationship Count
The `embedCount()` method also allows you to include the nested related models count when retrieving records. You can optionally apply conditions to filter which related records are counted.
```php
Post::embedCount('comments.reply')->get();
```
Each Post record will include a field comments data including `reply_count` representing the total number of reply records across all each comments.

Apply a condition to count only related records matching specific criteria.
```php
Post::embedCount('comments.reply', function ($query) {
    $query->where('status', false);
})->get();
```
Each Post record will include a count of only those reply records where `status = false`, under each related comments

## Relationship Sum, Average, Min and Max
Besides counting related records, you can load the sum, average, lowest or highest value of one of their columns. The related records themselves are not loaded, and each method runs one extra query for the whole result instead of one per record.

This example loads the total views of each user's posts:
```php
$users = User::embedSum('posts', 'views')->get();
```

The value is added to each model as `{relation}_{function}_{column}`:
```php
$user->posts_sum_views;
```

The four methods take the same arguments:

| Method | Attribute | Without related records |
| --- | --- | --- |
| `embedSum('posts', 'views')` | `posts_sum_views` | `0.0` |
| `embedAvg('posts', 'views')` | `posts_avg_views` | `null` |
| `embedMin('posts', 'views')` | `posts_min_views` | `null` |
| `embedMax('posts', 'views')` | `posts_max_views` | `null` |

Numbers are returned as floats. `embedMin()` and `embedMax()` also work on text and date columns, and return those values as they are.

### Conditional Aggregates
Pass a closure as the last argument to include only certain related records. This example adds up the views of published posts:
```php
User::query()
    ->embedSum('posts', 'views', function ($query) {
        $query->where('published', true);
    })
    ->get();
```

To give each relation its own condition, pass an array with the relation as the key and the closure as the value, as with `embedCount()`.

### Aggregates of Several Relations
Pass an array of relations when they share the column. This example loads the last update of both the posts and the comments of each user:
```php
User::query()
    ->embedMax(['posts', 'comments'], 'updated_at')
    ->get();
```

For another column, call the method again. The methods can also be combined with each other, and with `embed()` and `embedCount()`.

### Nested Aggregates
Use dot notation to aggregate a relation of a related model. The value is added to the models of the relation before the last one:
```php
Post::embedSum('comments.reply', 'votes')->get();
```

Each comment of a post now has a `reply_sum_votes` attribute.
