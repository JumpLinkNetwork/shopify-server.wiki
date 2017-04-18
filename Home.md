Welcome to the shopify-server wiki!

# Shopify API

You can provide a full Shopify REST API with the api middleware:

```node
const Koa = require('koa');
const session = require('koa-session');
const shopifyServer = require('shopify-server');
const app = new Koa();
const config = require('./config.json');

const firebaseApp = shopifyServer.utilities.initFirebase(config.app.handle, config.firebase['service-account'], config.firebase.databaseURL);
app.keys = config.app.secrets;
app.use(session(app))

/**
 * Use shopify rest api middleware
 */
app.use(shopifyServer.api.koa({
  contextStorageKey: 'session',
  appName: config.app.handle,
  shopifyConfig: config.shopify,
  firebaseApp: firebaseApp,
}, app));

app.listen(process.env.PORT || 8080);
```

## Routes

### `/api/:appName/:shopName/init/:firebaseIdToken`
REST API to get Shopify Token from firebase, init the shopify api and set the token to session

### `/api/:appName/:shopName/init/shopifytoken/:shopifyToken`
REST API to init Shopify by passing the shopify token as url param and set the token to session

### `/api/:appName/:shopName/test`
REST API to test if the Shopify api is working

### `/api/:appName/:shopName/definitions`
REST API to get all available api definitions

### `/api/:appName/:shopName/:resource/:method`
REST API for all supported api requests from [shopify-api-node](https://github.com/microapps/Shopify-api-node).  
Exmaple: `/api/my-app-name/my-shop-subdomain/shop/get?callback=?&json='{"params":{"fields":"name"}}'`

# Shopify Auth

You can provide a Shopify authentication riutes with the auth middleware:

```node
const Koa = require('koa');
const session = require('koa-session');
const shopifyServer = require('shopify-server');
const app = new Koa();
const config = require('./config.json');

const firebaseApp = shopifyServer.utilities.initFirebase(config.app.handle, config.firebase['service-account'], config.firebase.databaseURL);
app.keys = config.app.secrets;
app.use(session(app))

/**
 * Use shopify auth middleware
 */
app.use(shopifyServer.auth.koa({
  contextStorageKey: 'session',
  appName: config.app.handle,
  shopifyConfig: config.shopify,
  firebaseWebAppConfig: config.firebase,
  firebaseApp: firebaseApp,
}, app));

app.listen(process.env.PORT || 8080);
``` 
## Routes

### `/auth/:appName/:shopName/redirect`

### `/auth/:appName/callback`

### `/auth/:appName/:shopName/token`

# Shopify App Development

## Environment

You need node.js v7.8.0 or higher, we recommend to use [nvm](https://github.com/creationix/nvm) for that. With nvm you can install the latest node.js version with

```
nvm install node
```

### Locally Environment

You need something linke authbind to use port 443 locally without root:

```bash
# Install authbind in Debian/Ubuntu
sudo apt install authbind

# Configure authbind
sudo touch /etc/authbind/byport/443
sudo chown $USER /etc/authbind/byport/443
sudo chmod 755 /etc/authbind/byport/443

# Run simple node app
NODE_ENV=development authbind --deep npm start

# Run node app with forever
NODE_ENV=development authbind --deep forever server.js
```

## Debugging
shopify-server along with many of the libraries it's built with support the **DEBUG** environment variable from [debug](https://github.com/visionmedia/debug) which provides simple conditional logging.

To see all debugging information just pass `DEBUG=shopify-server* npm start`. You can also show specific debugging information using `DEBUG=shopify-server:auth,shopify-server:utilities,shopify-server:api`.

