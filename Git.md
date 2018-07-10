## 1. Setting Up Git

To use [Git](https://git-scm.com/book/en/v1/Getting-Started-Installing-Git), you need to have it installed on your computer. You can check if you have Git installed by running `git --version` on command line terminal.

Easiest way to install Git on Mac is to use Homebrew command `brew install git` (You need to have [Homebrew](https://formulae.brew.sh/formula/git) installed).

```
My-Mac:~ user$ brew install git
```

## 2. Creating a New Git Repository

- Create a new directory for your project
- Open your directory on command line terminal and run `git init`

```
My-Mac:~ user$ mkdir ninas-project
My-Mac:~ user$ cd ninas-project
My-Mac:ninas-project user$ git init
Initialized empty Git repository in /Users/user/ninas-project/.git/
```

## 3. Cloning a Git Repository

Instead of creating a new repository, you can clone an existing one. 

- Open the directory where you would like to clone the repository and run ` git clone <filepath>`. In the case of this project you would use:

```
My-Mac:ninas-project user$ git clone https://github.com/udacity/mws-restaurant-stage-1.git
```

`git clone` is basically a combination of:

- `git init` (create the local repository)
- `git remote add` (add the URL to that repository)
- `git fetch` (fetch all branches from that URL to your local repository)
- `git checkout` (create all the files of the main branch in your working tree)

## 4. Deleting a Git Repository

Make sure you have an up to date backup and are absolutely sure that you're in the right place before running the command. 

- Open the directory you would like to delete and run `rm -rf .git`

```
My-Mac:ninas-project user$ rm -rf .git
```

Alternatively, delete all `.git` folders in a project with command `find . -type f | grep -i "\.git" | xargs rm`. This will also delete all the `.git` folders and `.gitignore` files from all subfolders.

***

## workflow

Your local repository consists of three "trees" maintained by git. 
- `Working Directory` which holds the actual files
- `Index` which acts as a staging area 
- `HEAD` which points to the last commit you've made

***


*** 

## Useful Links

[Git -The Simple Guide](http://rogerdudler.github.io/git-guide/)