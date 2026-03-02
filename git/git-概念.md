# 合并分支
## Merge

merge 命令用于将一个分支的更改合并到当前分支，通常会生成一次新的合并提交（commit），从而保留分支历史。

```
合并前:
    A---B---C  (main)
         \
          D---E  (feature)

合并后 (git merge feature):
    A---B---C-------F  (main)
         \         /
          D---E---   (feature)
         
F 是新的合并提交
```
使用方式
```sh
git checkout main
git merge feature-branch
```


## Rebase

rebase 命令用于重新定位一系列的提交，可以将分支上的更改申请到另一分支的顶端，因而能得到更线性的历史。
```shell
变基前:
    A---B---C  (main)
         \
          D---E  (feature)

变基后 (git rebase main):
    A---B---C  (main)
             \
              D'---E'  (feature)
              
D' 和 E' 是重新应用的提交
```
命令
```shell
git checkout feature-branch
git rebase main
```

