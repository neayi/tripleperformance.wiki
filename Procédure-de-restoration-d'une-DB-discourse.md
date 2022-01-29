* Copier la DB dans /var/discourse/shared/standalone/backups/default (attention, il ne s'agit pas du dossier courant de discourse)
* Lancer la restoration à partir de l'interface
* Désactiver la connexion DiscourseConnect à partir de la ligne de commande : 

```
~/discourse$ ./launcher enter app
/var/www/discourse# rails c
[1] pry(main)> SiteSetting.enable_discourse_connect = false
[2] pry(main)> SiteSetting.enable_local_logins = true
[3] pry(main)> exit
```

* Faire un reset du mot de passe admin si nécessaire avec `rake admin:create`
* Mettre à jour les préférences (Discourse Connect)
* Vérifier les clés API