#Entity Maps

When you need to define relationships between Entities, along with other custom behaviors, you have to create an EntityMap class.

The EntityMap typically resides in the same namespace, alongside with the entity, where it's autodetected by Analogue :

Category
CategoryMap
Product
ProductMap
...

If the EntityMap is in another namespace, you'll have to register it in order for Analogue to make the link between the Entity and its Map.

```php

$analogue->register(Category::class, CategoryMap::class);

```


