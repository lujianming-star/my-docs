![QQ截图20240113114719](C:\Users\K\OneDrive\桌面\QQ截图20240113114719.jpg)

## 1、提交文件

```shell
git add pack_name
git add .		# 添加所有文件
git commit -m "备注"
git push origin main
# 强制提交
git push -f origin main
```

## 2、克隆，拉取更新

```shell
git clone https://github.com/zehuilu/CBBA-Python.git	# 地址
git pull origin master 

# 克隆指定分支
git clone -b <分支名> <仓库地址>
```

### git pull 时保存本地新增文件

1. **储藏所有变更（包括新增文件）：**

   ```bash
   git stash -u
   ```

   *注：`-u` (或 `--include-untracked`) 极其重要，不加它的话，新增的文件不会被储藏。*

2. **拉取代码：**

   ```bash
   git pull
   ```

3. **恢复你的文件：**

   ```bash
   git stash pop
   ```



## 3、初始化仓库

```shell
git init
```



## 4、查看提交历史 git log 

```shell
git log 
//以简洁的方式查看
git log --oneline
git log --author yourname		# 通过作者搜索
git log --grep keywords		# 通过提交关键字搜索
//按q键 退出当前窗口
```



## 5、回退版本 git reset

```shell
git reset HEAD^            # 回退所有内容到上一个版本  
git reset HEAD^ hello.php  # 回退 hello.php 文件的版本到上一个版本  
git  reset  052e           # 回退到指定版本
```

**HEAD 说明：**

- HEAD 表示当前版本
- HEAD^ 上一个版本
- HEAD^^ 上上一个版本
- HEAD^^^ 上上上一个版本

可以使用 ～数字表示

- HEAD~0 表示当前版本
- HEAD~1 上一个版本
- HEAD^2 上上一个版本
- HEAD^3 上上上一个版本



## 6、切换分支 git checkout

```shell
# 查看所有分支
git branch
# 将本地主分支名定为main
git branch -M main

# 以下命令允许你从当前分支切换到指定的分支 <branch-name>:
git checkout <branch-name>

# 切换到主分支
git checkout main 

# 创建新分支并切换
# 例如创建一个名为 feature-branch 的新分支并切换到它
git checkout -b feature-branch

# 删除分支
git branch -d <branch-name>
```

合并到主分支

```bash
# 切换到主分支
git checkout -b main
# 将 branch分支的内容合并到主分支
git merge branchname
# 推送到远程
git push origin main
```

处理合并时，有文件冲突

```bash
# 查看是否有未合并成功的文件
# 若有，需要手动解决冲突
git status
```

```bash
# 合并当前分支的某次commit
git checkout main && git pull origin main && git cherry-pick 41198c3
```



### 切换分支时保存修改

方案一：暂存修改

如果你当前的修改还没写完，不想提交，但又想切换分支，可以使用 `git stash`。它会把你的修改存到一个临时栈里。

```bash
保存当前修改：
git stash

切换分支：
git checkout dev-obj-contact

**（可选）在目标分支恢复修改：** 如果你希望把刚才的修改带到 `dev-obj-contact` 分支上，执行：
git stash pop
```

------

方案二：提交修改

如果你当前的修改已经完成了，直接把它们提交到当前分支。

1. 添加并提交：

   ```bash
   git add .
   git commit -m "保存当前的临时修改"
   ```

2. 切换分支：

   ```bash
   git checkout dev-obj-contact
   ```

------

方案三：放弃本地修改（慎用）

如果你觉得本地的这些修改不重要，可以直接扔掉，强制回到当前分支的干净状态。 **注意：此操作不可逆，你的未提交代码会永久丢失。**

1. 强制覆盖本地修改：

   ```bash
   git checkout -f dev-obj-contact
   ```

   

## 7、删除指令

```shell
# 以下实例从暂存区和工作区中删除 runoob.txt 文件：
git rm -f runoob.txt 
```

### **删除远程文件（保留本地文件）**

**步骤 1：从 Git 仓库中移除文件**

```bash
# 移除文件（保留本地文件）
git rm --cached <文件路径>

# 如果是文件夹，加 -r 递归删除
git rm -r --cached <文件夹路径>
```

```bash
git rm --cached config/settings.ini
git rm -r --cached logs/
```

**步骤 2：提交更改**

```bash
git commit -m "删除远程的<文件或文件夹>（保留本地）"
```

**步骤 3：推送到远程仓库**

```bash
git push origin <分支名>
```



## 8、配置

```shell
# 显示当前的 git 配置信息：
git config --list

# 设置提交代码时的用户信息：
git config --global user.name "runoob"
git config --global user.email test@runoob.com
```



## 10、创建 git 仓库:

```
# 删除旧的git记录
rm -rf .git
```

```shell
mkdir blue_bridge
cd blue_bridge
git init 
touch README.md
git remote add origin https://gitee.com/lu-jianming-star/blue_bridge.git
git add README.md
git commit -m "first commit"
git push -u origin "master"
```

已有仓库?

```shell
cd existing_git_repo
git remote show origin # 查看当前连接仓库
git remote add origin https://gitee.com/lu-jianming-star/blue_bridge.git	# 连接到远程仓库
# 或者修改连接到的仓库url
git remote set-url origin <新的远程仓库地址>
git push -u origin "master"
```

```sh
#下面命令会将下次弹框的账号和密码保存起来，永久使用。
git config --global credential.helper store

#如果想要清除该账号和密码，使用如下命令：
git config --global credential.helper reset
```



## 11、撤销提交内容

```bash
# 1.取消暂存(撤销已经 add 的文件)
git reset

# 2. 撤销 commit，但保留代码
git reset --soft HEAD~1
# 撤销了 commit 记录，代码修改依然保留在你的电脑里，且文件处于 add 之后的暂存状态。
分区变化：
本地仓库：回退了。
暂存区：保持不变。你之前 add 的内容还在暂存区。
工作区：保持不变。你的代码还是改动后的样子。
适用场景：你刚执行了 commit，但发现漏写了代码或者提交信息写错了，想撤销这次提交，重新编辑后再提交。

# 3. 撤销 commit，代码回到未 add 状态(默认模式)
git reset --mixed HEAD~1
本地仓库：回退了。
暂存区：被重置。原有的暂存内容丢失，变得和回退后的仓库一致。
工作区：保持不变。你的代码还在，但处于“未暂存”状态。

# 4.重置 所有区域 到某个版本。
git reset --hard <commit> 
分区变化：
本地仓库、暂存区、工作区 全部回退到那个版本的状态。
后果：你在工作区还没提交的所有修改都会被永久删除！
适用场景：彻底搞砸了，想完全回到过去的某个状态，放弃当前所有尝试。
```

#### 恢复文件

```bash
# 把文件从暂存区恢复到工作区（丢弃工作区的修改）。
git restore <file>
```

#### 从远程同步特定文件

```bash
# 1. 首先同步远程索引
确保你的本地知道远程仓库最新的状态：
git fetch origin

# 2. 覆盖单个文件
使用以下任一命令将远程指定分支的文件覆盖到本地：

# 方法 A：使用 checkout（最常用）
git checkout origin/<分支名> -- <文件路径>

# 方法 B：使用 restore
git restore --source origin/<分支名> <文件路径>
```



## 12、查看文件修改情况 git diff

```bash
#1. 查看“已修改但未 add”的内容 (工作区 vs 暂存区)
修改了代码，想在 `git add` 之前看看自己到底改了哪几行。
git diff

# 2. 查看“已 add 但未 commit”的内容 (暂存区 vs 上次提交)
git diff --cached

# 3. 查看“所有未 commit”的内容 (工作区 vs 上次提交)
想一次性看到所有还没 commit 的改动（包括已 add 和未 add 的）：
git diff HEAD

# 4. 只查看某个特定文件
如果你改了很多文件，只想看其中一个的差异，直接在后面加文件名：

git diff <文件名>
git diff --cached <文件名>
```

```bash
# 5. 查看两个“版本/分支”之间的差异
- 对比两个分支：
  git diff branch1 branch2

- 对比两次 commit 记录：
  git diff <commit_id_1> <commit_id_2>
  
- 对比当前代码文件与某次commit的差异
git diff <commit_id> -- <文件路径>
```

```bash
# 6. 只想看改动统计（不想看具体代码）
如果你改动了成百上千行，只想看哪个文件改了多少：
git diff --stat

- **输出示例：** `main.cpp | 15 +++++++---` (表示增加了 15 行，删除了 3 行)。
```

如何阅读 `git diff` 的输出结果？

当你运行命令后，终端会显示类似下面的内容：

```
diff--- a/sbus_main.cpp    (旧文件/版本)
+++ b/sbus_main.cpp    (新文件/版本)
@@ -100,3 +100,4 @@    (变动所在的行号范围)
-    return 0;         (被删掉的代码，红色)
+    return 1;         (新增加的代码，绿色)
+    // 注释          (新增加的代码，绿色)
```

- **红色 (`-`)**：代表删除的内容。
- **绿色 (`+`)**：代表新增的内容。
- **退出阅读：** 如果内容很多进入了阅读模式，按 **`q`** 键退出。

#### **git fetch查看他人提交的代码**

```bash
git fetch origin          # 获取所有远程更新
git diff main origin/main # 对比本地 main 与远程 main 的差异
```



## 终端设置代理

```bash
# 检查是否开启了代理
env | grep proxy
# HTTP/HTTPS 代理
export http_proxy="http://127.0.0.1:7897"
export https_proxy="http://127.0.0.1:7897"
# 设置 Git 代理（假设端口是 7890）
git config --global http.proxy http://127.0.0.1:7890
git config --global https.proxy http://127.0.0.1:7890

git config --global --unset http.proxy
git config --global --unset https.proxy
```

设置永久“开关”别名（一劳永逸）

在 Linux 上频繁手动输入 `export` 很麻烦。建议修改你的 `~/.bashrc` 文件，设置一键开关：

1. 打开配置文件：

   ```
   bash
   nano ~/.bashrc
   ```

2. 在文件末尾添加以下内容：

   ```
   bash# Proxy 开关
   alias proxy_on='export http_proxy="http://127.0.0.1:7890"; export https_proxy="http://127.0.0.1:7890"; echo "终端代理已开启"'
   alias proxy_off='unset http_proxy; unset https_proxy; echo "终端代理已关闭"'
   ```

3. 保存并退出（Nano 里面是 `Ctrl+O` 回车保存，`Ctrl+X` 退出）。

4. 使配置生效：

   ```
   bash
   source ~/.bashrc
   ```

**以后怎么用？**

- 想开代理时，输入 `proxy_on`。
- 想关代理时，输入 `proxy_off`。

------

验证代理是否生效

输入以下命令，看返回的 IP 是否显示为你的代理服务器地址：

```
bashcurl -L http://google.com
# 或者查看 IP 归属地
curl ip.gs
```
