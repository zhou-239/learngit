Git is a distributed version control system.
Git is free software.
#git add 文件名 增加文件到暂存区
#git commit -m "提交说明" 提交暂存区到本地仓库
#git status 查看当前状态
#git diff 查看修改内容
#git reset --hard HEAD^ 回退到上一个版本
#git reset --hard commit_id 回退到指定版本
#git log 查看提交历史
#git reflog 查看所有命令历史

初始化⼀一个Git仓库，使⽤用git init命令。
添加⽂文件到Git仓库，分两步：
• 第⼀步，使⽤用命令git add ，注意，可反复多次使⽤用，添加多个⽂文件；
• 第二步，使⽤用命令git commit，完成

要随时掌握⼯工作区的状态，使⽤用git status命令。
如果git status告诉你有⽂文件被修改过，⽤用git diff可以查看修改内容。

• HEAD指向的版本就是当前版本，因此，Git允许我们在版本的历史之间穿梭，使⽤用命令git reset --hard commit_id。
• 穿梭前，⽤用git log可以查看提交历史，以便确定要回退到哪个版本。
• 要重返未来，⽤用git reflog查看命令历史，以便确定要回到未来的哪个版本。
______________________________________________________
|                  |  版本库                          |
|                  |                                 |
|         git add  |           git commit -m         |
| 工作区 | -------> | 暂存区stage ------------->  分支  |

场景1：当你改乱了⼯工作区某个⽂文件的内容，想直接丢弃⼯工作区的修改时，⽤用命令git checkout -- file。
场景2：当你不但改乱了⼯工作区某个⽂文件的内容，还添加到了暂存区时，想丢弃修改，分两步，第⼀一步⽤用命令git reset HEAD file，就回到了场景1，第⼆二步按场景1操作。
场景3：已经提交了不合适的修改到版本库时，想要撤销本次提交，参考版本回退⼀一节，不过前提是没有推送到远程库。

命令git rm⽤用于删除⼀一个⽂文件。如果⼀一个⽂文件已经被提交到版本库，那么你永远不⽤用担⼼心误
删，但是要⼩心，你只能恢复⽂文件到最新版本，你会丢失最近⼀一次提交后你修改的内容。



要关联⼀一个远程库，使⽤用命令git remote add origin git@server-name:path/repo-name.git；
关联后，使⽤用命令git push -u origin master第⼀一次推送master分⽀支的所有内容；
此后，每次本地提交后，只要有必要，就可以使⽤用命令git push origin master推送最新修
改；
0917&0412