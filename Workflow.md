## Project Management

We use a trimmed-down version of **Scrum** as our project management model.
We cut down the daily meetings into two meetings per week:

One day for filling up our backlog and prioritize every issue and assign them. <br>
_(Thursdays 14:00/15:00 - 16:00/17:00 or Wednesdays 18:00 - 20:00)_

One day for a retro perspective. <br>
_(Saturdays 14:00/15:00 - 16:00/17:00 or Sundays 11:00 - 13:00)_ 

Consequently, we talk about everyones work in the corresponding week also we explain it to each other and answer this certain questions:

* Did you have problems?
* Could you solve the problems?
* Do you need more time or help?
* What must the others do now?
* Do you have anything else to say?

Afterwards we set the issue as done. This means our "sprints" last for around 1 week.

<br>

## Git Workflow

### git-flow

We are using git-flow for our project and to connect Unity and GitHub with git-flow we make use of GitHub Desktop. <br>
Our project has four branches:
* **main** -> used as **Master** and **Release** branch (with version tags)
* **develop** -> used to **develop** our porject and to merge it into main with release-tags afterwards
* **feature** -> created from **develop** and named after the feature and merged into **develop** afterwards
* **hotfix** -> created from main branch to fix versions and later merged into **develop** and **main**
<br>

### commits

**Commit messages:**

_-git commit -m "[Commit-type] [Issue-Number]: [Message (What did you do in particualar? Sum it up in a few words)]"_ 

**_Bad example:_** -git commit -m "Add #21: fixed a bug"

**_Good example:_** -git commit -m "Feat #21: the player is now able to dodge bullets with SHIFT, gains 2 invincibility frames while dodging"

<br>

### merge/pull requests

It is not possible for a single member to merge a branch directly. The person needs to make a **pull request** with **two approvals**. 

For example i finished my feature and now i want to merge it into develop but i am not able to because the project seetings deny it. First i need two approvals from two different team members. Ideally the two team members leave a comment. After that i can merge the branch.

<br>

**Pull request messages:**

_example:_ "Issue #24 is finished: Merge feature/myFeature into develop"
