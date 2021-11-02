Pour les problèmes de type : `FORBIDDEN index read-only / allow delete (api)`

* Relancer `html/maintenance/setupElasticSearch.sh`
* Si erreur, vérifier l'espace disque disponible.

## Accéder à elasticVue
* Prod : https://elasticvue.tripleperformance.fr/
* Utiliser comme url de connexion : https://elastic:xxxxxxxx@elasticsearch.tripleperformance.fr (mot de passe dans le fichier `.env` --> `ELASTICSEARCH_SERVER`)
* Une fois dans ElasticVue, aller dans Utilities --> Set all indices to writable

