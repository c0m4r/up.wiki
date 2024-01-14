## Loki integration

As an additional security measure you might want to scan uploaded files for malware.

Uploader will use [Loki (daemonized)](https://github.com/c0m4r/Loki-daemonized) if present, which is a fork of [Loki - Simple IOC and YARA Scanner](https://github.com/Neo23x0/Loki), able to work as a daemon and accept single file scans in a server/client manner.

This will however extend the file upload time, especially for bigger files, apart from the fact that such scanning may be considered as an overkill.

### Disclaimer

This solution is experimental and may in itself introduce DoS vulnerability on higher load. Also, daemonized version of Loki isn't as reliable and you have to make sure that it works as expected.

### Requirements

* PHP module: `sockets`
* Temporary upload directory (upload_tmp_dir, usually /tmp) must be shared between PHP and Loki
* Loki scan enabled in config.php (`"loki" => true`)

### Recommendations

* Significant hardware resources for higher amounts of uploaded files
* Rate limiting / DoS prevention
* [Strict nginx configuration](https://github.com/c0m4r/up/blob/main/.docker/nginx/conf.d/default.conf)

### Docker

In this setup it's important to share /tmp between php-fpm and loki containers so Loki could scan files temporarily saved by PHP.

You also have to set `loki_host => "loki"` in config.php, which points to the container name, resolved inside docker.

```
git clone https://github.com/c0m4r/up.git
cd up
git clone https://github.com/c0m4r/Loki-daemonized
mv .docker/docker-compose-with-loki.yml docker-compose.yml
chown 82:82 i logs -R
wget https://getcomposer.org/download/2.6.6/composer.phar
echo "72600201c73c7c4b218f1c0511b36d8537963e36aafa244757f52309f885b314  composer.phar" | sha256sum -c || rm composer.phar
docker compose up -d
docker compose exec php-fpm /bin/sh -c "cd /usr/share/nginx/html && php composer.phar update"
sed -i '/\"loki\"/s/false/true/g' config.php
sed -i '/\"allowed_hosts\"/s/\'localhost\'/\'localhost\,localhost\:8080\''/g' config.php
```

docker-compose.yml:

```yaml
version: "3.9"
services:
  server:
    image: nginx:mainline-alpine
    ports:
      - 8080:80
    volumes:
      - ./.docker/nginx/nginx.conf:/etc/nginx/nginx.conf
      - ./.docker/nginx/conf.d/:/etc/nginx/conf.d/
      - .:/usr/share/nginx/html/
    depends_on:
      - php-fpm
    links:
      - php-fpm
  php-fpm:
    image: joseluisq/php-fpm:8.2
    environment:
      - "ENV_SUBSTITUTION_ENABLE=true"
      - "PHP_MEMORY_LIMIT=128M"
      - "PHP_FPM_LISTEN=9090"
      - "PHP_SESSION_GC_MAXLIFETIME=1440"
      - "PHP_EXPOSE_PHP=Off"
    expose:
      - "9090"
    volumes:
      - .:/usr/share/nginx/html/
      - /tmp:/tmp
  loki:
    build: Loki-daemonized/addons/docker/default
    volumes:
      - /tmp:/tmp
    expose:
      - "1337"
```

### Additional yara rules

Because we want to protect against webshells it's a good idea to supplement the rules with additional ones. I found [php-malware-finder](https://github.com/jvoisin/php-malware-finder/tree/master) rules working quite well. They work a bit excessive while scanning other files, causing a lot of false positives, but because we want to block any php webshells mimicing image files, this could turned out to be an advantage. Still, I had to filter out some rules causing false positives and interfering with signature-base.

[php-malware-finder yara rules for Loki](https://gist.github.com/c0m4r/50065f718dd91f6bba7d022bb3878733)

```
cd Loki-daemonized
curl -Ls \
    https://raw.githubusercontent.com/jvoisin/php-malware-finder/aca14bfc3b2fa40a470a4f0fd8dcc1e0856f9c1c/data/php.yar \
    | grep -vE '(powershell|safemode_bypass|\$comment)' \
    | sed 's/global private/private/g;' \
    | sed 's/include "whitelist.yar"//g;' \
    | sed 's/ and not IsWhitelisted//g;' \
    | sed 's/^{/{\n   meta:\n      description = "php-malware-finder"\n      author = "jvoisin"\n      reference = "https\:\/\/github\.com\/jvoisin\/php-malware-finder"\n/g;' > signature-base/yara/php-malware-finder.yar
```

### How it works

Loki scan will be invoked before the file is about to be saved.

![image](https://github.com/c0m4r/up/assets/6292788/172e1a30-72f0-42ca-9512-f2930e3c235e)

If Loki detects anything suspicious, the file will not be saved and an error message will appear:

![image](https://github.com/c0m4r/up/assets/6292788/df3ba0ad-fe1e-441d-b0b4-3350836c5c22)

Detected malware scanns are being logged into `logs/malware.log`

This will not prevent targeted malwares of course, but should be enough for bots and script kiddies.