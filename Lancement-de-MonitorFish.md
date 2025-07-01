Suite à un reboot de la VM, il faut relancer les différents services dockers.

## 1. L'application monitorFish

> Normalement, les services dockers se lancent tout seul suite à un reboot:

```
> eig-monitorfish:~# docker ps
CONTAINER ID   IMAGE                                                                                   COMMAND                  CREATED          STATUS                  PORTS                                                                              NAMES
94a1b10bff1c   docker.pkg.github.com/mtes-mct/monitorfish/monitorfish-app:vXXX                         "/home/monitorfish/e…"   16 hours ago     Up 16 hours (healthy)   0.0.0.0:5000-5001->5000-5001/tcp, 0.0.0.0:8000->8000/tcp, 0.0.0.0:8880->8880/tcp   monitorfish_backend
9c7656c89763   kartoza/geoserver:2.18.0                                                                "/bin/sh /scripts/en…"   2 months ago     Up 17 hours (healthy)   8443/tcp, 0.0.0.0:8001->8080/tcp                                                   monitorfish_geoserver
5d411e2535dc   nexus.dsi.damgm.i2:5000/portainer/agent:2.17.0                                          "./agent"                5 months ago     Up 17 hours             0.0.0.0:9001->9001/tcp                                                             portainer_agent
30de34ec8a10   ghcr.io/mtes-mct/monitorfish/monitorfish-database:bookworm-pg16-ts2.14.2-postgis3.4.2   "docker-entrypoint.s…"   6 months ago     Up 17 hours             0.0.0.0:5432->5432/tcp

```

Si ce n'est pas le cas :

1. Se connecter en tant que `dp_monit` : `su - dp_monit`
2. Charger le fichier de configuration: `source ~/.monitorfish`
3. Aller dans le repo git `cd /home/dp_monit/monitorfish`
4. Démarrer l'application: `make restart-remote-app`


## 2. Le service `geoserver`:

De même, vérifier si le service `geoserver` est lancé avec `docker ps`.

Si ce n'est pas le cas :
1. `cd /home/dp_monit/monitorfish/infra/remote`
2. `docker compose up -d geoserver`