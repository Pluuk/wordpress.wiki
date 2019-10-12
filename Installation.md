1. Keep track of the files that are already inside the folder
2. Perform these commands to fetch the repo:
```
git init
git remote add origin PATH/TO/REPO
git fetch
git checkout -t origin/master
```
3. Perform this command to remove this repository from the remotes: `git remote remove origin`
4. Add the files noted in 1. to your .gitignore
5. Perform a `composer install`
6. Install WordPress via the url `[base]/wp/wp-admin/install.php` (only installing the database and fetching the language files, can also be done manually)