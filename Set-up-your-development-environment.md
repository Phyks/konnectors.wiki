### Introduction

Can't wait to have your data automatically stored in your tools? You're in the right place! We are going to help you writing your own data connector. Before starting to write it, you need a proper development environment that requires the following elements:

* [Node.js](#nodejs-4) >= 4.0
* [The Cozy API](#data-system-the-cozy-api), called Data System (to persist data)
* [Coffeescript](#coffeescript-runtime) (to run the dev tools)
* [The Konnectors sources](#konnector-source)
* (Optional) [Data Browser app](#optional-data-browser-app)
* (Optional) [Files app](#optional-files-app)


### Node.js 4

To install Node.js 4.x, it's recommended to use your distribution package. If that's not the case, you can find it in the download section of the official website: https://nodejs.org/en/download/.

On Linux, if not using your distribution package, the simplest solution is to download the sources and compile them:

```
wget https://nodejs.org/dist/v4.4.2/node-v4.4.2.tar.gz
tar -xvzf node-v4.4.2.tar.gz
cd node-v4.4.2
./configure
make
sudo make install
```

Once every command succeeded, check that Node.js is properly installed by typing the following commands:

```
node -v
npm -v
```
The output should be `node 4.x` and `npm 2.x`.

### Data System (the Cozy API)

The Data System will allow your application to store the imported data. Hence, you will be able to check that everything worked fine. Here we will use a development version. Please do not use it in production.

So, first install it:

```
sudo npm install cozy-data-system-dev -g
```

Then run it:

```
cozy-data-system-dev
```

Finally send a request to it. It will ensure that everything works fine:

```
curl http://localhost:9101
```

### Coffeescript runtime

Coffeescript runtime will allow you to run the dev tools that will help you in making your connector.  For that simply install it with the following command:

```
npm install coffee-script -g
```

Note: You can also install coffee-script using your distribution packages.

### Konnector Source

Now get the Konnectors source (it's recommended that you fork the repo first and clone your fork):

```
git clone https://github.com/cozy-labs/konnectors
```

Once you have the sources, install the dependencies:

```
cd konnectors
npm install
```

You're now ready to write your first konnector!

### Optional: Data Browser app

The data browser is a nice app to visualize your data. You can grab it in another aside of Konnectors:

Install it (dev mode): 
```
git clone https://github.com/doubleface/cozy-databrowser.git
cd cozy-databrowser
npm install
```

Then run it:
```
coffee server.coffee
```

### Optional: Files app

With the Files app, you will be able to check if your files (like for bill connectors) are properly saved.

Install it (dev mode): 
```
git clone https://github.com/cozy/cozy-files.git
cd cozy-files
npm install
```

Then run it:
```
coffee server.coffee
```
