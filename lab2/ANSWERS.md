\# Lab 2 — Answers



\## Prediction 5a



The `ls -a` command shows a hidden directory named `.git`. It contains the information Git needs to track the repository and its history.



\## Prediction 5b



After running `git restore README.md`, the file contains its last committed version. The changes that were not committed are discarded.



\## Question 5



The staging area allows us to choose exactly which changes will be included in the next commit. This is useful when we modify several files but only want to commit some of them. It helps us create smaller and more organized commits.



\## Prediction 8



No. The new commit made on GitHub is not in the local history before running `git pull`. After pulling, the local repository receives the remote commit.



\## Prediction 9



When switching to `main`, the contact line is not present because it was added only on the `add-contact` branch. When switching back to `add-contact`, the contact line is present.



\## Question 10



Two team members can avoid most merge conflicts by:



1\. Communicating regularly and coordinating which files or parts of the project they are modifying.

2\. Pulling the latest changes frequently and working on separate branches with small, focused commits.



\## Part 10 — Git History



```text

\*   d8b665b (HEAD -> main) Resolve merge conflict

|\\

| \* 4d2ead7 (feature/conflict-test) Add line on conflict-test branch

\* | 4f4fc46 Add line on main branch

|/

\*   24cc33a (origin/main, origin/HEAD) Merge pull request #1 from FatouMNdiaye/feature/update-readme

|\\

| \* db4fa12 (origin/feature/update-readme, feature/update-readme) Update README on feature branch

|/

\* 3f2d982 Add gitignore file

\* e83dcb2 Add README file

```

