# Git 分支练习

这个仓库用一份菜单演示 Git 分支。分支是一个指向提交的名字。建分支时，新分支从当前提交出发。在新分支上提交时，只有新分支的指针随之移动。

## 看一条已有的分支

```powershell
git clone https://github.com/RubberBand123/git-branch-playground.git
cd git-branch-playground
git branch -a
git log --oneline --graph --all
git diff main origin/feature/add-lemonade -- menu.txt
```

`main` 有 Coffee 和 Tea。示例分支 `feature/add-lemonade` 多了一行 Lemonade。`origin/feature/add-lemonade` 是本地记录的远端分支位置，运行 `git fetch origin` 可以更新它。

## 亲手走一遍

1. 从 `main` 创建并切换到一个新分支。

   ```powershell
   git switch main
   git switch -c feature/add-cocoa
   git branch --show-current
   ```

2. 给菜单加一行，把改动提交到当前分支。

   ```powershell
   Add-Content -Path menu.txt -Value 'Cocoa'
   git diff -- menu.txt
   git add menu.txt
   git commit -m "Add cocoa to the menu"
   ```

3. 切回 `main`，看一眼合并前的菜单，再把练习分支合进来。

   ```powershell
   git switch main
   Get-Content menu.txt
   git merge feature/add-cocoa
   Get-Content menu.txt
   ```

   合并前有 Coffee 和 Tea，合并后多了一行 Cocoa。如果 `main` 在这期间没有新增提交，Git 会把 `main` 直接移到练习分支的最新提交。这叫快进合并。

4. 想在 GitHub 上看到合并后的菜单，就把更新后的 `main` 推上去。

   ```powershell
   git push origin main
   ```

## 用 GitHub 做一次代码审查

下一次练习时选一个新分支名。完成第 2 步后，把下面命令的分支名换成你使用的名字，再推送分支。

```powershell
git push -u origin feature/add-cocoa
```

在 GitHub 发起 Pull Request，选择目标分支（base）为 `main`，来源分支（compare）为你的练习分支。在 Files changed 检查差异，然后在 GitHub 上合并。回到本地运行 `git switch main` 和 `git pull --ff-only` 更新本地的 `main`。也可以第一次就走这个流程，在第 2 步提交之后从这里继续。
