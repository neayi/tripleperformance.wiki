Si la mise à jour de piwigo ne se fait pas à cause d'un problème de droit, il faut changer l'owner du dossier /app/www/public dans le container : 

`chown -R abc:abc /app/www/public`