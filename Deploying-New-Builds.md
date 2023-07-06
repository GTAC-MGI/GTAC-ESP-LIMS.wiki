1. get new build (tarball) from bitbucket
2. scp the new tarball to the server
3. ssh in and shut down the running container. do not remove the volume!
4. remove the current washu_gtac folder/or mv it to back up folder just in case...
5. untar the new tarball - `tar -zxvf washu_gtac.tar.gz`
6. go in to the newly created washu_gtac folder
7. `touch l7-esp.log; chmod 777 l7-esp.log`
8. sort-of a docker container 'safe mode' to get in to the container and make changes when you can't get it fully up and running: 
    1. `docker-compose run --entrypoint bash --user root server` 
    2. touch `/opt/l7esp/data/project/l7-application-server-l7-esp.log` and chmod / chown it. 
9. `cp ~/.env .`
10. bring the container back up
    1. for prod: `sudo docker-compose -f docker-compose.prod.yml up --detach`
    2. for sandbox: `docker-compose up --detach`
11. inside the container run `make update` or `make install`
    1. Note: if having trouble installing the 3.2 ESP client, run:
    - `chmod -R 777 client/` then run `make install` again
12. for prod: update / replace supervisord.conf and postgres.conf in the container: `~/data/conf`, then run `l7 update && l7 restart`

---

# Useful Docker commands:

- `docker container ls -a` - get running containers and their IDs
- `touch l7-esp.log`
- `docker-compose logs -f`
- `docker system df`
- `docker image ls`
- `docker image rm <image>`
- `docker system prune -a` - DO NOT USE WITHOUT CONTAINER RUNNING!
- `docker-compose build`  - DO NOT USE WITH CONTAINER RUNNING!
- `docker volume inspect`
- `docker volume ls`
- `docker ps -a -q`
- copying files between server and container - `https://devdocs.io/docker/engine/reference/commandline/cp/index`

