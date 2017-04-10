# Data PULL

A library for pulling data from resources into a Enonic XP repository to be used in an APP or as migration step to Enonic XP.

### Why?

When developing APPs you often need some external data to search in or add to your app. This library can be used to pull data from an external endpoint and save it to a repository that can be used by Enonic XP.

### Usage?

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

### Examples


