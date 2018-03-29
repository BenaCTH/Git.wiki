# Git介绍
- [Git基本介绍](git-basic-information.md)
- [Git基本命令](git-basic-commands.md)
- [Git高级命令](git-advanced-commands.md)

# TortoiseGit介绍
- [TortoiseGit安装及初始化](/GitLab/tortoise-git.md)
- [TortoiseGti基本功能使用方法](tortoisegit.md)
https://git.avepoint.net/SCM/Documents/blob/master/Git/tortoisegit.md

本文主要介绍在使用Git版本控制系统需要注意的一些事项, 如果需要对了解Git的功能及使用，可以查看Git介绍


Commit

提交原则：提交尽量是原子性的，最好不要攒到一起commit，完成一个改动，就做一次commit，这样方便之后的revert.


Merge


本地私有分支，在merge回上游分支时，需要先rebase, 然后再merge回上游分支。
如果是一个特别活动的跟踪，比如story分支，improvement分支那么永远不要使用rebase, merge的时候采用no fast forward. 



Push


当准备push本地修改时，首先通过交互式rebase清理本地历史信息以便总是push一些清晰易读有用的commit.
当Push时由于和别人已经发布的工作相冲突而被拒绝时，先rebase更新到最新的remote branch以避免用一些无意义的merge commit来污染历史图谱 (fetch->rebase->push)



TortoiseGit注意事项：



使用TortoiseGit首次下载需要输入git 用户名和邮箱， 用户名和邮箱账号必须填写正确的信息。

Name，会显示到TortoiseGit Show Log时Author，如果填写错误，其他人在查看Log时无法定位是谁提交2.的改动。

Email, 必须是AD账户中的邮箱, 可以使用Skype for Business的联系人卡片获取, 如果填写的邮箱错误，一个人同时在GitLib和TortoiseGit中操作版本库中的文件，会识别为两个账号。


提交时：

Commit页面左下角的Show Unversioned Files默认是不勾选的，如果需要显示没有add过的文件，需要勾选此项，避免漏题新加的文件。