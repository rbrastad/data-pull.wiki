In this example we are going to pull Chuck Norris jokes from https://api.chucknorris.io/jokes/search?query=music  and store the result into a new repository.

## Configuration
Data PULL uses a JSON configuration for pulling and storing data. The configuration contains of two parts.

- Pull,  Where is the data going to be pulled from.
- Store, Where is data going to be stored

The configuration below pulls data from an url, create the repo and stores each data node in the result in the created repo.

```javascript
// Include data pull into youre JS file.
var dataPull = require("/lib/data-pull");

// Create a configuration.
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

// execute the configuration
var result = dataPull.pullDataByConfig( dataPullConfig );
```
### Pull

***pull.request***

The request node uses the same configuration as http-client library and is configured the same way. The example above shows a simple GET from the url: https://api.chucknorris.io/jokes/search?query=music

http-client: http://repo.enonic.com/public/com/enonic/xp/docs/6.9.3/docs-6.9.3-libdoc.zip!/module-lib_xp_http-client.html

### Store

When data is going to be stored we need to tell where and how to store the data. This is done in the store configuration node. Below is an example of the returned data.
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

### Configuration fields settings for the response data.

***store.dataPath***

Data returned from the request is JSON som we need to tell where we can find data. In the response data below we can see that the data is in the result node of the response. So the dataPath value is set to "result"

**node**

The node configuration says how we are going to store each node in the response. 

***node.nameField***

The nameField maps the name value in the node with this value to the name field of node in the repo. The filed can later be used as an unique ID field for querys and updating data.

**store.repo**

Where is the data going to be stored. The configuration for the repo node uses the same configuration syntax found in RepoConnection, repo and Node library for creating and connecting to a repository.

**store.repo.connect**

Uses the same configuration as in the repo create library 


**store.repo.create**

Uses the same configuration as in the node connect library 

http://repo.enonic.com/public/com/enonic/xp/docs/6.9.3/docs-6.9.3-libdoc.zip!/module-lib_xp_node.html#.connect


