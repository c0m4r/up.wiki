## Loki integration

As an additional security measure you might want to scan uploaded files for malware.

Uploader will use [Loki - Simple IOC and YARA Scanner](https://github.com/Neo23x0/Loki) if present.

This will however significantly extend the file upload time, apart from the fact that such scanning may be considered as an overkill.

I have made a [modification](https://github.com/c0m4r/Loki-daemonized) of original Loki code to address this issue.

### Disclaimer

This solution is experimental and may in itself introduce DoS vulnerability on higher load. Also, because the external shell script is used, you must make sure that it cannot be changed otherwise. Your web server configuration should be strict and explicitly allow access only to files required to be served to the client.

### Requirements

* PHP: `shell_exec` enabled
* Python3 + pip3
* Loki must be deployed inside webroot directory
* Additional Loki/scan.sh wrapper script is required

### Recommendations

* Significant hardware resources for higher amounts of uploaded files
* Rate limiting / DoS prevention
* [Strict nginx configuration](https://github.com/c0m4r/up/blob/main/.docker/nginx/conf.d/default.conf)
* Uploader deployed on a separate PHP environment

### Setup with original Loki

```bash
git clone https://github.com/c0m4r/up.git
cd up
git clone https://github.com/Neo23x0/Loki.git
cd Loki
python3 -m venv .
. bin/activate
pip3 install -r requirements.txt
./loki-upgrader.py
deactivate
cat <<EOF > scan.sh
#!/usr/bin/env sh

. bin/activate
python3 loki.py -s 12000 -p \$1 --force --csv --nolog --intense | grep RESULT | grep -v "SYSTEM SEEMS TO BE CLEAN"
deactivate
EOF
sh scan.sh ../css # just to test, should print nothing
```

### Setup with modified Loki (daemonized)

```bash
git clone https://github.com/c0m4r/up.git
cd up
git clone https://github.com/c0m4r/Loki-daemonized Loki
cd Loki
python3 -m venv .
. bin/activate
pip3 install -r requirements.txt
./loki-upgrader.py --sigsonly --nolog
python3 loki.py -s 20000 -d --noprocscan --noindicator --dontwait --intense --csv --nolog --force &> /dev/null &
deactivate
cat <<EOF > scan.sh
#!/usr/bin/env sh

. bin/activate
python3 loki_client.py \$1 | grep RESULT | grep -v "SYSTEM SEEMS TO BE CLEAN"
deactivate
EOF
sh scan.sh ../css # just to test, should print nothing
```

### Docker

In this setup it's important to share /tmp between php-fpm and loki containers so Loki could scan files temporarily saved by PHP.

You also have to change $config->loki_host to "loki", which points to the container name, resolved inside docker.

```
git clone https://github.com/c0m4r/up.git
cd up
git clone https://github.com/c0m4r/Loki-daemonized
mv .docker/docker-compose-with-loki.yml docker-compose.yml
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

Because we want to protect against webshells it's a good idea to supplement the rules with additional ones. I found [php-malware-finder](https://github.com/jvoisin/php-malware-finder/tree/master) rules working quite well.

```
cd Loki
wget https://raw.githubusercontent.com/jvoisin/php-malware-finder/master/data/php.yar -O signature-base/yara/php-malware-finder.yar
sed -i 's/include "whitelist.yar"//g;' signature-base/yara/php-malware-finder.yar
sed -i 's/ and not IsWhitelisted//g;' signature-base/yara/php-malware-finder.yar
```

### How it works

Loki scan will be invoked before the file is about to be saved. Keep in mind that original Loki doesn't allow to scan a single file, so the whole temporary directory will be scanned. This might take a while if there are more files in the same directory. [Daemonized](https://github.com/c0m4r/Loki-daemonized) version of Loki allows to scan single file and has lower overhead.

![image](https://github.com/c0m4r/up/assets/6292788/172e1a30-72f0-42ca-9512-f2930e3c235e)

If Loki finds something the file will not be saved and an error message will appear:

![image](https://github.com/c0m4r/up/assets/6292788/df3ba0ad-fe1e-441d-b0b4-3350836c5c22)

Detected malware scanns are being logged into `logs/malware.log`

This will not prevent targeted malwares of course, but should be enough for bots and script kiddies.