For those who are pulling a fresh code base on a new system using 
 > go get -u github.com/odeke-em/drive/cmd/drive

You may encounter error reported in the following issues. 
* **#824 [boltdb](https://github.com/boltdb/bolt) panics with `above high water mark` on drive pull**  
* **#828, #844 panic: invalid page type: X: X** 
* **#839 Pull fails with status 404**

These can simply be solved by forcing the version of [boltdb](https://github.com/boltdb/bolt) that is used. 

> $ cd $GOPATH/src/github.com/boltdb/bolt && git reset --hard 852d3024fa8d89dcc9a715bab6f4dcd7d59577dd  
> $ drive-gen

Then doing a new fresh drive init to pull the google drive account that you are interested in. 

> $ cd ~/Documents;   
> $ mkdir new_drive_dir;  
> $ cd new_drive_dir  
> $ drive init  

Please use whichever paths make sense for your setup instead of "~/Documents" and "new_dirve_dir"
Paste the url into web browser, copy initialisation token back into prompt. 

A drive pull now will correctly initialize the path correctly
> $ drive pull  
