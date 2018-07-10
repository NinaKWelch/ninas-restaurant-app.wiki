# Setting Up

To use [Git](https://git-scm.com/book/en/v1/Getting-Started-Installing-Git), you need to have it installed on your computer. You can check if you have Git installed by running `git --version` on command line terminal.

Easiest way to install Git on Mac is to use Homebrew command `brew install git` (You need to have [Homebrew](https://formulae.brew.sh/formula/git) installed).

```
My-Mac:~ user$ brew install git
```

## Introduce yourself

It is a good idea to introduce yourself to Git with your name and public email address before doing any operation. The easiest way to do so is:

```
My-Mac:~ user$ git config --global user.name "Your Name Comes Here"
My-Mac:~ user$ git config --global user.email you@yourdomain.example.com
```

# Git Workflow

Your local repository consists of three "trees" maintained by git. 
- `Working Directory` which holds the actual files
- `Index` which acts as a staging area 
- `HEAD` which points to the last commit you've made

![](http://res.cloudinary.com/ninaw/image/upload/v1531221135/git_workflow_q8j3cs.png)

## Useful Commands

To get a list of useful commands, run `git` on command line terminal.

```
My-Mac:~ user$ git
...
These are common Git commands used in various situations:

start a working area (see also: git help tutorial)
   clone      Clone a repository into a new directory
   init       Create an empty Git repository or reinitialize an existing one

work on the current change (see also: git help everyday)
   add        Add file contents to the index
   mv         Move or rename a file, a directory, or a symlink
   reset      Reset current HEAD to the specified state
   rm         Remove files from the working tree and from the index

examine the history and state (see also: git help revisions)
   bisect     Use binary search to find the commit that introduced a bug
   grep       Print lines matching a pattern
   log        Show commit logs
   show       Show various types of objects
   status     Show the working tree status

grow, mark and tweak your common history
   branch     List, create, or delete branches
   checkout   Switch branches or restore working tree files
   commit     Record changes to the repository
   diff       Show changes between commits, commit and working tree, etc
   merge      Join two or more development histories together
   rebase     Reapply commits on top of another base tip
   tag        Create, list, delete or verify a tag object signed with GPG

collaborate (see also: git help workflows)
   fetch      Download objects and refs from another repository
   pull       Fetch from and integrate with another repository or a local branch
   push       Update remote refs along with associated objects

'git help -a' and 'git help -g' list available subcommands and some
concept guides. See 'git help <command>' or 'git help <concept>'
to read about a specific subcommand or concept.
```

### 1. Creating a New Git Repository

- Create a new directory for your project or use an existing project, that doesn't have git
- Open your directory on command line terminal and run `git init`

```
My-Mac:~ user$ mkdir ninas-project
My-Mac:~ user$ cd ninas-project
My-Mac:ninas-project user$ git init
Initialized empty Git repository in /Users/user/ninas-project/.git/
```
### 2. Making Your First Commit

If you initialised Git into your existing project:
- Tell Git to take a snapshot of the contents of all files under the current directory with `git add .` (This snapshot is now stored in a temporary staging area which Git calls the "index") 
- Store the contents of the index permanently in the repository with `git commit`(This will prompt you for a commit message)

You've now stored the first version of your project in Git.

### 3. Making Changes

After you have modified a file/files:
- Add their updated contents to the index with `git add file1 file2 file3` (You are now ready to commit.)
- Check what is about to be committed with `git diff --cached` (Without --cached, git diff will show you any changes that you've made but not yet added to the index.)
- You can also get a brief summary of the situation with `git status`
- Make any further adjustments and then add the newly modified content to the index
- Commit your changes with `git commit` (This will again prompt you for a message describing the change)

You've now recorded a new version of the project.

Alternatively, instead of running `git add` beforehand, you can use `git commit -a` which will automatically notice any modified (but not new) files, add them to the index, and commit, all in one step.

### 4. Writing Commit Messages

Though not required, it's a good idea to begin the commit message with a single short (less than 50 character)line summarising the change, followed by a blank line and then a more thorough description. 

The text up to the first blank line in a commit message is treated as the commit title, and that title is used throughout Git. 

### 5. Project History

You can view the history of your changes with `git log`. If you also want to see complete diffs at each step, use `git log -p`. 

To see an overview of the changes run `git log --stat --summary`.

### 6. Managing Branches

A single Git repository can maintain multiple branches of development. The default branch created automatically is called `master`.

- Create a new branch with `git branch <branchname>`
- Run `git branch` to get a list of all existing branches (the asterisk marks the branch you are currently on)
- To switch branches, type `git checkout <branchname>` (edit the file, commit the change)
- To merge changes made in `<branchname>` into `master`: 
    - Switch to `master` with `git checkout master`
    - Type `git merge <branchname>`
    - If the changes don't conflict, you're done. 
    - If there are conflicts, markers will be left
        - Look at what is causing the conflict with `git diff`
        - Edit the files to resolve the conflicts
        - Commit the results of the merge with  `git commit -a`
        - Run `gitk` to see a nice graphical representation of the resulting history
- Once the branches are merged, you could delete the other branch with `git branch -d <branchname>` (This command ensures that the changes in the experimental branch are already in the current branch)
- You can always delete the branch with `git branch -D <branchname>` without merging it

Branches are cheap and easy, so this is a good way to try something out.  

# Using Git For Collaboration

## Cloning a Repository

Instead of creating a new repository, you can clone an existing one. 

- Open the directory where you would like to clone the repository and run ` git clone <filepath>`. In the case of this project you would use:

```
My-Mac:ninas-project user$ git clone https://github.com/udacity/mws-restaurant-stage-1.git
```

This creates a new directory containing a clone of the repository. The clone is on an equal footing with the original project, possessing its own copy of the original project's history.

`git clone` is basically a combination of:

- `git init` (create the local repository)
- `git remote add` (add the URL to that repository)
- `git fetch` (fetch all branches from that URL to your local repository)
- `git checkout` (create all the files of the main branch in your working tree)

## Pulling changes 

Once you have made changes to a cloned repository and committed them, you can tell the owner of the original repository to pull changes

- Go to the root directory of your repository with `cd <yourfilepath>
- Merge the changes to the original repo `master` branch with `git pull <originalfilepath> master`

The "pull" command thus performs two operations: it fetches changes from a remote branch, then merges them into the current branch. If changes have been made to the original master branch since it was cloned, the conflicts may have to be resolved manually. 

More info on [Git Collaboration](https://github.com/NinaKWelch/ninas-reutaurant-app/wiki/Git-Collaboration) wiki page.

# Exploring History

Git history is represented as a series of interrelated commits. `git log` command lists those commits. The first line of each git log entry also gives a name for the commit:

```
$ git log
commit <commitname>
Author: name <name@website.com>
Date: Tue July 10 14:00:00 2018-0700
```

To see the details about a specific comment, use `git show <commitname>.

Use `q` to exit the log.

More info on [Git History](https://github.com/NinaKWelch/ninas-reutaurant-app/wiki/Git-History) wiki page.

# Deleting a Git Repository

Make sure you have an up to date backup and are absolutely sure that you're in the right place before running the command. 

- Open the directory you would like to delete and run `rm -rf .git`

```
My-Mac:ninas-project user$ rm -rf .git
```

Alternatively, delete all `.git` folders in a project with command `find . -type f | grep -i "\.git" | xargs rm`. This will also delete all the `.git` folders and `.gitignore` files from all subfolders.

*** 

## Useful Links

[Git -The Simple Guide](http://rogerdudler.github.io/git-guide/)

[Git Workflow Video](https://www.youtube.com/watch?reload=9&v=3a2x1iJFJWc)