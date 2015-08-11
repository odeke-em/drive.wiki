Welcome to the drive wiki!

**System pre-requisites for Drive:**
======


   + An installation of Go with version >= 1.3

     To check your go version:

     `$> go version`

   + Your gopath should have been set in your e.g

      Sample set up:

      `vi ~/.bashrc or vi ~/.bash_profile`

      `export GOPATH=~/gopath`

      `export PATH=$GOPATH:$GOPATH/bin:${PATH}`




**Installing drive, the program:**
=======


   $> go get -u github.com/odeke-em/drive/drive-gen && drive-gen


**Initializing a drive:**
=====


  To setup/mount your Google Drive directory to path ~/GDRIVE
  
  ![drive init](https://github.com/odeke-em/wiki_content/blob/master/drive/init.png)


**Env variables:**
=====

   To manage the number of concurrent pulls/pushes in your env make sure to set variable `DRIVE_GOMAXPROCS` e.g:

```shell
$ cat << ! >> ~/.bashrc
> export DRIVE_GOMAXPROCS=8
> !
$ source ~/.bashrc
```