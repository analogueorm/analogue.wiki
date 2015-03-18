#Basics

## Entities

Entity is an object that contains the the column values of a database record. It's also where you place the code corresponding to your business logic.

Analogue ships with a base Entity class you can extend and which provides a little sugar, as the magical setters and getters or handling the Array/Json conversions. Or you can use your own Class, as long as it implements the Mappable contract which analogue relies to hydrate and retrieve the entity's attribute (you can use the MappableTrait for convenience). Choice is yours.

Analogue will use the plural of the class name to select the proper database table (Product Entity => 'products' table).

```php

// Using the base Entity class.

use Analogue\ORM\Entity;

class Product extends Entity 
{
    public function __construct($name, $price)
    {
        $this->attributes['name'] = $name; 
        $this->attributes['price'] = $price;  
    }
}


// Using the Mappable trait

use Analogue\ORM\Mappable;
use Analogue\ORM\MappableTrait;

class Product implements Mappable {
    use MappableTrait;

   ...
}

```

## Entity Maps

Entity Maps are configuration classes that sit next to the Entity, in the same namespace. They're used to define relationships, set a custom table name, and many other behaviours.

App\Product
App\ProductMap

```php

use Analogue\ORM\EntityMap;

class ProductMap extends EntityMap {
    
    protected $table = 'my_products';

}
```


## Commands & Queries

Interaction with the database are handled by a Mapper object.

To request a Mapper instance just call the mapper method on Analogue with the name of the class or an instance of the Entity. 

```php
    $productMapper = $analogue->mapper(Product::class); 
```

If you want, you can also call it statically for the same result:

```php
   $productMapper =  Analogue::mapper(Product::class); 
```

One Mapper instance is created per used Entity during the request lifecycle. Calling the mapper() method a second time will return the existing instance, so you can safely invoke it in several places without fearing for your application performance.

The Mapper class has 3 main methods, **store**, **delete** and **query**. 

### store()

Let's take our previously crafted Product Entity and create one in the database.

```php

$mapper = Analogue::mapper(Product::class);

$product = new Product('Interstellar Blue-Ray', 15);

$mapper->store($product);

echo var_dump($product->id); // '1'

```

### delete()

Simply pass the object to the mapper to delete it :

```php

$mapper->delete($product);

```

### query()

Calling the query method on the builder will return a Query Builder instance, allowing you to run complex query against the DB. 

```php

// Retrieve a specific Entity by its primary key :
$product = $mapper->query()->find(1);

// Return all the products in a Collection object
$products = $mapper->query()->get();

// Return a Collection containing all the products with a price < 10$
$products = $mapper->query()->where('price', '<', 10)->get();

```

#### Query Shortcut : 

You can bypass the mapper and directly run a query against the Analogue object :

```
$products = $analogue->query(Product::class)->get();
```

Important notice : Analogue's QueryBuilder is **Read Only** , you cannot perform INSERT, UPDATE or DELETE statements with it. 

For more information on how to build advanced queries, you can consult the [Laravel Documentation](http://laravel.com/docs/5.0/queries).

