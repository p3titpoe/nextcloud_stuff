Add client push to nextcloud
First we need to install a redis server

```
sudo apt install redis-server  
```

```
sudo systemctl start redis-server
```

```
usermod -a -G redis www-data
```

```
nano /etc/redis/redis.conf
```

Flip these settings

```
port 0
unixsocket /var/run/redis/redis-server.sock
unixsocketperm 775
```

Settings in nextcloud config.php

```
'memcache.locking' => '\OC\Memcache\Redis',
'memcache.local' => '\OC\Memcache\APCu',
'memcache.distributed' => '\OC\Memcache\Redis',
'redis' => [
    'host' => '/var/run/redis/redis-server.sock',
    'port' => 0,
    'timeout' => 1.5,
],
```

- Need to install php-redis

```bash
apt install php-redis
```

Notify_push

- Download the app from Appstore
- Follow these instructions:
- https://github.com/nextcloud/notify_push/

We need to setup a daemon(service) for push to work
The notify_push.service(for systemd) should look like this:

```
[Unit]
Description = Push daemon for Nextcloud clients
After=php-fpm.service mariadb.service redis-server.service

[Service]
Environment=PORT=7867
# Enable / Disbale the tracing in logs
#Environment=LOG=notify_push=trace
Environment=NEXTCLOUD_URL=https://testcloud.rimshot.lu
# 
ExecStart=notify_push /var/www/nextcloud/config/config.php
Type=notify
User=www-data
Group=www-data

[Install]
WantedBy = multi-user.target
```

Add these lines to your Apache conf:

```
  ProxyRequests Off
  RequestHeader set X-Forwarded-Proto "https"
  ProxyPass /push/ws/ ws://127.0.0.1:7867/ws/ upgrade=websocket
  ProxyPass /push/ http://127.0.0.1:7867/
  ProxyPassReverse /push/ http://127.0.0.1:7867/
```

Don’t forget to activate proxy_http

```bash
a2enmod proxy
a2enmod proxy_http
systemctl restart apache2
```

Add to your config.php:

```
'trusted_proxies' => ['127.0.0.1','::1'],
```

Restart the webserver.

Below is a simple python websocket.
notify_push needs user/passw

```python
    async def connect_to_notify_push(username, app_token, nextcloud_url):
        # Connect to the WebSocket
        web_sock_url = f"wss://nextcloud.example.com/push/ws/"
        async with websockets.connect(web_sock_url,) as websocket:
                 await websocket.send(username)
                 await websocket.send(app_token)
            
            # Wait for authentication confirmation
                 auth_response = await websocket.recv()
                 if auth_response == "authenticated":
					  						print("Successfully connected to notify_push!")
            
    asyncio.run(connect_to_notify_push(username,nextcloud_passwd, server_url))
```

<https://docs.nextcloud.com/server/stable/admin_manual/configuration_server/caching_configuration.html>

<https://lab.uberspace.de/guide_notify_push/>
