[@odeke says that](https://github.com/odeke-em/drive/issues/846#issuecomment-274036345) `boltdb is present to locally keep a copy of remote metadata information about each file so that it can detect conflicts as well as give it more information when a file changes.`

There are two options, one restores the boltdb libraries and file into a working state.
The second option removes the corrupt / broke boltdb file. 

# Get it working with boltdb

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

> $ cd ~/Documents  
> $ mkdir new_drive_dir 
> $ cd new_drive_dir  
> $ drive init  

Please use whichever paths make sense for your setup instead of "~/Documents" and "new_dirve_dir"
Paste the URL into a web browser, copy initialisation token back into prompt. 

A drive pull now will correctly initialize the path 
> $ drive pull  

# Remove the corrupt boltdb file

As per this issue [844](https://github.com/odeke-em/drive/issues/844)
You can also#  remove your boltdb database file.
cd to your drive directory  
> $ cd ~/Documents  
> $ cd new_drive_dir  
> $ rm .gd/drivedb
