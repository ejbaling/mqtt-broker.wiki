References:
* https://docs.emqx.com/en/emqx/latest/deploy/install-docker-ce.html

## docker-compose Install
```
sudo curl -L https://github.com/docker/compose/releases/download/1.22.0/docker-compose-$(uname -s)-$(uname -m) -o /usr/local/bin/docker-compose
```
Fix permissions after download:
```
sudo chmod +x /usr/local/bin/docker-compose
```

NOTE: to get the latest version (thanks @spodnet):
```
sudo curl -L https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m) -o /usr/local/bin/docker-compose
```

## How to run docker compose in Amazon Linux 2
```
sudo `which docker-compose` up -d
sudo  `which docker-compose` down
```

## Persist Data
```
mkdir /emqx_data /emqx_log
chmod -R 777 emqx_data/ emqx_log/
```
