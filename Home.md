Welcome to the nodejs-skill-template-1 wiki!


docker run --cap-add=NET_ADMIN --name=le -v C:/data/docker/le:/config -e EMAIL="name@domain.xy" -e URL="fqdn.domain.xy" -p 443:443 -e TZ="Europe/Berlin" linuxserver/letsencrypt

netsh http add sslcert ipport=0.0.0.0:443 certhash=Fingerabdruck appid={b06917a6-f6d6-4f06-97a5-66483765c2d4}

netsh http add urlacl url=https://domain.xy:433/ user=jeder
