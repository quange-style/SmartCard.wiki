- 本地rm删除文件后，需要恢复删除文件，可以用git checkout  
` git checkout -- file_name`  

- 本地rm删除文件夹dir_name，需要恢复删除文件夹dir_name，可以用git checkout  
` git checkout -- dir_name` 

- 取消暂存区内的文件修改，可以使用git reset HEAD file_name.. ,此指令不影响本地修改内容。 
`git reset HEAD file_name `

- 缓存账号密码
 1. 永久缓存：  
`git config --global credential.helper store`

1. 指定有效期缓存一小时(3600 second):  
`git config --global credential.helper 'cache --timeout=3600'`

- git代码库下对空文件夹进行版本控制  
`默认下，git不支持空文件夹提交，可以在空文件夹下生成一个.gitignore,然后在提交空文件夹。`

- git代码提交规范

```
feat：    新功能(feature)
fix:      修补bug
docs:     文档documentation
style:    格式(不影响代码运行的变动) 
refactor: 重构(即不是新增功能，也不是修改bug的代码变动)
test:     增加测试
chore:    构建过程或辅助工具的变动
revert:   回滚代码
merge:    合并代码
build：   改变编译工具
```

**使用过程中的错误提示和解决办法** 
- git pull 提示no found
> remote: The project you were looking for could not be found.
> fatal: repository 'http://192.168.2.2/hi3531d/third_party.git/' not found  

- 解决办法：在url中指定用户名：  
> git clone   http://username@192.168.2.2/hi3531d/third_party.git 

**让git忽略文件权限修改**

-  局部生效：
git config core.filemode false
- 全局生效：
git   config  --global core.filemode false

**更新本地代码时，不想自动合并增加一个变更，可以增加--rebase选项**
`git pull --rebase orign`
- 指令区别：
```
git pull          = git fetch + git merge
git pull --rebase = git fetch + git rebase
```
- 合并代码时，提示：有未完成的合并操作：
> error: 您尚未结束您的合并（存在 MERGE_HEAD）。
> 提示：请在合并前先提交您的修改。
> fatal: 因为存在未完成的合并而退出。  
```
解决办法:
git merge --abort
git reset --merge
git pull --rebase
```




