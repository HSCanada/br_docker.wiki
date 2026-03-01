Welcome to the br_docker wiki!
- [Setup OS](#setup-os)

# Setup OS

create vm


# Setup Hardware
## Clone VM
- backup / restore docker-lab-qa -> br-docker-qa
- rename host `/etc/hostname'

## setup networking
- DHCP, assign static ip, assume IP = `192.168.88.41`
- DNS Resolver, setup split dns, assume IP -> Domain = `br-qa.hsa.ca`
- DNS Hosts:  `wiki, hub, web, jhub`
- test above with ping / dig

# Setup Apps

> OPTIONAL - Setup Dev tools (for windows wls)
> - install Docker for [Desktop](https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-containers) 
> - install MS Code / Linux Windows Subsystem, [wls](https://learn.microsoft.com/en-us/windows/wsl/setup/environment)
>     - remote dev extension pack
>     - git for wls

## pull br_docker repo
1. setup srv folder permission
~~~
cd /
sudo chmod 775 /srv/
sudo chown -R root:docker /srv/
~~~
2. setup ssh key, with passphrase `ssh-keygen -t ed25519 -C "trevor@br-qa.hsa.ca"
    - copy key to github `cat ~/.ssh/id_ed25519.pub`
3. pull repo
~~~
cd /srv
git clone git@github.com:HSCanada/docker_lab.git
~~~
4. remove docker-lab (from clone)
~~~
docker stop $(docker ps -q)
docker rm $(docker ps --all -q)
docker image rm $(docker image ls -q)
sudo rm -r  docker_lab
~~~

## setup br_docker
~~~
create network `source /srv/br_docker/init_network.sh`
~~~


### stand up hawser
1. create br_docker environment
    - hawser edge mode
    - generate [token](https://github.com/Finsys/dockhand/issues/96) from dockhand, saving to vw
2. save token and URL to env
```
cd /srv/br_docker/hawser
cat .env 
DOCKHAND_SERVER_URL={url_from_step_1}
HAWSER_TOKEN={token_from_step_1}
```
3. pull image
```
cd /srv/br_docker/hawser
docker compose pull
docker compose up -d
```
4. Confirm hawser shows up on dockhand

### add Proxy Hosts

| Source | Destination | Config  |
| :--- | :--- | :--- |
| http://hub.br-qa.hsa.ca | http://192.168.88.41:3002  |  |
| http://wiki.br-qa.hsa.ca | http://192.168.88.41:8082|  |
| http://jhub.br-qa.hsa.ca | http://192.168.88.41:8888 | websocket=yes |
| http://home.br-qa.hsa.ca | http://192.168.88.41:8085 |  |


### stand up redmine
1. run database `docker compose up postgresql -d`
2. migrate database
~~~
cd /srv/br_docker/stacks/redmine/migrate
docker cp redmine20260214.sql redmine-postgresql-1:/tmp
docker exec -it redmine-postgresql-1 /bin/bash

psql -U postgres -d bitnami_redmine
ALTER USER bn_redmine WITH SUPERUSER;
\q

cd /tmp/
psql -U bn_redmine -d bitnami_redmine -f redmine20260214.sql 
exit
~~~
3. build redmine with addins
~~~
sudo apt install unzip
/srv/br_docker/stacks/redmine/build
mv redmine_agile-1_6_13-light.zip2 redmine_agile-1_6_13-light.zip
mv redmine_checklists-4_0_1-light.zip2 redmine_checklists-4_0_1-light.zip
unzip redmine_agile-1_6_13-light.zip
unzip redmine_checklists-4_0_1-light.zip

docker build -t br_redmine .
cd ..
docker compose up
curl http://hub.br-qa.hsa.ca
~~~


### stand up wiki
1. install 
    - set with below params

> $wgServer = "http://wiki.br-qa.hsa.ca";
> $wgDefaultSkin = "vector";
> wfLoadExtension( 'CategoryTree' );
> wfLoadExtension( 'Nuke' );
> wfLoadExtension( 'PageImages' );
> wfLoadExtension( 'ReplaceText' );
> wfLoadExtension( 'SecureLinkFixer' );
> wfLoadExtension( 'VisualEditor' );
> wfLoadExtension( 'WikiEditor' );
> wfLoadExtension( 'Cite' );

2. load LocalSettings.php
3. migrate pages
~~~
cd /srv/br_docker/stacks/mediawiki/migrate
docker cp wiki20260220.gzip mediawiki-mediawiki-1:/tmp
docker exec -it   mediawiki-mediawiki-1 /bin/bash
gunzip < /tmp/wiki20260220.gzip | maintenance/run importDump --dry-run --uploads
maintenance/run rebuildrecentchanges.php
maintenance/run initSiteStats.php 
exit
~~~
4. fix logo
    - fix logo: set log to image file
    - set Vector 2022 for dark mode
    - fix main by rollback

### stand up jupiter
1. build jupyter
~~~
cd /srv/br_docker/stacks/jupyter/build
docker build -t br_jupyter .
cd ..
docker compose up -d
~~~
2. migrate jupyter
~~~
docker run --rm -it -v=jupyter_jupyter_data:/tmp/myvolume -v=.:/tmp/backup  busybox
tar xzf /tmp/backup/brs_jupyter_data.tar.gz -C /tmp/myvolume
exit
~~~

3. fix ETL notebook

~~~
from decouple import Config, RepositoryEnv
config = Config(RepositoryEnv('/home/jovyan/work/.env'))
~~~

### stand up heimdal
1. load apps
2. fix logos

    
