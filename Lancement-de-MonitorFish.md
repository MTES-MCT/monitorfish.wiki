Suite à un reboot de la VM, il faut relancer les différents services dockers.

## 1. L'application monitorFish
1. Se connecter en tant que `dp_monit` : `su - dp_monit`
2. Charger le fichier de configuration: `source ~/.monitorfish`
3. Aller dans le repo git `cd /home/dp_monit/monitorfish`
4. Démarrer l'application: `make restart-remote-app`


## 2. Le service `geoserver`:
1. `cd /home/dp_monit/monitorfish/infra/remote`
2. `docker compose up -d geoserver`