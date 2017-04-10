Welcome to the shopify-server wiki!

# Shopify App Development

## Debugging
shopify-server along with many of the libraries it's built with support the **DEBUG** environment variable from [debug](https://github.com/visionmedia/debug) which provides simple conditional logging.

To see all debugging information just pass `DEBUG=shopify-server* npm start`. You can also show specific debugging information using `DEBUG=shopify-server:auth,shopify-server:utilities,shopify-server:api'`.

## Locally Environment

You can use authbind to use port 443 locally:

```bash
# Install authbind in Debian/Ubuntu
sudo apt install authbind

# Configure authbind
sudo touch /etc/authbind/byport/443
sudo chown $USER /etc/authbind/byport/443
sudo chmod 755 /etc/authbind/byport/443

# Run simple node app
authbind node server.js

# Run node app with forever
authbind --deep forever server.js
```

