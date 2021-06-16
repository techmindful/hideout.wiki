Hideout can be hosted on a linux system with amd64 CPU. Ideally I'd like to host it on a Raspberry Pi, because it's very affordable. But Haskell didn't play well with the ARM CPU on my Pi 3. So currently I've only successfully hosted Hideout on a spare laptop. I'll try Pi 4 when I get one. Rented VPS works too, but it's not ideal for Hideout. See section titled "Hideout is designed to be self-hosted" in [README](https://github.com/techmindful/hideout#hideout-is-designed-to-be-self-hosted).

Hideout is tested to work on Debian. Testing on other distros is very welcomed.

---

This guide assumes:
* Hideout will be hosted at `/home/user/hideout-1.0.0`. Version number may be different.
* Domain name will be `ourhideout.xyz`.

To host hideout, first download the latest release from the release page: https://github.com/techmindful/hideout/releases

Unzip it to `/home/user/hideout-1.0.0`.

We need nginx for the server. Get it here: https://nginx.org/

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
server {

  server_name www.ourhideout.xyz;

  root /home/user/hideout-1.0.0/;

  location / {
    try_files $uri $uri/ /index.html;
  }

  location ~ /api {
    proxy_pass http://localhost:9000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
  }

  listen 80;
}
```
Change your `server_name` and `root` based on your domain name, and file location.

Now if you start nginx with `sudo nginx`, you should see Hideout running at `localhost`.

Now is the time to setup domain name, DNS, and HTTPS. I'm going to switch to my perspective here, because there are multiple ways to make it work, and I don't want to sound like a sales associate by saying things like "okay now you should get a domain from Njalla and buy Mullvad VPN".

In my case, I'm hosting Hideout behind Mullvad VPN with its (open-source) app, which allows port-forwarding. It's an easy process, and I don't need to setup port-forwarding elsewhere. If you are hosting Hideout without a VPN, you probably need to setup port-forwarding on your router and firewall. A caveat is that Mullvad assigns me a random port number. Let's assume it's 50000 in this guide. This requires me to change the `listen 80` in `ourhideout.xyz.conf` to `listen 50000.

I get my domain name at Njalla: https://njal.la/, a "privacy-aware domain service". For the domain's DNS, I add an A record, fill in its name with "www", and its content with the "Out" IP shown on my Mullvad app. I give the record a short TTL. I don't continue until I test to see that I can reach Hideout by visiting `http://www.ourhideout.xyz:50000`.