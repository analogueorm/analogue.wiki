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


##Getting the Mapper for an Entity class

Interaction with the database are handled by a Mapper object.

To request a Mapper instance just call the mapper method on Analogue with the name of the class or an instance of the Entity. 

```php
    $productMapper = $analogue->mapper(Product::class); 
```

If you want, you can also call it statically for the same result:

```php
   $productMapper =  Analogue::mapper(Product::class); 
```


