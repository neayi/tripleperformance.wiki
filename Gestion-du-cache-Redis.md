## Pour supprimer le cache de la preprod

Se connecter en bash sur le container redis, puis exécuter :

```
redis-cli --scan --pattern '*preprod*' > ~/keys.txt
redis-cli --scan --pattern '*_de:*' > ~/keys.txt
cat ~/keys.txt | while read rediskey; do echo "Deleting $rediskey" && redis-cli unlink $rediskey; done
```
