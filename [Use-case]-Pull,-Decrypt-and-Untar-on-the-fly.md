```shell
$ drive pull --piped encryptedTar | openssl enc -aes-256-cbc -d -kfile passphraseFile.txt -salt | tar xvz
```