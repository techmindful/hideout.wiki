Hideout can be hosted on a linux system with amd64 CPU. Ideally I'd like to host it on a Raspberry Pi, because it's very affordable. But Haskell didn't play well with the ARM CPU on my Pi 3. So currently I've only successfully hosted Hideout on a spare laptop. Rented VPS works too, but it's not ideal for Hideout. See section titled "Hideout is designed to be self-hosted" in [README](https://github.com/techmindful/hideout#hideout-is-designed-to-be-self-hosted).

Hideout is tested to work on Debian. Testing on other distros is very welcomed.

---

This guide assumes:
Hideout is hosted at `~/hideout`.
Domain name is `ourhideout.xyz`.

To host hideout, first download the latest release from the release page: https://github.com/techmindful/hideout/releases

Unzip it somewhere. This guide assumes `~/hideout`.

You'll need nginx for the server. Get it here: https://nginx.org/

We need to config nginx. You can skip this part if you are familiar with nginx. I'm no expert. I started with nginx's default config at `/etc/nginx/nginx.conf`:
```

user  nginx;
worker_processes  auto;

error_log  /var/log/nginx/error.log notice;
pid        /var/run/nginx.pid;


events {
    worker_connections  1024;
}


http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  /var/log/nginx/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    keepalive_timeout  65;

    #gzip  on;

    include /etc/nginx/conf.d/*.conf;
}
```
Notice the last line `include /etc/nginx/conf.d/*.conf;`. It brings in all the extra configs stored in `/etc/nginx/conf.d`. So let's create a config for Hideout at `/etc/nginx/conf.d/ourhideout.xyz.conf`:
```
```