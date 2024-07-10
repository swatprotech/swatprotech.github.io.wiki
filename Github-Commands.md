## I. Step-by-Step Guide to Check Out a New Branch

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

## II. Pull Request Creation

1. Commit Your Changes
  First, make sure all your changes are staged for commit. Use the following commands:

  + Add Your Changes
    ```sh
    git add .
    ```

  + Commit Your Changes
    ```sh
    git commit -m "Completed TAPI-1 Admin Password Reset Feature"
    ```

2. Push the Branch to GitHub
    Next, push your branch to the remote repository:
    ```sh
    git push origin TAPI-1-Admin-Password-Reset-Feature
    ```

3. Create a Pull Request (PR)
Now, you'll create a Pull Request on GitHub to merge your changes into the main branch.

**Go to Your Repository on GitHub**
  + Navigate to your repository on GitHub.
  + You should see a prompt to create a Pull Request for your recently pushed branch. If not, go to the "Pull requests" tab and click on "New pull request."

**Create the Pull Request**
  + Select your branch TAPI-1-Admin-Password-Reset-Feature as the compare branch and main as the base branch.
  + Click on "Create pull request."

**Fill Out the PR Form**
  + **Title:** Give your PR a meaningful title, e.g., "TAPI-1: Admin Password Reset Feature."
  + **Description:** Provide a detailed description of what your PR does, the changes made, and any other relevant information. Include a reference to the issue or task number if applicable.
  + **Reviewers:** Add reviewers (your team members) who should review your code.
  + **Labels:** Add appropriate labels (e.g., enhancement, bug, etc.) if your repository uses them.

**Submit the Pull Request**
  + Click on "Create pull request."

4. Address Review Feedback and Make Changes/Adjustments in code
Your team members will review the Pull Request and may provide feedback. Here’s how to handle it:

  + Make Changes Locally
Make any necessary changes based on the feedback.
  + Commit the changes:
```sh
git add .
git commit -m "Addressed feedback on TAPI-1 Admin Password Reset Feature"
```
  + Push Changes to the Same Branch
Push the updated branch to GitHub:
```sh
git push origin TAPI-1-Admin-Password-Reset-Feature
```

5. Merge the Pull Request
Once all reviews are complete and approvals are given, you can merge the PR.

    Merge the PR on GitHub
    + Go to the Pull Request on GitHub.
    + Click on "Merge pull request."
    + Confirm the merge by clicking "Confirm merge."

6. Clean Up (Optional)
After merging, you may want to delete the branch to keep your repository clean.

    + Delete the Branch Locally
    ```sh
    git branch -d TAPI-1-Admin-Password-Reset-Feature
    ```
    + Delete the Branch on GitHub
      - Go to the "Branches" tab on GitHub.
      - Find the branch TAPI-1-Admin-Password-Reset-Feature and click on the trash can icon to delete it.

**Summary**
  1. Commit your changes.
  2. Push your branch.
  3. Create a Pull Request on GitHub.
  4. Address feedback and push changes if needed.
  5. Merge the Pull Request once approved.
  6. Delete the branch if desired.

## III. Sync feature branch with main branch

Take an example that your feature branch is named: "TAPI-3-Develop-CRUD-APIs-for-CpKyc"

+ Fetch the latest changes from the remote repository:
```sh
git fetch origin
```
+ If you are **`not`** already inside your feature branch, then do checkout, else **`skip`** this step.
```sh
git checkout TAPI-3-Develop-CRUD-APIs-for-CpKyc
```
+ Merge the main branch into your feature branch:
```sh
git merge origin/main
```
+ Resolve any merge conflicts if necessary, then add resolved files:
```sh
git add path/to/resolved/file
```
+ Commit the merge:
```sh
git commit
```
Push the updated feature branch to the remote repository:
```sh
git push origin TAPI-3-Develop-CRUD-APIs-for-CpKyc
```