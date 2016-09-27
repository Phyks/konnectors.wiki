#### Introduction

First, let's explain what a Konnector is. It's a piece of software to fetch some data from a vendor website or API. It's useful when you want to retrieve information like your sleep activity, your phone bills or your last tweets.

Fetched data are stored in your Cozy with the aim to be reused by other applications. Data are stored as records in the database. Data provided as PDF files (like bills) can be downloaded too. They will appear in your Files application like any file.

Adding a connector doesn't require to understand the full Cozy app architecture. You only need to be familiar with the asynchronous programming of Node.js.

All the logic will be contained in one file. To add your connector, you have to add this file to the [Konnectors folder](https://github.com/cozy-labs/konnectors/tree/master/server/konnectors).

In this guide, we will consider the example of a Digital Ocean konnector, and walk you through the steps to get it working. Of course, you will most likely write a connector for another site :)

First, you will need to add a `digital_ocean.js` file to the [Konnectors folder](https://github.com/cozy-labs/konnectors/tree/master/server/konnectors). Your file should follow a specific structure to work properly. A typical connector file is divided in 4 parts:

1. dependency declaration
2. data description (models)
3. connector description 
4. fetching logic. 

Let us detail more in depth what should be put in each part.

#### File Structure

##### Dependencies

Like in any Node.js module you have to declare your external dependencies at the beginning. For that, simply use the require function. 

Example:

```javascript
var moment = require('moment');
var requestApi = require('request-json');
var request = require('request');
var cheerio = require('cheerio');
```

Dependencies listed above are the most commonly used. You sould crosscheck with your needs and import only libraries you need. Here is why these libs might be interesting for your connector:

* [moment](http://momentjs.com/) will ease date management.
* [request](https://www.npmjs.com/package/request) is great to fetch webpages you will need to scrap.
* [request-json](https://www.npmjs.com/package/request-json) is a tool to query JSON-based API.
* [cheerio](https://www.npmjs.com/package/cheerio) will allow you to select elements from a downloaded html page (scrap the webpage) like if you were using jQuery.

##### Data description (models)

The second step is to describe the structure of the data you are going to store.

Example:
```javascript
// NB: this model is written here as example. If you want to declare bills,
// it's better if you use a pre-defined model.
// Ex: var Bill = require('../models/bill');
var Bill = cozydb.getModel('Bill', {
  date: moment, //an instanceof moment
  vendor: String,
  type: {type: String, default: 'hosting'},
  amount: Number,
  fileId: String,
});
```

Here we declare a model through the `cozydb` module. You tell here which field can be found on any instance of this model. For every field, we give a type and sometimes additional information (like the default value).
Once you build an instance from data fetched on your target website/API, you have to create new model instances. Then you can save each model to store the data inside the Cozy. The best way for that is to use the `.create` at the class level.

```javascript
var bill = {
  date: moment('01-02-2015').toString(), //a string that can be parse with Date.parse
  vendor: 'Free',
  amount: 20.0
};

// It's just here as an example: the saveDataAndFile layer will automatically do this for you
Bill.create(bill, function (err) {
  if (!err) {
    console.log('Bill created');
  };
});
```


##### Konnector description

The application needs a description for your Konnector. This description is composed of:

* **name**: the displayed name of the Konnector.
* **vendorLink**: the website of the vendor related to the konnector. A link to the website is displayed to the user so that he can check he is providing the good credentials.
* **models**: List of models used by the konnector (we just link previously declared models to the konnector).
* **fields**: the list of field proposed to the user. That way the user can give required data to allow Konnector to connect to the target website/API on the user behalf.
* **fetchOperations**: List of operations to perform to fetch data on the target website.

*List of available fields*

* *text*: simple text field.
* *password*: hidden text field.
* *folderPath*: a selection box to chose a folder from the file application (required to save downloaded files).

*Example*

The connector description require to use the `base_konnector` module:

```javascript
module.exports = require('../lib/base_konnector').createNew({
  name: 'Digital Ocean',
  vendorLink: 'https://www.digitalocean.com/',

  models: [Bill],

  fields: {
    login: 'text',
    password: 'password',
    folderPath: 'folder'
  } 

  fetchOperations: [
    // This part is described below.
  ]
});
```

#### Fetching logic and Operation Layers

We propose you an architecture for your konnectors. It's based on layers. Layers are operations that will lead to the fetching and storage of the data. They work the same way as [Express middlewares](http://expressjs.com/guide/using-middleware.html). All layers share the same parameter. They change that parameters to communicate each other. The execution order matters. Every layer will add new thing to the parameters and allow the next ones to perform their own operation based on the added information.

That way we can reuse operation layers between konnector and avoid to rewrite always the same thing. See in the following example. Our konnector will create a fetcher object that will run operation layers described before. Each layer is a simple function. Only the logIn and the parsePage layer are specific to the current Konnector. All others are already written and can be used in other konnectors.

```javascript
  fetchOperations: [
    logIn,
    parsePage,
    saveData
  ]
```

`login`, `parsePage` and `saveData` are functions that you need to write yourself. They will contain the action to perform to retrieve data and save them into the Cozy. Each function are considered as operation layers and must follow the same behavior:

* It keeps the same signature with following arguments:
    * *requiredFields*: Values given by the user for each fileds listed in the description.
    * *entries*: Object to store information related to entries to store into the cozy. This object is passed through all operation layers.
    * *data*: Object to store raw information retrieved from the target website. This object is passed through all operation layers.
    * *next*: The function to call when it's time to call the next layer. 
* The operation ends when the function next is called.


Example of operation layer implementation:

```javascript
// login layer we log in and save the session cookie in the request library.
function logIn (requiredFields, entries, data, next) {
  var options = {
    method: 'POST',
    jar: true,
    url: "https://subscribe.free.fr/login/login.pl",
    form: {
      pass: requiredFields.password,
      login: requiredFields.login
    }
  };
  request(options, function (err, res, body) {
    // Request stores session cookie in RAM. So now, we can request 
    // the website like we are logged in.
    next();
  });
}

// Parse page layer: we parse the page and store the result in the entries field.
function parsePage (requiredFields, entries, data, next) {
  var url = "https://adsl.free.fr/liste-factures.pl";
  entries.fetched = [];
  request.get(url, function (err, res, body) {
    var $ = cheerio.load(body);
    $('.pane li').each(function () {
      var amount = $($(this).find('strong').get(1)).html();
      amount = parseFloat(amount.replace(' Euros', ''));
      var month = $(this).find('.date');
      var date = moment(month, 'YYYYMM');

      entries.fetched.push({
        date: date
        amount: amount
        vendor: 'Free'
      });
      next();
    });
  });
}

// Save data to the Cozy.
function saveData (requiredFields, entries, data, next) {
  async.eachSeries(entries.fetched, function (bill, callback) {
     Bill.create(bill, callback);
  }, next);
}
```

#### Scrap a webpage

Now that you understand better how the konnector architecture works, we'll explain better the basics of web scrapping.

The first step is to login like if you were the user. For that you must go to the target login page and activate your browser network watcher (ctrl+shift+Q in Firefox). Then simply login into your target website. You will see in the network watcher query list a POST query that performs the login action. So to allow your konnector to fetch user information you will have to mimic this request. The analyze of the network watcher will give you the target url for login and the required fields required. 
Ex: For the Free website the login url is `https://subscribe.free.fr/login/login.pl` and the required fields are `pass` and `login`.

With that information, you can now use the `request` library to send a POST request to the login page. Don't forget to activate the cookie jar. It's an option that makes `request` store session information.

```javascript
var options = {
  method: 'POST',
  jar: true,
  url: "https://subscribe.free.fr/login/login.pl",
  form: { 
    pass: requiredFields.password,
    login: requiredFields.login
  }
};

request(options, function (err, res, body) {
  // Now we are logged in.
});
```

Once you are logged in you can fetch the page on the behalf of the user and parse it to grab his data. You will use `request` to fetch the page and `cheerio` to get the content of the part that interests you. Once again you will have to connect with your browser first. With the Inspector (ctrl+shift+C), you will see which part of the id and classes of the html tag of which the content should be extracted.

```javascript
var billsToSave = [];
var url = "https://adsl.free.fr/liste-factures.pl";
request.get(url, function (err, res, body) {

  var $ = cheerio.load(body);
  $('.pane li.bill-line').each(function () {
    var amount = $('.amount').html();
    amount = parseFloat(amount.replace(' Euros', ''));

    var month = $(this).find('.date');
    var date = moment(month.html(), 'YYYYMM');

    billsToSave.push({
      date: date,
      amount: amount,
      vendor: 'Free'
    });
  });
});
```

Once you're done with the parsing, you can save the bill data to database.

#### Request an API

If the target vendor did his job well, it provides an API. This makes things simpler to fetch the user data. Now you need to refer to the vendor API documentation to see what you could do. Most of API are JSON-based. For this job we recommend the use of `request-json` which is better to request APIs than `request`.

Many APIs simply requires a basic authentification. Here is an example to connect on Github that will show you how to set auth and query a page with the Github API.

```javascript
var client = requestJson.createClient('https://api.github.com');

var username = requiredFields.login;
var pass = requiredFields.password;
client.setBasicAuth(username, pass);

var path = "users";
client.get(path, function (err, res, users) {
   console.log(users);
});
```

#### Common layers

Many connectors do the same operation than others. That's why we created common layers that can be reused in several konnectors.

Common layers can be required from the lib directory. They act a little bit differently than other layers. When you require them you import a function that will generate the layer that will be used. 

```javascript
var filterExisting = require('../lib/filter_existing');
var saveDataAndFile = require('../lib/save_data_and_file');
var linkBankOperation = require('../lib/link_bank_operation');

...

  fetchOperation: [
    logIn,
    parsePage,
    filterExisting(log, PhoneBill),
    saveDataAndFile(log, PhoneBill, 'bouygues', ['facture']),
    linkBankOperation({
      log: log,
      model: Bill,
      identifier: 'bouyg',
      minDateDelta: 4,
      maxDateDelta: 20,
      amountDelta: 0.1
    })
  ]

```

**filterExisting**

*Action*

It requires that the `entries` object has a `fetched` attribute which is an array of fetched data to save. It will build a `filtered` field which will be an array of data that will contain only data that are not currently stored in the database. It checks for data existence through the data attribute.

*Parameters*

* `log`: a `printit` logger. See the [printit documentation](https://github.com/cozy/printit#it-began-with-a-consolelog) for details
* `model`: a model object to check for.

*Usage*

```javascript
filterExisting(log, Bill)
```

**saveDataAndFile**

*Action*

This layer will persist data as a Cozy document for each entries listed in the `filtered` field of the entries object. If a `pdfurl` field is set on the entry object. The pdf is downloaded and a file is created for the File application.

*Parameters*

* `log`: a `printit` logger. See the [printit documentation](https://github.com/cozy/printit#it-began-with-a-consolelog) for details
* `model`: a model object used to save data.
* `suffix`: added to filename. This allows you to omit the "vendor" property on your bill object.
* `tags`: to apply to created files

*Usage*

```javascript
saveDataAndFile(log, Bill, 'github', ['bill']))
```

**linkBankOperation**


*Action*

This layer makes sense only for bill data.

It takes entries stored in the `fetched` field of the `entries` object. Then for each entry it will look for an operation that could match this entry. Once found, it attachs a binary to the bank operation. It's the same binary that is attached to the corresponding file object. 

The criterias to find a matching operation 
are:

* Operation label should contain one of the identifiers given in parameter.
* The date should be between (bill date - dateDelta) and (bill date + dateDelta). Where dateDelta is given as a parameter and is in days.
* The amount should be between (bill amount - amountDelta) and (bill amount + amountDelta). Where amountDelta is given as a parameter.

*Parameters*

* `log`: a `printit` logger. See the [printit documentation](https://github.com/cozy/printit#it-began-with-a-consolelog) for details
* `model`: a model object to check for.
* `identifier`: a string or an array of strings to look for in the operation label (case insensitive: the layer will automatically set it to lowercase).
* `dateDelta`: the number of days allowed between the bank operation date and the bill date  (15 by default). 
* `amountDelta`: the difference between the bank operation amount and the bill amount (useful when the currency is not the same) (0 by default).
* `isRefund`: boolean telling if the operation is a refund or not. By default, it is `false`. Allows to match only operations with positive amount if set to `true`.

*Usage*

```javascript
linkBankOperation({
    log: log,
    model: Bill,
    identifier: 'github',
    dateDelta: 4,
    amountDelta: 5
})
```