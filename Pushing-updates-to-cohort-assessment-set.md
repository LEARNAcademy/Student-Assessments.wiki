# Updating a cohort's assessment set

Prior to and when a cohort is in session, all updates to a cohort's assessments should come directly from updates to this main assessments set. This requires some git config setup on your local copy of the assessments. Here are the steps.

## Configuring git

Given that the changes have been merged into this repository:

1) Clone the cohort repo onto your machine
2) `cd` into the repo
3) Use the command line to open up `.git/config` in the text editor of your choice:
    - `atom .git/config`
    - `code .git/config`
    - `vim .git/config`
4) Add this section to the file under the `[remote "origin"]` group:
```
[remote "cohort-to-update"]
	url = https://github.com/cohort-org/Assessments.git
	fetch = +refs/heads/*:refs/remotes/origin/*
```
  - It should look something like this:
```
[branch "master"]
	remote = origin
	merge = refs/heads/master
[remote "2019-a"]
	url = https://github.com/learn-academy-2019-alpha/Assessments.git
	fetch = +refs/heads/*:refs/remotes/origin/*
```
5) Save the file

## Updating a cohort assessment set on github

With the `.git/config` file set up on your local copy:

1) Run `git pull origin master` to get the up-to-date changes from the main repo into the local assessment repo
2) Run `git push 2019-a` to push the changes to the cohort repo on github