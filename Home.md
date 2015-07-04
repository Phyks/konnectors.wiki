### How to build your own Konnector

#### Introduction

Adding a konnector don't require to masterize the full Cozy app stack. You only need to be familiar with the asynchronous programming of Node.js. 

All the logic will be contained in one file, so understanding the full architecture of the Konnector app is not mandatory. You just have to add your file to the [Konnector folders](https://github.com/cozy-labs/konnectors/tree/master/server/konnectors). 
Let's say you want to submit a Digital Ocean konnector, you will just need to add a `digital_ocean.coffee` file to that folder.

Your file should follow a specific structure. A konnector is divided in 4 parts: dependency declaration, data description (models), konnector description and fetching logic. In the following we'll explain you what to put in this four parts.

#### File Structure

##### Dependencies

Like in any Node.js module you have to declare your external dependencies at the beginning. For that simply use the require function. 

Example:

```coffeescript
americano = require 'americano-cozy'
moment = require 'moment'
requestApi = require 'request-json'
request = require 'request'
cheerio = require 'cheerio'
```

Most common dependencies are listed in this example. Here is why this libs are useful for your konnector:

* [americano-cozy](https://www.npmjs.com/package/americano-cozy) will allow you to declare your data models. It is mandatory
* With [moment](http://momentjs.com/) you will manage date easily.
* [request](https://www.npmjs.com/package/request) is great to fetch webpages you will need to scrap.
* [request-json](https://www.npmjs.com/package/request-json) is a tool to query JSON-based API.
* [cheerio](https://www.npmjs.com/package/cheerio) will allow you to select elements from a downlaoded html page like if you were using Jquery.

##### Data description (models)

##### Konnector description

##### Fetching logic


#### Operation Layers