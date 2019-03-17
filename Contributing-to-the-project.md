We welcome contributions to the project!

## Branching Git Flow

Our project uses Git [Git Flow](https://jeffkreeftmeijer.com/git-flow/). We use a develop branch as the 'main' branch for all feature work. All feature branch off of develop, and through pull requests on github, are merged into develop. When we are ready for a release, we cut a 'release', validate in QA and then finish the release, which merges into master with a release tag.

### Development Flow

First, setup GitFlow on your machine. [Installation Guide](https://github.com/nvie/gitflow/wiki/Installation) Second, clone the repo locally. Finally, update your .git/config settings for the project by opening the file openelections/.git/config, and replace with the following:

```
[core]
	repositoryformatversion = 0
	filemode = true
	bare = false
	logallrefupdates = true
	ignorecase = true
	precomposeunicode = true
[remote "origin"]
	url = git@github.com:hackoregon/openelections.git
	fetch = +refs/heads/*:refs/remotes/origin/*
[gitflow "branch"]
	master = master
	develop = develop
[gitflow "prefix"]
	feature = feature/
	release = release/
	hotfix = hotfix/
	support = support/
	versiontag =
```



