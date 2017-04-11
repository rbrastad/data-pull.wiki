# Data PULL

A library for pulling data from resources into a Enonic XP repository to be used in an APP for easy access and search. 

When developing APPs you often need some external data to search in or add to your app. This library can be used to pull data from a REST API resource and store them. 

The library can be used for:
- Pull data so they can be search on.
- Migrating data to Enonic XP.
- Pull data for easy access in its own repository.

## Usage

***build.gradle***

```javascript
 maven {
            url 'https://dl.bintray.com/rbrastad/enonic'
        }
```

***include the library in your code***

```javascript
 var dataPull = require("/lib/data-pull");
```

## Getting started

To get started and get a overview what the library do take a look at the Chuck Norris jokes example here: https://github.com/rbrastad/data-pull/wiki/Example:-Chuck-Norris-Jokes



All code examples can be found here: https://github.com/rbrastad/data-pull/tree/master/lib-data-pull-test/src/main/resources/site/services and are implemented as a service for easy testing. 


