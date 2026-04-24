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

场景1：当你改乱了⼯作区某个⽂件的内容，想直接丢弃⼯作区的修改时，⽤命令git git restore 文件名
场景2：当你不但改乱了工作区某个⽂件的内容，还添加到了暂存区时，想丢弃修改，分两步，第一步⽤命令git reset HEAD file，就回到了场景1，第⼆步按场景1操作。
场景3：已经提交了不合适的修改到版本库时，想要撤销本次提交，参考版本回退⼀节，不过前提是没有推送到远程库。

命令git rm⽤于删除⼀个⽂件。如果一个⽂件已经被提交到版本库，那么你永远不用担误删，但是要⼩心，你只能恢复⽂文件到最新版本，你会丢失最近⼀一次提交后你修改的内容。

要关联⼀一个远程库，使⽤用命令git remote add origin git@server-name:path/repo-name.git
关联后，使⽤用命令git push -u origin master第⼀一次推送master分⽀支的所有内容
此后，每次本地提交后，只要有必要，就可以使⽤用命令git push origin master推送最新修改

要克隆⼀个仓库，⾸先必须知道仓库的地址，然后使用git clone命令克隆。
Git⽀持多种协议，包括https，但通过ssh支持的原⽣git协议速度最快。

要关联⼀一个远程库，使⽤用命令git remote add origin git@server-name:path/repo-name.git；
关联后，使⽤用命令git push -u origin master第⼀一次推送master分⽀支的所有内容；
此后，每次本地提交后，只要有必要，就可以使⽤用命令git push origin master推送最新修
改；

Git⿎励⼤量使用分支：
查看分支：git branch
创建分支：git branch name
切换分支：git checkout name
创建+切换分支：git checkout -b name
合并某分支到当前分支：git merge name
删除分支：git branch -d name

0917 AND 0412

在Git⽆法⾃动合并分⽀时，就必须首先解决冲突。解决冲突后，再提交，合并完成。
用git log --graph命令可以看到分⽀合并图

