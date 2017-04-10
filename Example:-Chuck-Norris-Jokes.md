This example show how you can pull Chuck Norris Jokes from an open REST API and save the data in an repository.

The full example can be found here: https://github.com/rbrastad/data-pull/blob/master/lib-data-pull-test/src/main/resources/site/services/data-pull-chuck-norris/data-pull-chuck-norris.js


### Configuration

```javascript var dataPullConfig = {
        // Where to pull data from the response should be in JSON.
        pull : {
            // Same config as http-client request: http://repo.enonic.com/public/com/enonic/xp/docs/6.9.3/docs-6.9.3-libdoc.zip!/module-lib_xp_http-client.html#.request
            request: {
                url: "https://api.chucknorris.io/jokes/search?query=music",
                method: "GET"
            }
        },

        store : {
            // Where in the JSON response is the data we are going to store
            // {
            //     total: 25,
            //     result: [
            //          {
            //              category: null,
            //              icon_url: "https://assets.chucknorris.host/img/avatar/chuck-norris.png",
            //              id: "2M8O6f1OTROCE0Xjab5pPQ",
            //              url: "http://api.chucknorris.io/jokes/2M8O6f1OTROCE0Xjab5pPQ",
            //              value: "Chuck Norris recently created a new genre of music, by fusing country music with East Coast gansta rap and Swedish death metal while incorporating elements of Tibetian throat-singing. He calls it Norrisound."
            //          },           
            dataPath: "result",
            node : {
                // The field in the response that is used as unique name in the node in the repo
                // If no nameField is added you will get duplicates when config is run again with a new name and path id
                nameField:"id"
            },
            repo : {
                // Same config as xp-node connect: http://repo.enonic.com/public/com/enonic/xp/docs/6.9.3/docs-6.9.3-libdoc.zip!/module-lib_xp_node.html#.connect
                // Where is the data going to be stored and thsi is how we connect to it.
                connect : {
                    repoId: "chucknorris",
                    branch: "master"
                },
                // Same config as xp-repo create: http://repo.enonic.com/public/com/enonic/xp/docs/6.9.3/docs-6.9.3-libdoc.zip!/module-lib_xp_repo.html#.create
                // If the repo does not exist we create a new repo with this config.
                create :{
                    id: "chucknorris"
                }
            }
        }

    };

    // Do config and ge tthe result
    var result = dataPull.pullDataByConfig( dataPullConfig );
```