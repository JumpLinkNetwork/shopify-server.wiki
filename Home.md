Welcome to the shopify-server wiki!

# Shopofy App Development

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

