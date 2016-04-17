入门
====

-   Markdown

    [Markdown - 维基百科，自由的百科全书](https://zh.wikipedia.org/wiki/Markdown)

    编辑 Wiki 和 README 时使用

-   Git

    [廖雪峰的 Git 教程](http://www.liaoxuefeng.com/wiki/0013739516305929606dd18361248578c67b8067c8c017b000)

    请阅读并实践完「标签管理」前的部分，之后的部分可以不看
    
    1. Commit Message 的注意事项

       请参考 [The Art of the Commit · An A List Apart Article](http://alistapart.com/article/the-art-of-the-commit)

       注意：Commit Message 写的是对项目内容的更改，请不要出现 Upload 之类与 Github 相关的描述。

Workflow
========

[Git workflow](http://segmentfault.com/a/1190000002918123)

请阅读完 2.3 之前的部分

2.1 可能在本课程的 SVN 部分用到

2.2 是该 Repository 推荐使用的 Workflow

视 Sailwhite 的情况决定是否使用 2.3

其他开源项目通常使用 2.4

进阶
====

[Pro Git](http://git-scm.com/book/en/v2)

如果你有时间和兴趣，可阅读这本书。

推荐的流程
==========

1.  Clone

    ``` {.bash}
      git clone https://github.com/SailWhite/SE2016.git
    ```

2.  Checkout

    ``` {.bash}
      git checkout -b dev origin/dev # 请选择合适的分支名字替换 dev
    ```

3.  Add files

    ``` {.bash}
      git add xxx
    ```

4.  Commit

    ``` {.bash}
      git commit
    ```

5.  Push

    ``` {.bash}
      git push origin dev
    ```

6.  Pull Request 在本项目首页点击 New pull request 并选择自己的分支提交
