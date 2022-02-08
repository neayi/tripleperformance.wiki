Pour les problèmes de type : `FORBIDDEN index read-only / allow delete (api)`

* Relancer `php wiki.php --prod setupElasticSearch.sh`
* Puis `php wiki.php --prod runJobs.php`

Si erreur, vérifier l'espace disque disponible. Il faudra peut-être supprimer ou reconstruire les index :

## Accéder à elasticVue
* Prod : https://elasticvue.tripleperformance.fr/
* Utiliser comme url de connexion : https://elasticsearch.tripleperformance.fr (identifiant et mot de passe dans le fichier `.env` --> `ELASTICSEARCH_SERVER`)
* Une fois dans ElasticVue, aller dans Utilities --> Set all indices to writable

