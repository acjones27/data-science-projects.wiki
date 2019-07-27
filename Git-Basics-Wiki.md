This was created by me as part of the Git training I did at Social point. It was created as a basic introduction/guide for members of the team who weren't familiar enough with Git to jump directly into the more advanced training.

Table of Contents
- [Getting Started](https://github.com/socialpoint/sp-analytics-game-analytics/wiki/Git-Basics#getting-started)
- [Intro to Command Line](https://github.com/socialpoint/sp-analytics-game-analytics/wiki/Git-Basics#intro-to-command-line)
- [Useful Tips](https://github.com/socialpoint/sp-analytics-game-analytics/wiki/Git-Basics#useful-tips)
- [Useful Websites](https://github.com/socialpoint/sp-analytics-game-analytics/wiki/Git-Basics#useful-websites)

## Getting Started

Before you can begin making changes to a git repository, you first need to create one or clone an existing one.

### Clone an existing repo
```
git clone git@github.com:socialpoint/sp-data-products-apps.git
```

Note: You need a public ssh key on Github to do this. To create one see [here](https://help.github.com/en/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent), to add one to git see [here](https://help.github.com/en/enterprise/2.15/user/articles/adding-a-new-ssh-key-to-your-github-account). Once added, if you're cloning and existing repo from the socialpoint team e.g sp-analytics-game-analytics, you will also need to click "Enable SSO" and "Authorise socialpoint".

## Intro to Command Line
### Adding files i.e. staging your changes

```
git add .
git add my_file_name
```

### Committing your staged changes i.e. tracking the changes you made
```
git commit -m "Merging my file name"
```

### Changing commits/adds

To rollback the previous commit
```
git reset --soft HEAD~ 
```
To rollback multiple commits, just run this many times. Obviously this assumes that you haven't merged yet.

To unstage added files
```
git reset HEAD file-name-to-unstage
``` 

To change the latest commit message
```
git commit --amend
```

### Pushing i.e. merging your changes
```
git push
git push origin master
git push origin my_branch_name
```

### Pulling i.e. retrieving changes from master or another branch (remote or local)
Question? Can I pull between local branches? How?
```
git pull origin master
git pull origin other_branch_name
git checkout --track origin/other_branch_name
```

## Useful Tips
Aside from what I already showed you above, there's loads that you can do with git. Some nice commands are listed below.

To check your git commit history
```
git log
git log --pretty=oneline
```

To see the current unstaged changes in your branch
```
git status
```

To see the diff from master
```
git diff
```

Of course, you can also use a git client for doing all these changes, and sometimes it's particularly useful to checking your changes before staging and merging. Most people use Sourcetree or Github Desktop. I find that knowing how to deal with git through the terminal is more flexible if you want to do these more advanced things. And the basics can be done with the client if you prefer.

## Useful Websites
- Git guide, super easy to follow and a reference for a lot of this wiki [here](https://rogerdudler.github.io/git-guide/)
- Bitbucket guide to branches/conflicts and other basics [here](https://www.atlassian.com/git/tutorials/using-branches/merge-conflicts)
- Github reference guide/notes [here](https://help.github.com/en#dotcom)