# Data PULL

A library for pulling data from resources into a Enonic XP repository to be used in an APP or as migration step to Enonic XP.

## Why?

When developing APPs you often need some external data to search in or add to your app. This library can be used to pull data from an external endpoint and save it to a repository that can be used by Enonic XP.

## Usage?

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

## Examples

### Getting started 
To get started and get a overview what the library do take a look at the Chuck Norris jokes example here: https://github.com/rbrastad/data-pull/wiki/Example:-Chuck-Norris-Jokes



All code examples can be found here: https://github.com/rbrastad/data-pull/tree/master/lib-data-pull-test/src/main/resources/site/services and are implemented as a service for easy testing. 


