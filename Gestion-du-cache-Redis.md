Pour supprimer le cache de la preprod :

`redis-cli --scan --pattern '*preprod*' | xargs redis-cli unlink`