## Loki integration

As an additional security measure you might want to scan uploaded files for malware.

Uploader will use [Loki-daemonized](https://github.com/c0m4r/Loki-daemonized) if present, which is a fork of [Loki - Simple IOC and YARA Scanner](https://github.com/Neo23x0/Loki), able to work as a daemon and accept single file scans in a server/client manner.

This will however extend the file upload time, especially for bigger files, apart from the fact that such scanning may be considered as an overkill.

### Disclaimer

This solution is experimental and may in itself introduce DoS vulnerability on higher load. Also, daemonized version of Loki isn't as reliable and you have to make sure that it works as expected.

### Requirements

* PHP module: `sockets`
* Python3 + pip3
* Temporary upload directory (upload_tmp_dir, usually /tmp) must be shared between PHP and Loki
* Loki scan enabled in config.php (`"loki" => true`)

### Recommendations

* Significant hardware resources for higher amounts of uploaded files
* Rate limiting / DoS prevention
* [Strict nginx configuration](https://github.com/c0m4r/up/blob/main/.docker/nginx/conf.d/default.conf)

### Installation

```bash
git clone https://github.com/c0m4r/Loki-daemonized
cd Loki-daemonized
python3 -m venv .
. bin/activate
pip3 install -r requirements.txt
./loki-upgrader.py --sigsonly --nolog
python3 loki.py -s 20000 -d --noindicator --csv --nolog --force --intense &> /dev/null &
echo "waiting 10 seconds for the Loki daemon to initialize..." && sleep 10
python3 loki_client.py /tmp # just to test, should print SYSTEM SEEMS TO BE CLEAN
deactivate
```

### Docker

In this setup it's important to share /tmp between php-fpm and loki containers so Loki could scan files temporarily saved by PHP.

You also have to change $config->loki_host to "loki", which points to the container name, resolved inside docker.

```
git clone https://github.com/c0m4r/up.git
cd up
git clone https://github.com/c0m4r/Loki-daemonized
mv .docker/docker-compose-with-loki.yml docker-compose.yml
chown 82:82 i logs -R
docker compose up -d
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
    build: Loki-daemonized/
    volumes:
      - /tmp:/tmp
    expose:
      - "1337"
```

### Additional yara rules

Because we want to protect against webshells it's a good idea to supplement the rules with additional ones. I found [php-malware-finder](https://github.com/jvoisin/php-malware-finder/tree/master) rules working quite well. They work a bit excessive while scanning php files, but because we want to block any php webshells mimicing image files, this could turned out to be an advantage.

```
cd Loki-daemonized
wget https://raw.githubusercontent.com/jvoisin/php-malware-finder/master/data/php.yar -O signature-base/yara/php-malware-finder.yar
sed -i 's/include "whitelist.yar"//g;' signature-base/yara/php-malware-finder.yar
sed -i 's/ and not IsWhitelisted//g;' signature-base/yara/php-malware-finder.yar
```

### How it works

Loki scan will be invoked before the file is about to be saved.

![image](https://github.com/c0m4r/up/assets/6292788/172e1a30-72f0-42ca-9512-f2930e3c235e)

If Loki detects anything suspicious, the file will not be saved and an error message will appear:

![image](https://github.com/c0m4r/up/assets/6292788/df3ba0ad-fe1e-441d-b0b4-3350836c5c22)

Detected malware scanns are being logged into `logs/malware.log`

This will not prevent targeted malwares of course, but should be enough for bots and script kiddies.