By default polymorphic relations will store the `Entity` class as the `type`:

| id | imageable_id | imageable_type |
|----|--------------|----------------|
| 1  | 10           | App\Post
| 2  | 14           | App\Avatar

However, you might not want the DB data tied to your application structure. You can use the `$manager->morphMap()` method to use custom names in these columns:

```php
$manager->morphMap([
    "post" => App\Post::class,
    "avatar" => App\Avatar::class,
]);
```

| id | imageable_id | imageable_type |
|----|--------------|----------------|
| 1  | 10           | post
| 2  | 14           | avatar