# Git相关
------
Git相关命令解释
```
$ git add readme.txt 
$ git commit -m "branch test"
```
创建dev分支，然后切换到dev分支：
```
$ git checkout -b dev
```
git branch命令查看当前分支：
```
$ git branch
```
把dev分支的工作成果合并到master分支上：
```
$ git merge dev
```
删除dev分支了：
```
$ git branch -d dev
```
删除远程分支（冒号前面的空格不能少，原理是把一个空分支push到server上，相当于删除该分支）
```
git push origin :branch-name
```
推送某个标签到远程
```
git push origin v1.0
```
一次性推送全部尚未推送到远程的本地标签
```
git push origin --tags
```
远程删除。删除命令也是push
```
git push origin :refs/tags/v0.9
```
添加远程库
```
git remote add origin git@github.com:raulism/propose.git
git remote add gitcafe git@gitcafe.com:raulism/propose.git
git push -u origin(远程) master(本地分支)
git push -u gitcafe(远程) master(本地分支)
git push -u origin master/**第一次推送master分支的所有内容；此后，每次本地提交后，只要有必要，就可以使用命令git push origin master推送最新修改**/；
git push gitcafe master:gitcafe-pages;
```
命令集合
```
mkdir raulism.gitcafe.io
cd raulism.gitcafe.io
git init
touch README.md
git add README.md
git commit -m 'first commit'
git remote add gitcafe 'git@gitcafe.com:raulism/raulism.giicafe.io.git'
git push -u gitcafe master

cd existing_git_repo
git remote add gitcafe 'git@gitcafe.com:raulism/password.git'
git push -u gitcafe master
```