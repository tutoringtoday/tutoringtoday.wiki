This project follows the `GitFlow Workflow` standard as outlined by Atlassian, found [here](https://www.atlassian.com/git/tutorials/comparing-workflows#gitflow-workflow). Read the article for a more detailed overview of the workflow described below.


## Common `git` commands
To check the status of the current working directory:
```
git status
```

To stage a single file for a commit:
```
git add <file name>
```

To stage all files in the current directory for a commit:
```
git add .
```

To commit changes to the current branch (see [commit message conventions](#commit-message-conventions)):
```
git commit -m "<meaningful commit message>"
```

To discard changes to a file:
```
git checkout -- <file name>
```

To check which branch you're on and to see which branches are available locally:
```
git branch
```

To see remote branches:
```
git branch -r
```

To switch to another branch:
```
git checkout <branch name>
```
*Be careful of losing uncommitted changes if you checkout to another branch. Always check that your changes are saved somewhere if you intend to change branches.*

To delete a branch, switch to a different branch then use the delete command with the name of the branch you want to delete:
```
git checkout develop
git branch -d <branch name>
```


## Commit message conventions
All commit messages should be brief and in **present tense**. If you find that your commit messages are too long, you need to reduce the number of changes you do between each commit.

Commit messages should also be prefixed by a commit type, specified in square brackets with **one** word, written in caps. The following types are recommended, but not limited to:
- `[ADD]` used when adding a minor change/file
- `[REMOVE]` used when removing a file or feature
- `[FEATURE]` used when creating a new feature
- `[FIX]` used when fixing an issue
- `[MERGE]` used for merges

#### Examples of commit messages
```
GOOD:
  [ADD] Add index.html template
  [MERGE] Merge feature-homepage into develop
  [FEATURE] Create log in form

BAD:
  Created index.html
  [Merge] Merge feature-homepage
  feature: created log in form
```


## Branching structure overview


### The `master` branch
The `master` branch must only contain **production ready** code. Commits should never be made directly into the `master` branch - changes should only be merged from a reviewed `release-*` branch (see [`release/*` branches](#release-branches)).  If an issue is found with the `master` branch after a merge, an `issue/*` branch should be used to resolve the issue before being merged back into `master` (see [`issue/*` branches](#issue-branches)).

To merge changes from a `release/*` branch into master, switch to the `master` branch, then merge the release with this command:
```
git checkout master
git merge --no-ff release-* -m "<merge message>"
```
*Ensure you include a meaningful merge message.*

When you merge a `release/*` branch into `master`, the released code should also be merged back into the `develop` branch so that any changes are available there as well. Switch to the `develop` branch, then merge the `release/*` branch back into the `develop` branch:
```
git checkout develop
git merge --no-ff release/* -m "<merge message>"
```

Whenever you merge something into master, you should tag the commit for easy reference. The tag should match the version as described by the `release-*` branch.
```
git tag master -a <release number> -m "<description of release>"
git push --tags
```



### The `develop` branch
The `develop` branch should contain code from newly developed features that have been reviewed and are ready for release. Commits should never be made directly into the `develop` branch - changes should only be merged from a  `feature/*` branch.

To merge a `feature/*` branch into master, switch to the `develop` branch, then merge the features:
```
git checkout develop
git merge --no-ff feature/* -m "<merge message>"
```
*Ensure you include a meaningful merge message.*


### `feature/*` branches
Each new feature should be developed independently on a `feature/*` branch, where `*` is a short name that describes the feature. New feature branches should be created from the `develop` branch, and completed features should be merged back into the `develop` branch once it has been reviewed and tested.

To create a new feature branch that branches off the `develop` branch, use this command (*replace* `*` *with the feature name*):
```
git checkout -b feature/* develop
```


### `release/*` branches
Release branches are used to review changes to the code before it is merged into the `master` branch and go live. New features should **never** be added in a `release/*` branch - these should only be used for committing minor bug fixes. Release branches should follow a clear versioning convention such as `release/v0.0.1`, and are to be created from the `develop` branch.

To create a new release branch that branches off the `develop` branch, use this command (*replace* `*` *with the release version*):
```
git checkout -b release/* develop
```


### `issue/*` branches
Issue branches are only used when a critical issue have been detected in the `master` branch. They should be used to apply fixes only - no new features should be added. Issue branches should follow a clear numbering convention such as `issue/bug-0001`, and are to be created from the `master` branch.

Any fixes merged into the `master` branch should also be merged in to the `develop` branch. To merge a `issue/*` branch in to `master`, switch to the `master` branch and use the following command:
```
git merge --no-ff issue/* -m "<fix description>"
```

Then remember to switch to the `develop` branch and merge the `issue/*` branch into `develop` too with the same command as above.
