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

​	工作目录下的每一个文件都不外乎这两种状态：**已跟踪**或**未跟踪**。

​	已跟踪的文件有三种状态：**未修改**，**已修改**或**已放入暂存区**

 - 检查当前文件状态

   ```
   $ git status
   ```

- 跟踪新文件

  ```
  $ git add README
  ```

  Changes to be committed 这行下面的，就说明是已暂存状态

- 暂存已修改文件

   git add 命令。 这是个多功能命令：可以用它**开始跟踪新文件**，或者**把已跟踪的文件放到暂存区**，还能用于合并时**把有冲突的文件标记为已解决状态**等。
   
   理解为“添加内容到下一次提交中”而不是“将一个文件添加到项目中”

- 状态简览

  ```
  $ git status -s
   M README			//修改过的文件,但还没有放入暂存区
  MM Rakefile         //在工作区被修改并提交到暂存区后又在工作区中被修改了
  A lib/git.rb		//新添加到暂存区中的文件前面
  M lib/simplegit.rb	//修改过的文件，已放入暂存区
  ?? LICENSE.txt      //新添加的未跟踪文件
   D test.txt         //删除 
  ```

  新添加的未跟踪文件前面有 ?? 标记，新添加到暂存区中的文件前面有 A 标记，修改过的文件前面有 M 标记。 你 可能注意到了 M 有两个可以出现的位置，出现在右边的 M 表示该文件被修改了但是还没被放入暂存区，出现在靠左边的 M 表示该文件被修改了并被放入了暂存区。 例如，上面的状态报告显示： README 文件在工作区被修改了但是还没有将修改后的文件放入暂存区,lib/simplegit.rb 文件被修改了并已将修改后的文件放入了暂存区。 而 Rakefile 在工作区被修改并提交到暂存区后又在工作区中被修改了，所以在暂存区和工作区都有该文件被修改了的记录。

- 忽略文件

  ```
  $ cat .gitignore
  *.[oa] 	//忽略所有以 .o 或 .a 结尾的文件
  *~		//忽略所有以波浪符（~）结尾的文件
  ```

  要养成一开始就设置好.gitignore 文件的习惯，以免将来误提交这类无用的文件

  **gitignore 的格式规范**

  - 所有空行或者以 ＃ 开头的行都会被 Git 忽略。 

  - 可以使用标准的 glob 模式匹配。 

  - 匹配模式可以以（/）开头防止递归。 

  - 匹配模式可以以（/）结尾指定目录。 

  - 要忽略指定模式以外的文件或目录，可以在模式前加上惊叹号（!）取反。

  > 所谓的 glob 模式是指 shell 所使用的简化了的正则表达式。 星号（*）匹配零个或多个任意字符；[abc]
  >
  > 匹配任何一个列在方括号中的字符（这个例子要么匹配一个 a，要么匹配一个 b，要么匹配一个 c）；问号（?） 只匹配一个任意字符；如果在方括号中使用短划线分隔两个字符，表示所有在这两个字符范围内的都可以匹配 （比如 [0-9] 表示匹配所有 0 到 9 的数字）。 使用两个星号（*) 表示匹配任意中间目录，比如 a/**/z 可以匹配 a/z , a/b/z 或 a/b/c/z 等。

- 查看已暂存和未暂存的修改

  ```
   $ git diff  			//查看尚未暂存的文件更新了哪些部分
   $ git diff --staged 	//查看已暂存的将要添加到下次提交里的内容
   $ git diff --cached    //同上（--staged 和 --cached 是同义词
  ```

  

  >**Git Diff 的插件版本**
  >
  >在本书中，我们使用 git diff 来分析文件差异。 但是你也可以使用图形化的工具或外部 diff
  >
  >工具来比较差异。 可以使用 git difftool 命令来用 Araxis ，emerge 或 vimdiff 等软件（包
  >
  >括商业软件）输出 diff 的分析结果。 使用 git difftool --tool-help 命令来看你的系统
  >
  >支持哪些 Git Diff 插件。

  `$ git difftool --tool=vimdiff3`

- 提交更新

  ```
  $ git commit
  ```

- 跳过使用暂存区域

  ```
  $ git commit -a -m 'added new benchmarks' //直接跳过add过程
  ```

  如果所有修改过的文件都需要提交时，再使用这个命令，要不然会将不需要的文件提交上去

  注意，如果是未跟踪文件，则不会自动跟踪

 - 移除文件

   要从 Git 中移除某个文件，就必须要从已跟踪文件清单中移除（确切地说，是从暂存区域移除），然后提交。

   ```
   $ git rm test.log		//如果是已经提交过的文件，git rm会从库里面删除该文件，并将源文件删除
   $ git rm -f test.log 	//如果删除之前修改过并且已经放到暂存区域的话，则必须要用强制删除选项 -f
   $ git rm --cached README//想把文件从 Git 仓库中删除（亦即从暂存区域移除），但仍然希望保留在当前工作目录中。 换句话说，你想让文件保留在磁盘，但是并不想让 Git 继续跟踪。 当你忘记添加 .gitignore 文件，不小心把一个很大的日志文件或一堆 .a 这样的编译生成文件添加到暂存区时，这一做法尤其有用。 为达到这一目
   的，使用 --cached 选项
   $ git rm log/\*.log 	//git rm 命令后面可以列出文件或者目录的名字，也可以使用 glob 模式
   ```

- 移动文件

  ```
  $ git mv file_from file_to  // status 查看时会显示renamed
  ```

  等价于

  ```
  $ mv README.md README
  $ git rm README.md
  $ git add README
  ```

##### 2.3 查看提交历史

不传入任何参数的默认情况下，git log 会按时间先后顺序列出所有的提交，最近的更新排在最上面

```
$ git log
```

 -p，它会显示每次提交所引入的差异

 -2 选项来仅显示最近的两次提交

```
$ git log -p -2
```

--stat: 到每次提交的简略统计信息

```
$ git log --stat
```

--pretty: 使用不同于默认格式的方式展示提交历史，oneline，short，full 和 fuller 选项,它们展示信息的格式基本一致，但是详尽程度不一

```
$ git log --pretty=oneline
```

format，可以定制要显示的记录格式

```
$ git log --pretty=format:"%h - %an, %ar : %s"
ca82a6d - Scott Chacon, 6 years ago : changed the version number
085bb3b - Scott Chacon, 6 years ago : removed unnecessary test
a11bef0 - Scott Chacon, 6 years ago : first commit
```

format常用选项

| 选项  | 说明                                        |
| :---- | :------------------------------------------ |
| `%H`  | 提交的完整哈希值                            |
| `%h`  | 提交的简写哈希值                            |
| `%T`  | 树的完整哈希值                              |
| `%t`  | 树的简写哈希值                              |
| `%P`  | 父提交的完整哈希值                          |
| `%p`  | 父提交的简写哈希值                          |
| `%an` | 作者名字                                    |
| `%ae` | 作者的电子邮件地址                          |
| `%ad` | 作者修订日期（可以用 --date= 选项定制格式） |
| `%ar` | 作者修订日期，按多久以前的方式显示          |
| `%cn` | 提交者（committer）的名字                   |
| `%ce` | 提交者的电子邮件地址                        |
| `%cd` | 提交日期                                    |
| `%cr` | 提交日期（距今多长时间）                    |
| `%s`  | 提交说明                                    |

当 oneline 或 format 与另一个 log 选项 **--graph** 结合使用时尤其有用。 这个选项添加了一些 ASCII 字符串来 

形象地展示你的分支、合并历史

```
$ git log --pretty=format:"%h %s" --graph
```

git log常用选项

| 选项              | 说明                                                         |
| :---------------- | :----------------------------------------------------------- |
| `-p`              | 按补丁格式显示每个提交引入的差异。                           |
| `--stat`          | 显示每次提交的文件修改统计信息。                             |
| `--shortstat`     | 只显示 --stat 中最后的行数修改添加移除统计。                 |
| `--name-only`     | 仅在提交信息后显示已修改的文件清单。                         |
| `--name-status`   | 显示新增、修改、删除的文件清单。                             |
| `--abbrev-commit` | 仅显示 SHA-1 校验和所有 40 个字符中的前几个字符。            |
| `--relative-date` | 使用较短的相对时间而不是完整格式显示日期（比如，“2 weeks ago”）。 |
| `--graph`         | 在日志旁以 ASCII 图形显示分支与合并历史。                    |
| `--pretty`        | 使用其他格式显示历史提交信息。可用的选项包括 oneline，short，full，fuller 和 format（用来定义自己的格式）。 |

- 限制输出长度

  --since 和 --until  按照时间作限制

  ```
  $ git log --since=2.weeks
  ```

  git log输出选项

  | 选项                  | 说明                                       |
  | :-------------------- | :----------------------------------------- |
  | `-(n)`                | 仅显示最近的 n 条提交。                    |
  | `--since`, `--after`  | 仅显示指定时间之后的提交。                 |
  | `--until`, `--before` | 仅显示指定时间之前的提交。                 |
  | `--author`            | 仅显示作者匹配指定字符串的提交。           |
  | `--committer`         | 仅显示提交者匹配指定字符串的提交。         |
  | `--grep`              | 仅显示提交说明中包含指定字符串的提交。     |
  | `-S`                  | 仅显示添加或删除内容匹配指定字符串的提交。 |

##### 2.4 撤消操作

有时候我们提交完了才发现**漏掉了几个文**件没有添加，或者**提交信息写错**了

```
$ git commit --amend
```

这个命令会将暂存区中的文件提交

```
$ git commit -m 'initial commit'
$ git add forgotten_file
$ git commit --amend
```

最终你只会有一个提交——第二次提交将代替第一次提交的结果

- 取消暂存的文件

  当不小心将所有文件add到暂存区，但有文件不希望加入进去时，使用以下命令 

  ```
  $ git reset HEAD CONTRIBUTING.md
  ```

- 撤消对文件的修改

  ```
  $ git checkout -- CONTRIBUTING.md  //危险命令
  ```

##### 2.5 远程仓库的使用

- 查看远程仓库

  ```
  $ git remote
  origin
  ```

  ```
  $ git remote -v
  origin  https://github.com/sxwnhxwx/note.git (fetch)
  origin  https://github.com/sxwnhxwx/note.git (push)
  ```

- 添加远程仓库

  ```
   git remote add <shortname> <url>
  ```

- 从远程仓库中抓取与拉取

  ```
  $ git fetch [remote-name] //可以是简写shortname
  ```

  如果你使用 clone 命令克隆了一个仓库，命令会自动将其添加为远程仓库并默认以 “origin” 为简写。 所以，git fetch origin 会抓取克隆（或上一次抓取）后新推送的所有工作。 必须注意 git fetch 命令会将数据拉取到你的本地仓库——它并不会自动合并或修改你当前的工作。 当准备好时你必须手动将其合并入你的工作。

- 推送到远程仓库

  ```
  git push [remote-name] [branchname]
  $ git push origin master
  ```

  只有当你有所克隆服务器的写入权限，并且之前没有人推送过时，这条命令才能生效。 当你和其他人在同一时间克隆，他们先推送到上游然后你再推送到上游，你的推送就会毫无疑问地被拒绝。 你必须先将他们的工作拉取下来并将其合并进你的工作后才能推送。

- 查看某个远程仓库

  ```
  git remote show [remote-name]
  ```

- 远程仓库的移除与重命名

  ```
  //将pb修改为paul
  $ git remote rename pb paul
  $ git remote
  origin
  paul
  ```

  ```
  //移除仓库
  $ git remote rm paul
  $ git remote
  origin
  ```

##### 2.6 打标签

- 列出标签

  ```
  $ git tag
  v0.1
  v1.3
  ```

  过滤

  ```
  $ git tag -l 'v1.8.5*'
  v1.8.5
  v1.8.5-rc0
  ```

- 创建标签

  Git 使用两种主要类型的标签：轻量标签（lightweight）与附注标签（annotated）。

  一个轻量标签很像一个不会改变的分支——它只是一个特定提交的引用。

  然而，附注标签是存储在 Git 数据库中的一个完整对象。 它们是可以被校验的；其中包含打标签者的名字、电子邮件地址、日期时间；还有一个标签信息；并且可以使用 GNU Privacy Guard （GPG）签名与验证。 通**常建议创建附注标签，这样你可以拥有以上所有信息**；但是如果你只是想用一个临时的标签，或者因为某些原因不想要保存那些信息，轻量标签也是可用的。

- 附注标签

  ```
  $ git tag -a v1.4 -m "my version 1.4"
  $ git tag
  v0.1
  v1.3
  v1.4
  ```

  ```
  $ git show v1.4
  ```

- 轻量标签

  不需要使用 -a、-s 或 -m 选项，只需要提供标签名字

  ```
  $ git tag v1.4-lw
  $ git tag
  v0.1
  v1.3
  v1.4
  v1.4-lw
  v1.5
  ```

- 后期打标签

  ```
  $ git log --pretty=oneline
  15027957951b64cf874c3557a0f3547bd83b3ff6 Merge branch 'experiment'
  9fceb02d0ae598e95dc970b74767f19372d61af8 updated rakefile  //在该次提交后打标签
  964f16d36dfccde844893cac5b347e7b3d44abbc commit the todo
  8a5cbc430f1a9c3d00faaeffd07798508422908a updated readme
  ```

  ```
  $ git tag -a v1.2 9fceb02 //可以是部分校验和
  ```

- 共享标签

  默认情况下，git push 命令并不会传送标签到远程仓库服务器上，需要显示的推送上去

  ` git push origin [tagname]`

  ```
  $ git push origin v1.5
  ```

  如果想要一次性推送很多标签，这将会把所有不在远程仓库服务器上的标签全部传送到那里

  ```
  $ git push origin --tags
  ```

 - 删除标签

   删除本地标签` git tag -d <tagname>`

   更新远程库`git push <remote>:refs/tags/<tagname>`

- 检出标签

  ` git checkout <tagname>`

  这会使你的仓库处于“分离 头指针（detacthed HEAD）”状态

  在“分离头指针”状态下，如果你做了某些更改然后提交它们，标签不会发生变化，但你的新提交将不属于任何

  分支，并且将无法访问，除非确切的提交哈希。因此，如果你需要进行更改——比如说你正在修复旧版本的错 

  误——这通常需要创建一个新分支：

  ```
  $ git checkout -b version2 v2.0.0
  Switched to a new branch 'version2'
  ```

##### 2.7 Git 别名

设置别名

```
$ git config --global alias.co checkout
$ git config --global alias.br branch
$ git config --global alias.ci commit
$ git config --global alias.st status
```

```
$ git config --global alias.unstage 'reset HEAD --'  //取消暂存文件
```

等价于

```
$ git unstage fileA
$ git reset HEAD -- fileA
```

#### 3 Git 分支

##### 3.1 分支简介

- 分支创建

```
$ git branch testing ///这会在当前所在的提交对象上创建一个指针
```

那么，Git 又是怎么知道当前在哪一个分支上呢？ 也很简单，它有一个名为 HEAD 的特殊指针。 请注意它和许多其它版本控制系统（如 Subversion 或 CVS）里的 HEAD 概念完全不同。 在 Git 中，它是一个指 针，指向当前所在的本地分支（译注：**将 HEAD 想象为当前分支的别名**）。 在本例中，你仍然在 master 分支上。 因为 git branch 命令仅仅 创建 一个新分支，**并不会自动切换到新分支中去**。

使用 git log 命令查看各个分支当前所指的对象

```
$ git log --oneline --decorate
f30ab (HEAD, master, testing) add feature #32 - ability to add new
34ac2 fixed bug #1328 - stack overflow under certain conditions
98ca9 initial commit of my proj
```

当前 “master” 和 “testing” 分支均指向校验和以 f30ab 开头的提交对象

- 分支切换

```
$ git checkout testing
```

查看分支分叉历史

```
$ git log --oneline --decorate --graph --all
* c2b9e (HEAD, master) made other changes
| * 87ab2 (testing) made a change
|/
* f30ab add feature #32 - ability to add new formats to the
* 34ac2 fixed bug #1328 - stack overflow under certain conditions
* 98ca9 initial commit of my project
```

##### 3.2 分支的新建与合并

- 新建分支

```
$ git checkout -b iss53
```

等价于

```
$ git branch iss53
$ git checkout iss53
```

当切换分支时，要留意工作目录和暂存区里那些还没有被提交的修改，它可能会和即将检出的分支产生冲突，从而阻止Git切换到该分支。最好的办法是在切换前保持一个干净的状态

也可以通过保存进度（stashing） 和 修补提交（commit amending）来规避这个问题

> 当你切换分支的时候，Git 会重置你的工作目录，使其看起来像回到了你在那个分支上最后一次提交的样子。 Git 会自动添加、删除、修改文件以确保此时你的工作目录和这个分支最后一次提交时的样子一模一样。

当解决问题的分支hotfix验证没问题后，需要将新代码合入到master分支中

先切回到master，再merge

```
$ git checkout master
$ git merge hotfix
Updating f42c576..3a0874c
Fast-forward
 index.html | 2 ++
 1 file changed, 2 insertions(+)
```

在合并的时候，你应该注意到了"**快进（fast-forward）**"这个词。 由于当前 master 分支所指向的提交是你当前提交（有关 hotfix 的提交）的直接上游，所以 Git 只是简单的将指针向前移动。 换句话说，当你试图合并两个 分支时，如果顺着一个分支走下去能够到达另一个分支，那么 Git 在合并两者的时候，只会简单的将指针向前推进（指针右移），因为这种情况下的合并操作没有需要解决的分歧——这就叫做 “快进（fast-forward）”。

- 删除分支

```
$ git branch -d hotfix
Deleted branch hotfix (3a0874c).
```

- 分支的合并

  ```
$ git merge iss53
  ```

  当合并的分支是上下游时，不会有冲突的情况，git直接移动指针
  
  当不是上下游时，会出现一次三方合并：两个分支的末端和共同祖先进行合并，并创建一个新的提交，称为“一次合并提交”，特点是不止有一个父提交
  
  ![image-20200213111546419](images/progit/image-20200213111546419.png)
  
  ![image-20200213110944970](images/progit/image-20200213110944970.png)
  
  Git 会自行决定选取哪一个提交作为最优的共同祖先，并以此作为合并的基础；这和更加古老的
  
  CVS 系统或者 Subversion （1.5 版本之前）不同，在这些古老的版本管理系统中，用户需要自己选择最佳的合 并基础。 Git 的这个优势使其在合并操作上比其他系统要简单很多。

- 遇到冲突时的分支合并

  ```
  $ git merge iss53
  Auto-merging index.html
  CONFLICT (content): Merge conflict in index.html
  Automatic merge failed; fix conflicts and then commit the result.
  ```

  此时 Git 做了合并，但是没有自动地创建一个新的合并提交。 此时为unmerged状态

  ```
  $ git status
  On branch master
  You have unmerged paths.
    (fix conflicts and run "git commit")
  Unmerged paths:
    (use "git add <file>..." to mark resolution)
    both modified: index.html
  no changes added to commit (use "git add" and/or "git commit -a")
  ```

  HEAD代表当前所在分支，iss53代表合进来的分支

  ```
  <<<<<<< HEAD:index.html
  <div id="footer">contact : email.support@github.com</div>
  =======
  <div id="footer">
   please contact us at support@github.com
  </div>
  >>>>>>> iss53:index.html
  ```

  删除不需要的内容，留下需要的内容，再用`git add 文件名`将其标记为冲突已解决

##### 3.3 分支管理

列出所有分支

```
$ git branch
  iss53
* master
  testing
```

查看每一个分支的最后一次提交

```
$ git branch -v
  iss53 93b412c fix javascript issue
* master 7a98805 Merge branch 'iss53'
  testing 782fd34 add scott to the author list in the readmes
```

--merged 与 --no-merged 这两个有用的选项可以过滤这个列表中已经合并或尚未合并到当前分支的分支。

```
$ git branch --merged  //查看哪些分支已经合并到当前分支
  iss53
* master
```

```
$ git branch --no-merged
  testing
```

此时删除会失败，可以用-D强行删除

```
$ git branch -d testing
error: The branch 'testing' is not fully merged.
If you are sure you want to delete it, run 'git branch -D testing'.
```

##### 3.4 分支开发工作流

