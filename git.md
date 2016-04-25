```js
git push -u origin Migrating-2      # Set remote tracking sync between local and repo
git tag -a v3.0.1 -m 'First version release with version number'
git push –follow-tags
```


* Compare a file from two different branch
````js
git diff master AllLocalChanges -- api/lib/middlewares/authorize.js
````

* Checkout a file from another branch into the current branch
````js
git checkout master               # first get back to master
git checkout experiment -- app.js # then copy the version of app.js 
                                  # from branch "experiment"
````

* To squash several commits into one

Use the following steps: [http://makandracards.com/makandra/527-squash-several-git-commits-into-a-single-commit]

* Creating a local git service and repo for dev on different host
https://git-scm.com/book/it/v2/Git-on-the-Server-Setting-Up-the-Server