## Create folders
```sh
sudo -i
cd /tmp/
mkdir -m 0777 aws-cache
mkdir -m 0777 ci
mkdir -m 0777 ci/uploads

ls -a -l
# drwxrwxrwx   2 root     wheel      68 Nov 19 23:43 aws-cache
# drwxrwxrwx   3 root     wheel     102 Nov 19 23:45 ci
```