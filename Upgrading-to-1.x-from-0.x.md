Here's a breakdown of how to change your code for each **breaking** change

- **Replaced Brisket.ServerApp, Brisket.ClientApp with Brisket.App**
- **Replaced Brisket.Routers with App.useRouters**

```js
const Brisket = require('brisket');

const Routers = Brisket.Routers.toUse({

  CatchAllRouter: require('./CatchAllRouter'),

  routers: [
    require('./FooRouter')
  ]

});

const ServerApp = Brisket.ServerApp.extend({

  routers: Routers,

  start(options) {
    // do some server work
  }

});

const ClientApp = Brisket.ClientApp.extend({

  routers: Routers,

  start(options) {
    // do some client work
  }

});
```

becomes

```js
const App = require('brisket').App;

App.useRouters({

  CatchAllRouter: require('./CatchAllRouter'),

  routers: [
    require('./FooRouter')
  ]

});

App.addServerInitializer(({ environmentConfig, serverConfig }) => {
  // do some server work
});

// Initialize client
App.addClientInitializer(({ environmentConfig }) => {
  // do some client work
});

App.start();
```

**Note:** This is one way to port your ServerApp, ClientApp. [Click here for full Brisket.App api](https://github.com/bloomberg/brisket/blob/master/docs/brisket.app.md).

- **Removed Brisket.Model (use Backbone.Model)**
- **Removed Brisket.Collection (use Backbone.Collection)**

```js
const Brisket = require('Brisket');

const MyModel = Brisket.Model.extend();
const MyCollection = Brisket.Collection.extend();
```

becomes

```js
const Backbone = require('Brisket').Backbone;

const MyModel = Backbone.Model.extend();
const MyCollection = Backbone.Collection.extend();
```

- **Removed Brisket.Controller**

Brisket.Controller has been removed from the api. Brisket.Controller existed because it used to be impossible to call one route handler from another. That limitation was fixed in version [0.49.0](https://github.com/bloomberg/brisket/releases/tag/0.49.0). You may not need a Controller anymore. If you still do, [click here for the implementation of Brisket.Controller](https://github.com/bloomberg/brisket/blob/0.x/lib/controlling/Controller.js).

- **Replaced Brisket.RouterBrewery with Brisket.Router**

Setting up defaults and creating Routers changes from:

```js
const Brisket = require('brisket');
const Layout = require('./Layout');
const ErrorViewMapping = require('./ErrorViewMapping');

const RouterBrewery = Brisket.RouterBrewery.makeBreweryWithDefaults({

  layout: DefaultLayout,
  errorViewMapping: ErrorViewMapping

});

const MyRouter = RouterBrewery.create({
  routes: {
    'route': 'routeHandler'
  },

  routeHandler: function() {

  }
});
```

to:

```js
const Brisket = require('brisket');
const Layout = require('./Layout');
const ErrorViewMapping = require('./ErrorViewMapping');

const Router = Brisket.Router.extend({

  layout: DefaultLayout,
  errorViewMapping: ErrorViewMapping

});

const MyRouter = Router.extend({
  routes: {
    'route': 'routeHandler'
  },

  routeHandler: function() {

  }
});
```

- **Removed environmentConfig.clientAppUrl parameter to Brisket.createServer (specify your application bundle in your layout html)**

Instead of passing the path to your javascript bundle to Brisket.createServer like this:

```js
var brisketServer = Brisket.createServer({
  environmentConfig: {
    clientAppUrl: '//www.myapp.com/application.js'
  }
});
```

include the script directly in your layout html however you want:

```html
<!DOCTYPE>
<html>
<head>
  <title>My app</title>
</head>
<body>
  <script src="//www.myapp.com/application.js" async></script>
</body>
</html>
```

- **Removed apiHost parameter to Brisket.createServer (use apis parameter instead)**

```js
var brisketServer = Brisket.createServer({
  'apiHost': 'http://api.example.com'
});
```

becomes

```js
var brisketServer = Brisket.createServer({
  apis: {
    'api': { host: 'http://api.example.com' }
  }
});
```

- **Removed clientAppRequirePath parameter to Brisket.createServer**

This parameter is not necessary anymore :)