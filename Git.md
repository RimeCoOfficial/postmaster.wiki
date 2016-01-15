[git update-index](http://www.kernel.org/pub/software/scm/git/docs/git-update-index.html) should do what you want

This will tell git you want to start ignoring the changes to the file
```shell
cd Sites/postmaster
git update-index --assume-unchanged opsworks/*
```

When you want to start keeping track again
```shell
git update-index --no-assume-unchanged path/to/file
```

[Github Documentation: update-index](https://help.github.com/articles/ignoring-files)