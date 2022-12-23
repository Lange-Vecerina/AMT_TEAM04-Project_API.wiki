

## Gitflow

For this project the convention are the one used in Gitflow.
The name of a feature branch contains usually the name of an issue like the following.

For more information about Gitflow click [here](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow#:~:text=Gitflow%20is%20a%20legacy%20Git,software%20development%20and%20DevOps%20practices.)


## The branches : 

***main***

This branch is the main branch. The final release that the user will use. Protected with PR, every merge on this branch from develop or from a hotfix branch needs to be validated by at least one member of the team.

***develop***

The development branch. Used to protect the main branch. Once a feature is done, it is merged into this branch.

***feature/<feature_name>***

The feature branches. Used to implement and add features to the project. Once a feature is done, it is merged into develop and the feature branch is deleted. (For more info see the link about Gitflow above).

***hotfix/<hotfix_name>***

Hotfix branches. When a bug appears that needs to be fixed quickly, Hotfix branches are the to go. Once a hotfix is done, merges into the *main* branch and into the *develop* So the latest version can be directly used by the production team.
