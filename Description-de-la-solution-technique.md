# Monitor

## Solution technique

### Applications

Pour les deux applications :
- Le Backend est en Kotlin, basé sur le framework Spring.
- Le Frontend est une simple Single Page Application en React, embarquant OpenLayers pour l'affichage et la gestion des cartes.

On a donc deux Web APIs internes, l'application Web n'étant qu'une simple interface UI comuniquant avec ces deux APIs.

Une bonne partie des éléments UI communs est partagée au sein d'une librairie commune.

### Stockage des données

Nos données internes sont stockées sur 3 bases de données PosgreSQL :
- Une dédiée à MonitorFish.
- Une liée à MonitorEnv, dont une partie des données sont partagées avec MonitorFish.
- Une dédiée aux données géographiques, intégrant PostGIS, partagée entre les deux applications et manipulée via QGiS.

### Flux des données

MonitorFish et MonitorEnv sont connectés à plusieurs Web APIs externes via des pipelines de données :
- Légifrance : données légales et règlementaires.
- FMC??? : positions VMS des navires.
- ??? : positions AIS des navires.
- ??? : journaux de pêche électroniques (départs du port (DEP), déclarations d’activité de pêche et de captures (FAR), fins de pêche (EOF), retours au port (RTP)).
- FAO ?

Ces pipelines de données sont pris en charge par des workers orchestrés par deux instances Prefect, une pour chaque application. Côté MonitorEnv, l'instance Prefect gère aussi certaines données liées à MonitorFish, puisque qu'une partie de la base de données y est commune.

### Suivi des données

Les statistiques, principalement destinées aux acteurs publics, sont aggrégées et consultables via une instance Metabase disponible sur le RIE. Ces statistiques sont alimentées et mises à jour automatiquement par les pipelines Prefect.

Une partie de ces données est également rendue publique sur Data.gouv.fr.