Welcome to the br_docker wiki!

Setup Dev tools
* install Docker for [Desktop](https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-containers) 
* install MS Code / Linux Windows Subsystem, [wls](https://learn.microsoft.com/en-us/windows/wsl/setup/environment)
** remote dev extension pack
** git for wls

Setup Dev repos
* br_docker
* docker_lab


Setup netoworking
* use pfSense host overrides for split DNS
* use nginx proxy manager for reverse proxy
* use dockhand to manage

Setup work Docker-Compose
* use bitnamilegacy for redmine and wiki
* edit docker-compose to create pg database only
* copy back to temp 
 docker cp redmine20260214.sql redmine-postgresql-1:/tmp
 docker exec -it redmine-postgresql-1 /bin/bash
* setup user
 psql -U postgres -d bitnami_redmine
 ALTER USER bn_redmine WITH SUPERUSER;
 \q
* restore database
 cd /tmp/
 psql -U bn_redmine -d bitnami_redmine -f redmine20260214.sql 
* edit docker-compose to create redmine 
Test redemin - works
Save images..
 docker cp wiki20260220.gzip mediawiki-mediawiki-1:/tmp
 docker exec -it   mediawiki-mediawiki-1 /bin/bash
 gunzip < /tmp/wiki20260220.gzip | maintenance/run importDump --dry-run --uploads
 maintenance/run rebuildrecentchanges.php
 maintenance/run initSiteStats.php 

jupiter
 docker build -t br_jupyter .
 docker run --rm -it -v=jupyter_jupyter_data:/tmp/myvolume -v=.:/tmp/backup  busybox
 tar xzf /tmp/brs_jupyter_data.tar.gz -C /tmp/myvolme

 from decouple import Config, RepositoryEnv
 config = Config(RepositoryEnv('/home/jovyan/work/.env'))

Add pluggins (painful)
* readup on forgo docker pipeline
* follow [this](https://github.com/bitnami/containers/tree/main/bitnami/redmine)


Core

Redmine, Wiki

Support
GIT, Secrets



