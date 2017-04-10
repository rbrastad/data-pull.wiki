# Data PULL

A library for pulling data from resources into a Enonic XP repository to be used in an APP or as migration step to Enonic XP.

### Why?

When developing APPs you often need some external data to search in or add to your app. This library can be used to pull data from an external endpoint and save it to a repository that can be used by Enonic XP.

### How to?

***build.gradle***

```javascript
 maven {
            url 'https://dl.bintray.com/rbrastad/enonic'
        }
```

*** include the library in your code ***

```javascript
 var dataPull = require("/lib/data-pull");
```


### Example

An example where we are going to pull Chuck Norris jokes into a new repository from https://api.chucknorris.io/jokes/search?query=music 

```javascript
var dataPullConfig = {
        pull : {
            request: {
                url: "https://api.chucknorris.io/jokes/search?query=music",
                method: "GET"
            }
        },

        store : {
            dataPath: "result",
            node : {
                nameField:"id"
            },
            repo : {
                connect : {
                    repoId: "chucknorris",
                    branch: "master"
                },
                create :{
                    id: "chucknorris"
                }
            }
        }

    };

    var result = dataPull.pullDataByConfig( dataPullConfig );
```

Data PULL uses a JSON configuration for pulling and storing data. The configuration contains of two parts.

- Pull,  Where is the data going to be pulled from.
- Store, Where is data going to be stored


**Pull**

Where is the data.

***Request***
The request node and uses the same configuration as http-client library and can be configured the same way. The example above shows a simple GET from the url: https://api.chucknorris.io/jokes/search?query=music

***Store***

When data is going to be stored we need to tell where and how to store the data.

***dataPath***

Data returned from the request is JSON som we need to tell where we can find data. In the repsonse data below we can see that the data is in the result element from the response. So the dataPath value is set to "result"

```javascript
 {
	total: 25,
	result: [
		{
		category: null,
		icon_url: "https://assets.chucknorris.host/img/avatar/chuck-norris.png",
		id: "2M8O6f1OTROCE0Xjab5pPQ",
		url: "http://api.chucknorris.io/jokes/2M8O6f1OTROCE0Xjab5pPQ",
		value: "Chuck Norris recently created a new genre of music, by fusing country music with East Coast gansta rap and Swedish death metal while incorporating elements of Tibetian throat-singing. He calls it Norrisound."
		},
		{
		category: null,
		icon_url: "https://assets.chucknorris.host/img/avatar/chuck-norris.png",
		id: "K6Cv7y9MTjaTsc8ynm91AA",
		url: "http://api.chucknorris.io/jokes/K6Cv7y9MTjaTsc8ynm91AA",
		value: "chuck norris can play angry birds, listen to music and watch movies on a pay-phone... and all for free"
		},...
```






### Examples

All Examples can be found here: https://github.com/rbrastad/data-pull/tree/master/lib-data-pull-test/src/main/resources/site/services and are implemented as a service for easy testing. 


### External resources

http-client: http://repo.enonic.com/public/com/enonic/xp/docs/6.9.3/docs-6.9.3-libdoc.zip!/module-lib_xp_http-client.html
