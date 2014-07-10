To create a new branch and push it to the Github repo:

```sh
# from master
git checkout -b my-awesome-feature
# do work, commit
git push -u origin my-awesome-feature
```

To deploy to staging using this branch:

```sh
invoke deploy.staging.<full|quick> --branch=my-awesome-feature
```

Once you set a branch, it will stay on that branch until you change it again (you don't need to specify --branch=...).

To delete a remote branch:

```sh
git push origin :my-awesome-feature
```
