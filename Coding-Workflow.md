# Coding Workflow
Since we are working as a 2+ person team, we'll need to stick to a general workflow to allow us to contribute to the same codebase with minimal issues/problems. There are several possible workflows to pick from, some of which are discussed in this article: https://www.atlassian.com/git/tutorials/comparing-workflows.

After assessing various workflows, we will use the "OneFlow" branching model. Also, we will use Github's native "Pull Request" feature for code reviews for complex code/people working remotely.

## Using the "OneFlow" Branching Model
The OneFlow branching model has many advantages to offer and are summarized below ([here are more details](https://www.endoflineblog.com/oneflow-a-git-branching-model-and-workflow)).
* simplifies the versioning scheme and day-to-day operations that developers have to perform considerably.
* makes the project history cleaner and more readable, and thus more useful.

We will specifically focus mainly on the following 2 sections of this article: https://www.endoflineblog.com/oneflow-a-git-branching-model-and-workflow#feature-branches.
**I expect everyone to read and understand these 2 sections** (code-snippets copied below for convenience) to understand how it visually looks in our Git repo's history.

### Starting a feature branch
To start a feature branch (called feature/my-feature), simply create a new branch from `master`:

```
$ git checkout -b feature/my-feature master        # Create a new branch that looks exactly master
```
### Finishing a feature branch (Option #1 - rebase)
Once work on the given feature is done, it needs to be integrated back into `master`. There are several ways this can be accomplished.

This method uses Git's `rebase` command (with the `-i`, meaning interactive, switch) to integrate the feature branch with `master`:
```
$ git checkout feature/my-feature                  # 1. Start in your feature branch
$ git rebase -i master                             # 2. Update your feature branch to look like the master
                                                   #    branch and interactively put your feature branch's
                                                   #    extra commits right on top
$ git checkout master                              # 3. Switch to the master branch
$ git merge --ff-only feature/my-feature           # 4. Merge your feature branches commits into master
                                                   #    (all at the HEAD of master)
$ git push origin master                           # 5. Push your changes to the remote (so others can grab it)
$ git branch -d feature/my-feature                 # 6. Delete your feature branch (since it's now merged)
```
### Feature branch lifespan
To minimize merge conflicts, all feature branches will be very small in scope and thus, should last no more than 3 days. If it takes more than 3 days to try to code and test a task fully, then the scope needs to be smaller to merge it quicker - even if it's not fully working (if possible).
## Github's native "Pull Request" feature
TBD (Will be ready by Jan 20 @ 9am CST)