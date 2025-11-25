# Mise à jour

La mise à jour se fait via docker directement : 
```
docker compose -f docker-compose.prod.yml pull piwigo
```
# Problème de droit ?

Si la mise à jour de piwigo ne se fait pas à cause d'un problème de droit, il faut changer l'owner du dossier /app/www/public dans le container : 

`chown -R abc:abc /app/www/public`

# Mise à jour d'un thème

Si après avoir mis à jour piwigo on a l'erreur : 

```
Warning: Undefined array key "square" in /app/www/public/include/derivative_std_params.inc.php on line 126

Fatal error: Uncaught Error: Call to a member function max_width() on null in /config/www/themes/modus/themeconf.inc.php:34 Stack trace: #0 
/app/www/public/include/template.class.php(1187): include() #1 /app/www/public/include/template.class.php(200): Template->load_themeconf() #2 
/app/www/public/include/template.class.php(161): Template->set_theme() #3 /app/www/public/include/functions.inc.php(1101): Template->__construct() #4 
/app/www/public/include/functions.inc.php(1155): redirect_html() #5 /app/www/public/include/common.inc.php(151): redirect() #6 
/app/www/public/index.php(11): include_once('...') #7 {main} thrown in /config/www/themes/modus/themeconf.inc.php on line 34
``` 

Il faut se connecter dans le container et renommer le dossier modus : 

```
mv /config/www/themes/modus /config/www/themes/modus.old
```

Ensuite ajouter le thème à nouveau via l'interface d'administration : 
https://photos.tripleperformance.fr/admin.php?page=themes&tab=new&installstatus=ok&theme_id=modus
