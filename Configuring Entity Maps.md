#Configuring Entity Maps

When you need to define relationships between Entities, along with other custom behaviors, you have to create an EntityMap class.

```php
use Analogue\ORM\EntityMap;

class ProductMap extends EntityMap {
    
}

```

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

##Options :

###Database Table

Use the $table property to setup a custom table name :

```php
use Analogue\ORM\EntityMap;

class ProductMap extends EntityMap {
    
    protected $table='product';

}

```

###Primary Key

Use the $table property to setup a custom table name :

```php
    
    protected $primaryKey='product_id';

```

###Entity Class

Use the $class property to indicate the class name of the Entity the Map is attached to.

```php
    
    protected $class='App\Products\Product';

```

##Timestamps and SoftDeletes

Timestamps and SoftDeletes are supported via plugins. If you use Analogue with the included service provider, these plugins are automatically loaded for you.

Otherwise, you need to register them at boot time :

```php
use Analogue\ORM\Plugins\Timestamps\TimestampsPlugin;
use Analogue\ORM\Plugins\SoftDeletes\SoftDeletesPlugin;

$analogue->registerPlugin(new TimestampsPlugin);
$analogue->registerPlugin(new SoftDeletesPlugin);
```

###Timestamps 

Timestamps are two columns, *created_at* and *updated_at*, that will automatically update upon creation or update of your entity. They are *disabled* by default. To enable timestamps support :

```php
    
    public $timestamps = true;

```

Overriding timestamps column names

```php
    
    protected $createdAtColumn = 'creation_date';

    protected $updatedAtColumn = 'update_date';

```

###Soft Deletes

When soft deleting an entity, it is not actually removed from your database. Instead, a deleted_at timestamp is set on the record.

To enable soft delete support :

```php
    
    public $softDeletes = true;

```

Overriding Soft Delete column name

```php
    
    protected $deletedAtColumn = 'delete_date';

```

####Querying deleted entities 

Softdeletes uses Scopes on the query object meaning that every call to *$mapper->query()* will only apply on the non-deleted entities.

To retrieve deleted entities :

```php

$trashed = $mapper->globalQuery()->whereNotNull('deleted_at')->get();

```

####Restoring entities

The Soft Deletes plugin adds a *restore()* method to the mapper, simply pass the Entity or a Collection of entities to restore them :

```php

$mapper->restore($entity);

```

#### Emptying Trash

To definitely erase a soft deleted Entity from the database, simply pass it to the delete method :

```php

$trashed = $mapper->globalQuery()->whereNotNull('deleted_at')->get();
$mapper->delete($trashed);

```

##Relationships 

Relationships are defined as methods on the EntityMap class. These methods are used internaly by the mapper to assign related entities & collection to your entity object. To learn how to work with related enties, check this [section](link needed) 

Here are the available relationships types : 

- [One To One](#one-to-one)
- [One To Many](#one-to-many)
- [Many To Many](#many-to-many)
- [Has Many Through](#has-many-through)
- [Polymorphic One To Many](#polymorphic-one-to-many)
- [Polymorphic Many To Many](#polymorphic-many-to-many)

###One To One





##Using a custom activator() method.

