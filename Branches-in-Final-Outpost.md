Final Outpost is an open source project, and therefore makes heavy use of git and github. Branches is the way that the source of the game is organized, and it is fundamental that they are understood to contribute to the project.

## Official Branches
These are the official branches that are always present in the git repository. They all have their own purpose and some can only be committed to in certain situations.

### Master
The master branch, as with most open source projects, represents a deployable and user ready version of the game. This is where you should base plugins off. Normally this branch is only committed to when a new version is released, however sometimes hotfixes and patches are committed directly. You should always base plugins off the official versions. You can spot the official versions because they have a tag on them, such as _v0.0.3_.

### Development a.k.a _dev_
This is the branch where both the community and the moderator(s) commit features. This will only interest you if you wish to contribute to the official game. This branch is where features such as _adding a tile_ or _fixing a bug_ are committed. Members of the community cannot commit directly to any part of the repository, so you must create a pull request. Pull requests are then accepted or rejected by the moderators. The moderators often request that a high standard of code is maintained when committing to the _dev_ branch.