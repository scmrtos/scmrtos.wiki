# Branching

## Quick legend

| Branch       |  Description  |
|--------------|---------------|
| master       | Stable version. Contains releases ONLY. |
| develop      | Development version. Current stable version, which adopts new features from feature-branches. |
| feature-xxx  | Feature branches.  |
| hotfix-xxx   | Hotfix branches.   |

## Main Branches

The main repository will always hold two branches:

* `master`
* `develop`

The `master` branch is release-only branch. No development allowed in `master` branch. All development should be performed in feature branches and then merged to `develop` branch. When `develop` branch became stable, release can be created. Each release is tagged.

Consider `master` branch to always represent the latest code deployed to production. During day to day development, the `master` branch will not be interacted with.

When the source code in the `develop` branch is stable and has been deployed, all of the changes will be merged into `master` and tagged with a release number.

## Supporting Branches

Supporting branches are used to aid parallel development between team members, ease tracking of features, and to assist in quickly fixing live production problems. Unlike the main branches, these branches always have a limited life time, since they will be removed eventually.

The different types of branches we may use are:

* Feature branches
* Bug branches
* Hotfix branches

Each of these branches have a specific purpose and are bound to strict rules as to which branches may be their originating branch and which branches must be their merge targets. Each branch and its usage is explained below.

### Feature Branches

Feature branches are used when developing a new feature or enhancement which has the potential of a development lifespan longer than a single deployment. When starting development, the deployment in which this feature will be released may not be known. No matter when the feature branch will be finished, it will always be merged back into the `develop` branch.

During the lifespan of the feature development, the lead should watch the `develop` branch (network tool or branch tool in GitHub) to see if there have been commits since the feature was branched. Any and all changes to `develop` should be merged into the feature before merging back to `develop`; this can be done at various times during the project or at the end, but time to handle merge conflicts should be accounted for.

* Must branch from: `develop`
* Must merge back into: `develop`
* Branch naming convention: `feature-xxx`, where xxx is any descriptive text

#### Working with a feature branch

If the branch does not exist yet (check with the Lead), create the branch locally and then push to GitHub. A feature branch should always be 'publicly' available. That is, development should never exist in just one developer's local branch.

```
$ git checkout -b feature-xxx develop               // creates a local branch for the new feature
$ git push origin feature-xxx                       // makes the new feature remotely available
```

Periodically, changes made to `develop` (if any) should be merged back into your feature branch.

```
$ git merge develop                                  // merges changes from develop into feature branch
```

When development on the feature is complete, the developer should merge changes into `develop` and then make sure the remote branch is deleted.

```
$ git checkout develop                               // change to the master branch  
$ git merge --no-ff feature-xxx                      // makes sure to create a commit object during merge
$ git push origin develop                            // push merge changes
$ git push origin :feature-xxx                       // deletes the remote branch
```
# Commit messages

Commit message should be in the following format:

```
add feature xxx to yyy

Commit message body, prepended with blank line.
Some more descriptive message for commit, 
Max line length is ~80 symbols.
 * bulleted lists allowed;
 - bullets can be different chars

Message can contain more than one paragraph.
```

first line of the commit message .


The first line of commit message:
* should be a short description (50 characters is the soft limit);
* should start with small letter;
* should describe your changes in imperative mood, e.g. "make xyzzy do frotz"
instead of "[This patch] makes xyzzy do frotz";

to do frotz", as if you are giving orders to the codebase to change
its behaviour.  Try to make sure your explanation can be understood
without external resources. Instead of giving a URL to a mailing list
archive, summarize the relevant points of the discussion.



# Coding conventions