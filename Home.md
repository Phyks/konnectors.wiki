### How to build your own Konnector

Adding a konnector don't require to masterize the full Cozy app stack. It only requires to be familiar with the asynchronous programming of Node.js. 

All the logic will be contained in one file, so you don't need to understand the full architecture of the Konnector app. You just have to add your file to the [Konnector folders](https://github.com/cozy-labs/konnectors/tree/master/server/konnectors). 
Let's say you want to submit a Digital Ocean konnector, you will just need to add a `digital_ocean.coffee` file to that folder.

Then your file should follow a specific structure. A konnector is divided in 4 parts: dependency declaration, data description (models), konnector description and fetching logic. In the following we'll explain you what to put in this four parts.


##### Dependencies

##### Data description (models)

##### Konnector description

##### Fetching logic