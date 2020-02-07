2020-02-07

#### 1 起步

##### 1.1 关于版本控制

版本控制系统（VCS）

集中化的版本控制系统（Centralized Version Control Systems，简称 CVCS）

分布式版本控制系统（Distributed Version Control System，简称 DVCS）

本地 --> 集中 --> 分布式

##### 1.2 git简史

• 速度

• 简单的设计

• 对非线性开发模式的强力支持（允许成千上万个并行开发的分支）

• 完全分布式

• 有能力高效管理类似 Linux 内核一样的超大规模项目（速度和数据量）

##### 1.3 git基础

- 直接记录快照，而非差异比较

  和其他系统的重要区别

- 近乎所有操作都是本地执行

- Git 保证完整性

- Git 一般只添加数据

  因此一但提交则很难丢失

- 三种状态

  已提交（committed）、已修改（modified）和已暂存（staged）

  已提交表示数据已经安全的 保存在本地数据库中。 已修改表示修改了文件，但还没保存到数据库中。 已暂存表示对一个已修改文件的当前版本做了标记，使之包含在下次提交的快照中。

  三个工作区域的概念：Git 仓库、工作目录以及暂存区域

  **Git 仓库**目录是 Git 用来保存项目的元数据和对象数据库的地方。 这是 Git 中最重要的部分，从其它计算机克隆仓库时，拷贝的就是这里的数据。

  **工作目录**是对项目的某个版本独立提取出来的内容。 这些从 Git 仓库的压缩数据库中提取出来的文件，放在磁盘上供你使用或修改。

  **暂存区域**是一个文件，保存了下次将提交的文件列表信息，一般在 Git 仓库目录中。 有时候也被称作“索引”，

  不过一般说法还是叫暂存区域。

##### 1.4 命令行

##### 1.5 安装

##### 1.6 初次配置

```
#设置用户名
$ git config --global user.name "John Doe"
$ git config --global user.email johndoe@example.com
#检查配置
$ git config --list
$ git config user.name
#获取帮助
$ git help <verb>
$ git <verb> --help
$ man git-<verb>
```

#### 2 Git基础

##### 2.1 获取 Git 仓库

- 将已有项目或目录导入为Git仓库

  ```
  #进入目录
  $ git init
  $ git add *.c
  $ git add LICENSE
  $ git commit -m 'initial project version'
  #文件已经跟踪起来
  ```

  

- 从其他服务器克隆已存在的Git仓库

  ```
  #和其他系统的区别，是clone，而非checkout，将所有文件和记录下载到本地
  $ git clone https://github.com/libgit2/libgit2
  #自定义本地目录名
  $ git clone https://github.com/libgit2/libgit2 mylibgit
  ```

##### 2.2 记录每次更新到仓库