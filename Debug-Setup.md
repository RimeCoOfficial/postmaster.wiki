## Create folders
```sh
sudo -i
cd /tmp/
mkdir -m 0777 aws-cache
mkdir -m 0777 ci
mkdir -m 0777 ci/upload

ls -a -l
# drwxrwxrwx   2 root     wheel      68 Nov 19 23:43 aws-cache
# drwxrwxrwx   3 root     wheel     102 Nov 19 23:45 ci
```

## MySQL
```sh
sudo nano /usr/local/opt/mysql/my.cnf
```

insert the following lines
```
default_time_zone='+00:00'
innodb_autoinc_lock_mode=0
```

restart
```sh
mysql.server restart
```

https://gist.github.com/suvozit/6dda7971e240f0a3f282#test

# Git
[git update-index](http://www.kernel.org/pub/software/scm/git/docs/git-update-index.html) should do what you want

This will tell git you want to start ignoring the changes to the file
```shell
cd Sites/postmaster
cp install/pre-commit.sh .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit
```

When you want to start keeping track again uncomment
```shell
git update-index --no-assume-unchanged opsworks/*
```

[Github Documentation: update-index](https://help.github.com/articles/ignoring-files)