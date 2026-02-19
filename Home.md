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
* elevate bn_redmine to superuser
* copy back to temp 
 docker cp redmine20260214.sql br_docker-postgresql-1:/tmp
 docker exec -it br_docker-postgresql-1 /bin/bash
* restore database
 psql -U postgres -d bitnami_redmine
 ALTER USER bn_redmine WITH SUPERUSER;
 cd /tmp/
 psql -U bn_redmine -d bitnami_redmine -f redmine20260214.sql 
* edit docker-compose to create redmine 
Test redemin - works?
Save images..

Add pluggins (painful)
* readup on forgo docker pipeline
* follow [this](https://github.com/bitnami/containers/tree/main/bitnami/redmine)


Core

Redmine, Wiki

Support
GIT, Secrets



