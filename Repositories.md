*Although we have done our best to cover as much as possible about the repositories here in the documentation, it is inevitable that there will be questions about repositories that we have not answered. We want to be as accessible as possible, so if you need help or support feel free to open up a discussion in the discussions tab.*

## Introduction

Repository setup inspired by the Bosnadev/Repository package. This package is 
an extended, adjusted (but entirely independent) version of that, with its own interfaces and such. 

One major difference to the Bosnadev repository is able to deal with repeated and 
varying calls to the same repository instance, without breaking down or undesirable 
repeated application of Criteria. You can instantiate a repository once and do anything 
with it in any order, and both queries and model manipulation methods will keep working. 

Among the added functionality is the ability to override or 'temporarily' set and 
remove Criteria, post-processing models after retrieval.

I'm well aware that there is much to say against using repositories like this 
(and the repository pattern in general), but i find they have their uses. I prefer using
them to make for easier unit testing in large projects.

### Basic usage 

Simply extend the (abstract) repository class of your choice. The available repositories are:

- `Infrastructure/Abstracts/BaseRepository`
- `Infrastructure/Abstracts/ExtendedRepository`
- `Infrastructure/Abstracts/PostProcessingRepository`

The only abstract method that must be provided is the `->model()` method 
(this is just like the way Bosnadev's repositories are used).

### Make repository 

The `make:repository` command automatically creates a new Eloquent model repository class.
It will also attempt to link the correct Eloquent model, but make sure to confirm that it is properly set up. 

```shell
$ php artisan make:repository UsersRepository
```

The above command will create a repository class named UsersRepository and link the 
User model to it. 

If you want to set the related model explicitly, you can add the 
model class name: 

```shell 
php artisan make:repository UsersRepository "Domain\Users\Models\User"
```

### Base-, Extended and PostProcessing

Depending on what you require, then different abstract repository classes may be extended: 

- **`BaseRepository`**: <br> Only has the retrieval and simple manipulation methods (`->create()`, `->update()` and `->delete()`), and Criteria handling.

- **`ExtendedRepository`**: <br> Handles an *active* check for Models, which will by default exclude any model which will not have its `active` attribute set to true (configurable by setting `hasActive` and/or `activeColumn`). Handles caching using watson/rememberable by default (but you can use your own Caching Criteria if desired). Allows you to set Model scopes, for when you want to use an Eloquent model scope to build your query.

- **`PostProcessingRepository`** <br> Just like Extended, but allows for altering/decorating models after they are retrieved. By default, the only PostProcessor active is one that allows you to hide/unhide attributes on Models.

### Using the repository to retrieve models 

Apart from the basic stuff (inspired by Bosnadev), there are some added methods for retrieval: 

* `->query();`:  Returns an Eloquent/Builder object reflecting the active criteria, for adding flexibility.
* `->count();`: Returns and integer from the amount of records in the collection from your query.
* `->first();`: Returns the first result from the collection matching on your query. 
* `->findOrFail();` Just like `->find();`, but throws an exception if nothing found. 
* `->firstOrFail();` Just like `->first();`, but throws an exception if nothing found.

Every retrieval method takes into account the currently active Criteria
(including one-time overrides), see below.

For the `PostProcessingRepository` goes that postprocessors affect all models returned, and 
so are applied in all the retrieval methods(`->find();`, `->firstOrFail();`, `->all();`
, `->all();`, `->allCallback();`, etc). The `->query()` method returns a Builder object 
and therefore circumvents postprocessing. If you want to manually use the postprocessors, simply call `->postProcess()` on any Model or Collection of models.

### Handling criteria

Just like Bosnadev' repository, Criteria may be pushed onto the repository to
build queries. It is also possible to set default Criteria for the repository by 
overriding the `->defaultCriteria();` method and returning a Collection or Criteria 
instances.

Criteria may be defined or pushed onto the repository by **key**, like so:

```php 
$repository->pushCriteria(new SomeCriteria(), 'KeyForCriteria');
```

This allows you to later remove the Criteria by referring to its key: 

```php 
// You can remove Criteria by Key
$repository->removeCriteria('KeyForCriteria');
```

To change the Criteria that are to be used only for one call, there are helper methods that 
will preserver your currently active Criteria. If you use any of the following, the active Criteria are applied (insofar they are not removed or overridden), and additional 
Criteria are applied only for the next retrieval method. 

```php 
// You can push one-time Criteria
$repository->pushCriteriaOnce(new SomeOtherCriteria());

// You can override active criteria once by using its key
$repository->pushCriteriaOnce(new SomeOtherCriteria(), 'KeyForCriteria');

// You can remove Criteria *only* for the next retrieval, by key
$repository->removeCriteriaOnce('KeyForCriteria');
```

Note that this means that *only* Criteria that have keys can be removed or overridden this way? A `CriteriaKey` enum is provided to more easily refer to the standard keys used in 
the `ExtendedRepository`, such as 'active', 'cache' and 'scope'.

### Configuration

No configuration is required to start using the repository classes. You use it by 
extending an abstract repository class of your choice. 

### Extending the classes

Some properties and methods may be extended for tweaking the way things work. For now 
there is no documentation about this (i will add some later), but the repository 
classes obtain many comments to help you find your way (mainly check the `ExtendedRepository` class).

### Traits 

Additionally, there are some traits that may be used to extend the functionality of the repositories, see `Infrastructure/Traits`:

- **`FindsModelsByTranslation`** <br>
(only useful in combination with the dimsav/laravel-translateble package)

- **`HandlesEloquentRelationManipulation`** <br>
Trait for working with the relation specific method from eloquent

- **`HandlesEloquentSaving`**

I've added these mainly because they may help in using the repository pattern as a means to make unit testing possible without having to mock Eloquent models.