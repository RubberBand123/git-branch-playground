# GitHub 分支练习

打开 `practice.txt`。练习开始时，`main` 的文件只有一行 **1111111111111**。打开[示例分支的对比页](https://github.com/RubberBand123/git-branch-playground/compare/main...example/add-222)，可以看到示例分支多了一行 **2222222222222**。

## 练习分支图

下面是四条练习分支的创建关系。每条连线指向从该分支创建的新分支。

```mermaid
flowchart TD
    start["main 的起始提交"] --> one["1"]
    one --> left["1-1"]
    one --> right["1-2"]
    right --> endBranch["1-2-1"]
```

从 [1 对比 1-2-1](https://github.com/RubberBand123/git-branch-playground/compare/1...1-2-1) 可以看到右边两层累积的改动。


## 在 GitHub 网页上练习

1. 在仓库首页点击左上的 **main** 分支下拉框，输入 **practice/add-222**，选择从 **main** 创建该分支。创建时，新分支和 `main` 指向同一个提交。
2. 确认分支下拉框显示 **practice/add-222**。打开 `practice.txt`，点击铅笔图标，保留第一行，在下一行写 **2222222222222**。点击 **Commit changes**，提交到当前练习分支。
3. 切回 **main**，打开同一个文件。它现在仍只有 **1111111111111**。切回练习分支，文件就有两行。
4. 点 **Pull requests → New pull request**。将 **base** 设为 **main**，将 **compare** 设为 **practice/add-222**。确认差异只新增第二行，再点 **Create pull request**。
5. 在 Pull Request 页面点击 **Merge pull request**，然后确认合并。回到 **main** 查看 `practice.txt`，两行数字都在了。
