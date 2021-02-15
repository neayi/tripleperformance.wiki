## Pour supprimer le cache de la preprod

Se connecter en bash sur le container redis, puis exécuter :

`redis-cli --scan --pattern '*preprod*' | xargs redis-cli unlink`