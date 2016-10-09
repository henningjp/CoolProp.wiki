# Collaborator Workflow
## Who is a collaborator?

Collaborators are those who have been granted write access to the main repository of a project. This repository will be referred to as **upstream** in this document.

You might want want to know how a collaborator is different from a contributor. The **Collaborator Workflow** is used primarily for the following:

* Merging **contributor** branches into **upstream/master** and/or **upstream/x.y.z** branches.
* Creating **x.y.z** branches.
* Tagging released versions within **master** and **x.y.z** branches.

## Branching Model
### Merging topic branches
* Topic branches **must** merge into **master** and/or any affected **x.y.z** branches.
* Merging a topic branch puts it into the _next_ release, that is the next release created from **master** and/or the next patch release created from a specific **x.y.z** branch.

### Steps
Add remote repo for contributor/collaborator, if necessary (only needs to be done once per collaborator):

```bash
$ git remote add bobuser https://github.com/bobuser/Semantic-Components-Open-Semantic-Framework.git
```

`Fetch` remote:

```bash
$ git fetch bobuser
```

Merge **topic branch** into **master**:

```bash
$ git checkout master
Switched to branch 'master'
$ git merge --no-ff bobuser/topic-13
Updating ea1b82a..05e9557
(Summary of changes)
$ git push upstream master
```

The `–no-ff` flag causes the merge to always create a new commit object, even if the merge could be performed with a fast-forward. This avoids losing information about the historical existence of a topic branch and groups together all commits that together added the topic.

## Release branches
* May branch off from: **master**
* Must merge back into: **-**
* Branch naming convention: **x.y.z**

Release branches are created when **master** has reached the state of the next major or minor release. They allow for continuous bug fixes and patch releases of that particular release until the release is no longer supported.

The key moment to branch off a new release branch from **master** is when **master** reflects the desired state of the new release.

## Creating a release branch
Release branches are created from the **master** branch. When the state of **master** is ready for the upcoming target version we branch off and give the release branch a name reflecting the target version number. In addition the ”.0” release is tagged on the new release branch:

```bash
$ git checkout -b 1.1 upstream/master
Switched to a new branch "1.1"
$ git push upstream 1.1
$ git tag -a 1.1.0
$ git push upstream 1.1
```

This new branch may exist for a while, at least until the release is no longer supported. During that time, bug fixes are applied in this branch (in addition to the **master** branch), if it is affected by the same bug. Adding large new features here is prohibited. They must be merged into **master**, and therefore, wait for the next major or minor release.