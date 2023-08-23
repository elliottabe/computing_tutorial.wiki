
# Basic Git commands 
[Link to basic commands](https://confluence.atlassian.com/bitbucketserver/basic-git-commands-776639767.html)

Clone a repository to local computer
```sh
git clone <address_to_repo>  
```

Pull remote branch to local computer
```sh
git pull
```

add files and commit changes to local repo
```sh
git add .
git commit -am "Write_message_here"
```

Push local changes to remote branch
```sh
git push
```

# Useful Git commands 

Force local branch to remote
```sh
git fetch origin
git reset --hard origin/master
```

Clear entire cach of git history
```sh
git rm -r --cached .
```

## Other Useful Information
.gitignore file is used to not keep track of certain types of files. 

See more [here](https://www.atlassian.com/git/glossary)