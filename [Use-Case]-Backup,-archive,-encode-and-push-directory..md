## Do you use drive to backup your directory? Add your oneliners below! 

### Simple tar.gz on-the-fly backup

```shell
tar czf - . | drive push -piped backup-$(date +"%m-%d-%Y-"%T"").tar.gz
```

### Above, encrypted with openssl aes-256

```shell
tar czf - . | openssl enc -aes-256-cbc -salt | drive push -piped backup-$(date +"%m-%d-%Y-"%T"").tar.gz
```

