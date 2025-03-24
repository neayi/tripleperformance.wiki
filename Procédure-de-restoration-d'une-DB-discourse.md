* Copier la DB dans /var/discourse/shared/standalone/backups/default (attention, il ne s'agit pas du dossier courant de discourse)
* Lancer la restoration à partir de l'interface
* Désactiver la connexion DiscourseConnect à partir de la ligne de commande : 

```
~/discourse$ ./launcher enter forum
/var/www/discourse# rails c
[1] pry(main)> SiteSetting.enable_discourse_connect = false
[2] pry(main)> SiteSetting.enable_local_logins = true
[3] pry(main)> exit
```

* Faire un reset du mot de passe admin si nécessaire avec `rake admin:create`
* Mettre à jour les préférences (Discourse Connect)
* Vérifier les clés API

## Pour restorer une base de prod en dev : 
Prendre le secret dans le .env dans insights, puis :
```
~/discourse$ ./launcher enter forum
/var/www/discourse# rails c
SiteSetting.discourse_connect_url="https://insights.dev.tripleperformance.fr/fr/neayi/discourse/sso"
SiteSetting.discourse_connect_secret ="xxxxxxxxxxx"
SiteSetting.enable_discourse_connect = true
SiteSetting.enable_local_logins = false
exit
```

Pour utiliser un forum dans une autre langue que le français, préciser le nom du forum : 
```
RAILS_DB=forum_en rake db:migrate
```
