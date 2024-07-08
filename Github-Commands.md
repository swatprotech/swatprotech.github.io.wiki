## Step-by-Step Guide to Check Out a New Branch

1. Open Terminal (or Git Bash):
Open your terminal (Mac/Linux) or Git Bash (Windows).

Navigate to Your Local Repository:
Use the cd command to change the directory to your local repository. For example:

```sh
cd path/to/your/local/repository
```

2. Fetch the Latest Changes:
It's a good practice to fetch the latest changes from the remote repository before switching branches.

```sh
git fetch
```

3. List All Branches:
You can list all branches (local and remote) to confirm that your new branch exists.

```sh
git branch -a
```

4. Check Out the New Branch:
Use the git checkout command to switch to your new branch. Replace your-branch-name with the name of your new branch.

```sh
git checkout your-branch-name
```

5. Verify You Are on the New Branch:
You can verify that you have switched to the new branch by using:

```sh
git branch
```
The current branch will be highlighted with an asterisk (*).

