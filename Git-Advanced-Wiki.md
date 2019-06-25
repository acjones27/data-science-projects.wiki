Table of Contents
- [Best Practices](https://github.com/socialpoint/sp-analytics-game-analytics/wiki/Git-%22Advanced%22#best-practices)
  - [Commits](https://github.com/socialpoint/sp-analytics-game-analytics/wiki/Git-%22Advanced%22#commits)
    - [Exercise - Commitment issues](https://github.com/socialpoint/sp-analytics-game-analytics/wiki/Git-%22Advanced%22#exercise---commitment-issues)
  - [Branches and pull requests (PRs)](https://github.com/socialpoint/sp-analytics-game-analytics/wiki/Git-%22Advanced%22#branches-and-pull-requests-prs)
    - [Exercise - Safety first](https://github.com/socialpoint/sp-analytics-game-analytics/wiki/Git-%22Advanced%22#exercise---safety-first)
  - [Code review](https://github.com/socialpoint/sp-analytics-game-analytics/wiki/Git-%22Advanced%22#code-review)
    - [Exercise: Your colleague needs your help](https://github.com/socialpoint/sp-analytics-game-analytics/wiki/Git-%22Advanced%22#exercise-your-colleague-needs-your-help)
  - [Gitignore](https://github.com/socialpoint/sp-analytics-game-analytics/wiki/Git-%22Advanced%22#gitignore)
  - [README.md](https://github.com/socialpoint/sp-analytics-game-analytics/wiki/Git-%22Advanced%22#readmemd)
- [Common issues](https://github.com/socialpoint/sp-analytics-game-analytics/wiki/Git-%22Advanced%22#common-issues)
  - [Merge Conflicts](https://github.com/socialpoint/sp-analytics-game-analytics/wiki/Git-%22Advanced%22#merge-conflicts)
    - [Exercise - Conflict resolution](https://github.com/socialpoint/sp-analytics-game-analytics/wiki/Git-%22Advanced%22#exercise---conflict-resolution)
  - [Purge Sensitive Data](https://github.com/socialpoint/sp-analytics-game-analytics/wiki/Git-%22Advanced%22#purge-sensitive-data)
    - [Exercise: The Purge I](https://github.com/socialpoint/sp-analytics-game-analytics/wiki/Git-%22Advanced%22#exercise-the-purge-i)
  - [Purge Large Files](https://github.com/socialpoint/sp-analytics-game-analytics/wiki/Git-%22Advanced%22#purge-large-files)
    - [Exercise: The Purge II: Purge Harder
](https://github.com/socialpoint/sp-analytics-game-analytics/wiki/Git-%22Advanced%22#exercise-the-purge-ii-purge-harder)
- [Dangerous Things](https://github.com/socialpoint/sp-analytics-game-analytics/wiki/Git-%22Advanced%22#dangerous-things)
  - [Force push](https://github.com/socialpoint/sp-analytics-game-analytics/wiki/Git-%22Advanced%22#force-push)
  - [Hard reset](https://github.com/socialpoint/sp-analytics-game-analytics/wiki/Git-%22Advanced%22#hard-reset)
  - [Force delete branch](https://github.com/socialpoint/sp-analytics-game-analytics/wiki/Git-%22Advanced%22#force-delete-branch)
  - [Rollback](https://github.com/socialpoint/sp-analytics-game-analytics/wiki/Git-%22Advanced%22#rollback)
    - [Dangerous Exercise: Mistake? What mistake?](https://github.com/socialpoint/sp-analytics-game-analytics/wiki/Git-%22Advanced%22#dangerous-exercise-mistake-what-mistake)
- [Cool Stuff](https://github.com/socialpoint/sp-analytics-game-analytics/wiki/Git-%22Advanced%22#cool-stuff)
  - [Git Stash](https://github.com/socialpoint/sp-analytics-game-analytics/wiki/Git-%22Advanced%22#git-stash)
  - [Branch Highlighting](https://github.com/socialpoint/sp-analytics-game-analytics/wiki/Git-%22Advanced%22#branch-highlighting)
  - [Command line autocomplete](https://github.com/socialpoint/sp-analytics-game-analytics/wiki/Git-%22Advanced%22#command-line-autocomplete)

# Best Practices

## Commits
Commit often because it’s easier to rollback small changes than big ones. Also, commit messages should be descriptive; They should allow you to know what you changed in case you want to revert/rollback or find issues.

### Exercise - Commitment issues

- Move to a branch (you'll need it in the following exercises) e.g. `git checkout -b anna_commit_practice`

- Move to the folder with your name e.g. `cd trainings/git_training/anna` 

- Add a file called commit_example.txt with some text (keep it clean, please) e.g. `echo 'I am awesome' > commit_example.txt`

- Add the file `git add .` or `git add commit_example.txt`

- Commit the file with a clear commit message that explains what you did e.g. `git commit -m "Adding my awesome commit practice file

## Branches and pull requests (PRs)
Working from branches is much safer than working from master. It allows you to safely make changes, see diffs with master and other branches, get code review, and have multiple people working in the same repo without conflicts/errors/overlap. It's super easy to do. 

Before we start the example, let's take a minute to make sure we really understand how we made the branch before.

To make a new branch and move to that branch immediately:
```
git checkout -b anna_feature_name
```
This creates a branch ("-b") and moves to ("checkout") this branch immediately. 

To create a branch but stay in your current location:
```
git branch anna_feature_name
```

To switch to a branch:
```
git checkout anna_feature_name
```

Remember to give your branches names that you’ll remember later. If you switch branches a lot, it will help not to forget which branch has which changes/features.

To see which branches you've created locally
```
git branch
```

To delete a branch safely (note: you can't do this from the branch so you might need to move to master first)
```
git branch -d anna_feature_name
```

And finally, to merge a branch to the remote repo (which we'll do in a moment)
```
git push origin anna_feature_name
```

### Exercise - Safety first

- Make sure you're working in your new branch. Check all your branches with `git branch` (the one with the asterisk is your current branch). 

- Push your branch to the remote repository `git push origin anna_commit_practice`. Now everyone has access, it's not just stored locally, which is great if your laptop is broken/stolen/at home

Once you've pushed your branch, go to the github [repo](https://github.com/socialpoint/sp-analytics-game-analytics), review your changes, add a proper description, and open the pull request. You can then add reviewers if you want and/or merge (don't do anything yet, we'll do it in the next section).

Side note: When working with branches, be sure to tidy up! When you've merged, delete the branch remotely and locally (you can always make a new one).

## Code review

Really someone should review your work before merging. Be sure to add clear commit messages, a clear definition of what is in a PR, notes of things you would like to refactor/improve if you have time, etc. Remember, if you're reviewing someone's code, they probably spent a lot of time working on it so be nice and give constructive feedback. At least tag people that you think might be interested in your PR, even if you don't want to wait for them to merge it.

### Exercise: Your colleague needs your help

- Tag some as a reviewer
- If someone has tagged you, take a look at their code and add review. Ask yourself:
  - Do I know what they're trying to do here?
  - Is it clear from their PR what I have to review? 
  - Is there something they could improve? 
- If you're satisfied with the PR, give them a comment with a thumbs up or something saying they can merge (normally the person who opened the PR should merge, because maybe they want to give it one last check)
- As the owner of the branch, once you get feedback, merge the PR 
- Delete the branch remotely (don't worry about locally for now)

You can see your merged PRs, the comments that were left, the diff etc in the remote repo.

## Gitignore
If you're making a new repo or managing one, you should have a .gitignore file in your repo. It's a single text file with a list of all the files or file extensions that you really don’t want to push e.g. *.csv, *.RData, *.RHistory, *.yml (usually used for storing sensitive data)

## README.md

Every project should have a readme file explaining to others what it’s for and how to use it. Ideally, each folder in a project should also have a readme e.g. "This folder contains all code for the A/B testing script. To run, open ui.R and select Run App to launch". It can be used as documentation or contain a link to external documentation like confluence, it can be used to provide usage notes if it's an app or script, it can be used to tell new users if the repo is deprecated, etc.

# Common issues
## Merge Conflicts
Merge conflicts happen when your local changes and master have diverged, e.g. multiple users editing the same piece of code, or if your branch is out of date with master and the file has changed or moved while you've been working on it. You'll be unable to merge unless you deal with these conflicts or decide to revert your changes.

To simply take the remote version of a file with a conflict, run:
```
git fetch
git checkout origin/master -- path/to/file
```

However, you usually want some combination of your local file and the remote file, or to decide which things you want to keep and which things you want to throw away. In which case, you need to resolve the conflict.

### Exercise - Conflict resolution

Make a branch e.g
```
cd ~/sp-analytics-game-analytics
git checkout -b anna_git_training
```

Move into your folder e.g.
```
cd trainings/git_training/anna
open test.sql 
```
OR, if you're familiar with vim:
```
vim test.sql
```

Change [Insert Name] to your name e.g. Anna Jones, save the file and check what changed
```
git status
git diff
```

Now, stage your changes (the '.' character here means all but we could also specify a specific filename)
```
git add .
```

Commit your staged changes and push your local branch to the remote repo
```
git commit -m "Anna update name in test.sql file"
git push origin anna_testing_git
```

Go the git repo [link](https://github.com/socialpoint/sp-analytics-game-analytics), go to Pull Requests, New Pull Request, find your branch name and click Create Pull Request. You can now see the diff (BUT DON'T MERGE YET).

Now we're going to make a conflict by editing the exact same part of the code on master
```
git checkout master
open test.sql
```

Change [Insert Name] to your initials e.g. AJ and save the file. Add, commit and push directly to master this time.
```
git add .
git commit -m "change name to initials"
git push origin master
```

Now, go to the branch with your changes and pull from master
```
git checkout anna_testing_git
git pull origin master
```

Hopefully you see a message about resolving a conflict. If so, Hooray! You've successfully made a merge conflict (said no-one ever).

If you check your PR, you should also be able to see that now you can't merge because you have a conflict. You have two options since we opened a PR before the conflict.

- Either deal with merge conflict locally i.e. through the terminal/text editor, or 
- If you already opened a PR, you can deal with it on git

Be careful not to do both or you could end up with another conflict that you might have to resolve.

We should see the merge conflict on git or if we open the file. The ======= line divides the content into the changes we have in the branch we're currently working on (between <<<<<<< HEAD and =======) and the remote changes (from ======= to >>>>>>).


Wherever you see the word HEAD with a bunch of >>>>>>, that's a conflict. You have to simply change that chunk of text and save the file. Note, you don't have to choose either of these changes, you can simply delete the lines altogether or you can put something else there, but you can't leave the conflict. Let's see a basic example.

Before: 
```
<<<<<<< HEAD
Anna Jones
=======
AJ
>>>>>>> 9823n28gf7s6fv4
```

After: 
```
I am Batman.
```

## Purge Sensitive Data
Sometimes, we accidentally merge sensitive data. This could be our NIE, personal email address, bank details, usernames and passwords. Sometimes it's just one file and other times we realise that we've done it in multiple files across the repo *facepalm*. The first exercise will show how to replace a list of sensitive pieces of information, and the second will teach how to delete a single file. 

The reason this is so hard and not just a matter of deleting the file, is because of git history. Even if you delete the file, if you check the git commit history you'll still see the file with your password. Instead, we need to purge.

### Exercise: The Purge I

The package we're going to use is called BFG. First you'll need to install it.

If you haven't got the package manager homebrew installed yet, do that:
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Then install BFG
```
brew install bfg
```

In this exercise, we're going to replacing passwords with **REMOVED**. First, let's add some sensitive data.

```
cd sp-analytics-game-analytics/trainings/git_training/anna
git checkout origin master
touch sensitive_data.txt
open sensitive_data.txt
```
Add something like password123 and save the file
```
git add .
git commit -m "Anna adding sensitive data"
git push origin master
```

You can see in the git commit history that your file is there with the sensitive data. Now let's purge!

Make a text file (outside of the repo, obviously) with a list of the passwords you want to replace, in this case password123
 
```
cd ~
touch my_passwords.txt
open my_passwords.txt
```
Add a new line for each password you want to remove. Now we will replace all these passwords and force the changes to remote.

NOTE: We're using git push force here so make sure your local master is the same as remote, otherwise it'll force everything. If in doubt, make another clone of the repo and work from there.


```
cd ~
bfg --replace-text my_passwords.txt sp-analytics-game-analytics --no-blob-protection
cd sp-analytics-game-analytics
git reflog expire --expire=now --all && git gc --prune=now --aggressive
git push --force origin master
```
Now we can see in github that even in our commit history, our passwords are hidden. If we just want to delete the file directly, since we know it contains only sensitive data:
 
```
cd sp-analytics-game-analytics
bfg --delete-files sensitive_data.txt --no-blob-protection
git reflog expire --expire=now --all && git gc --prune=now --aggressive
git push --force origin master
```

## Purge Large Files

Another major issue is when we commit and try to merge a large file. Github doesn't accept files over 100MB and will warn about files over 50MB. If we want to purge them, we can also use BFG. 

### Exercise: The Purge II: Purge Harder

First let's put a large file in the repo.

```
cd sp-analytics-game-analytics/trainings/git_training/anna
cp ~/Downloads/large_file_name .
```

Let's commit that file and try to push it.

```
git checkout master
git add .
git commit -m "adding large file"
git push origin master
```

Hopefully you got an error. Now even if you remove the file, you'll be unable to push as the large file is committed in your history. If this was the last commit you did, you can rollback. But if you've done other commits since then it's not so easy. First remove the file.

```
rm large_file_name
git add .
git commit -m "removing large file"
```

Sometimes we need to repack the repo so let's do that
```
cd sp-analytics-game-analytics
git repack
```

From outside the repo, run BFG. In this case we're saying "remove all files bigger than 50M" but you can change it to whatever size you need.

```
cd ~ 
bfg -b 50M sp-analytics-game-analytics
cd sp-analytics-game-analytics
git reflog expire --expire=now --all && git gc --prune=now --aggressive
git push --force origin master
```

If you check the history, you should find the commit is there but the file is replaced by a string of characters

# Dangerous Things

## Force push
```
git push --force
```
Only to be used if you own the repo. Potentially damaging 

## Hard reset
```
git fetch origin
git reset --hard
```
This will throw away all your changes and you won't be able to recover them (like putting them in the bin and emptying it). Be sure you really want to do it and maybe make a backup branch first if you're not 100% sure

Side note: You might be wondering what's the difference between `git fetch` and `git pull`. Put simply, `git pull` does a `git fetch` followed by a `git merge`. Before you reset, you should update with the remote repository to make sure you're reseting to an up-to-date version of the remote repo. If you do a `git pull` before a `git reset` you'll have to deal with the merge unnecessarily.

This is the simplest diagram I could find to explain the difference from this Stack Overflow [discussion](https://stackoverflow.com/questions/292357/what-is-the-difference-between-git-pull-and-git-fetch). It's missing some parts but it suits the purpose:

![Git pull vs Git fetch](https://i.stack.imgur.com/nWYnQ.png)

## Force delete branch
```
branch -D
```
The safe way to delete branches is with branch -d as this will warn you if you have unmerged changes. However, if you're sure you want to destroy the branch and everything in it, you should use -D.

## Rollback
This is listed under dangerous things because you really need to be careful not to lose information. But sometimes we want to completely rollback changes we made. One way to do this is to purge the information as "sensitive information" like a password, etc, as we did above. Right now, we just want to roll back and pretend like nothing happened. 

### Dangerous Exercise: Mistake? What mistake?

Before you rollback, make a branch with a copy of master as a backup. Also, sometimes you don't want to lose your changes, you just want to uncommit them and maybe make a PR later, so having this backup branch can help.

Make a backup
```
git branch anna_backup_master_20190621
``` 

Either: Rollback 1 commit at a time
```
git fetch origin
git reset HEAD^ --hard
```
OR, Rollback to previous commit ID (this can be copied from the commits section of the repo in github.com or by reviewing git log)
```
git fetch origin
git reset --hard 07a898123982acb4876dd7b4648270a62a524800
```

Force push this change to origin/master (be careful here and don't do this if you're really not sure what you're doing)
```
git push --force
```
	
# Cool Stuff

## Git Stash

### Exercise - Stash! Huh! What is it good for? 

There's actually no exercise here, I just thought of a catchy name and wanted to put it. 

So, for some reason I've been afraid to use git stash. But now that I know what it is, I can tell you that it belongs in the "Cool Stuff" section.

Git stash is useful when you're working on a branch, you've half-started something (or half-finished depending on your outlook), and you need to switch branches. Maybe someone interrupted you and wants an urgent fix for something else (I'm looking at you, Ricard), but you don't want to half commit your changes because they're not ready. Git stash to the rescue!

FYI: I'm taking these examples from [here](https://git-scm.com/book/en/v1/Git-Tools-Stashing) in case you want to see in more detail. 

Imagine you're in the middle of working and you have one staged change that hasn't been committed and one change that hasn't been added 

![Git status](https://github.com/socialpoint/sp-analytics-game-analytics/blob/master/trainings/git_training/ext/images/git_stash_status.png)

Now you want to switch branches without committing so instead you can run `git stash`

![Git stash](https://github.com/socialpoint/sp-analytics-game-analytics/blob/master/trainings/git_training/ext/images/git_stash_stash.png)

If you check git status again you'll see nothing to commit. To see your stashes run `git stash list`

![Git stash list](https://github.com/socialpoint/sp-analytics-game-analytics/blob/master/trainings/git_training/ext/images/git_stash_list.png)

Here we see that 3 stashes were done. You can reapply any of them either by name e.g. `git stash apply stash@{2}` or, if you just want the latest stash, then using

```git stash apply``` 

Using this command, we just apply the changes back to the branch we're working on, but not in the state that they were in (staged/unstaged). For that, you can run `git stash apply --index`

![Git stash apply](https://github.com/socialpoint/sp-analytics-game-analytics/blob/master/trainings/git_training/ext/images/git_stash_apply.png)

Even after we apply a stash, the stash still exists. One option is to simply drop the stash if we know we're don with it using `git stash drop`. 

The other option is to apply and drop the stash in one go using `git stash pop`.

If for some odd reason, you want to apply stashed changes, do more work and then unapply the stashed changes (I really can't imagine that scenario but it's cool that it can be done), then you can apply the stash in reverse! This assumes you didn't delete or pop it of course. 

```
git stash show -p stash@{0} | git apply -R
```

If it's been a while since you stashed the changes, you might have a problem reapplying it to the same branch. You might get merge conflicts and struggle to resolve them, or you just might want to remember exactly what the changes were and choose whether to reapply them. For that, you can make a branch with the stashed changes and work as you normally would.

``` 
git stash branch testchanges
```

This creates the branch called testchanges, checks out the commit you were on when you first stashed your work, applies the stashed changes, and then drops the stash if there were no issues. How cool is that?! 

## Branch Highlighting

If you're using the terminal a lot, you will want to add this snipped to your bash_profile. It will highlight and tell you the branch name so you know where you're working from.
	
```
open ~/.bash_profile
```

Paste the following snippet

```
# Git branch in prompt.
parse_git_branch() {
    git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/ (\1)/'
}
export PS1="\u@\h \W\[\033[32m\]\$(parse_git_branch)\[\033[00m\] $ "
```

Save the file and run source to update the profile
```
source ~/.bash_profile
```

## Command line autocomplete

Wish you had tab-completion for git commands? Wish no more!

* Download this [file](https://raw.githubusercontent.com/git/git/master/contrib/completion/git-completion.bash) to your home directory
* run `source ~/git-completion.bash` in the folder where you downloaded it

You now have autocomplete for git commands. So now when you start typing `git` and press tab twice you'll get all the possible commands. If you type `git checkout` and press tab, you'll get a list of all the branches you can checkout. 

In order to make it run in all terminal sessions, you'll need to add `source ~/git-completion.bash` to your ~/.bash_profile