## Why not just use git hooks?

1. They run in the background, thus there is no visibility as to whether they succeed or fail.

Not true! Here's a screenshot of git hooks running a deployment which reported status synchronously:

![git push production](http://f.cl.ly/items/1G062t1J3a2q1k102a2z/Screen%20Shot%202012-02-17%20at%207.29.54%20PM.png)

2. Deploying an app from start to finish involves multiple users, and if done right requires sudo privileges. The system user under which the app runs **must not** have sudo privileges, but the app itself would use [Foreman](https://github.com/ddollar/foreman) ideally. If you export to Sys V or Upstart, you will need sudo privileges.

Agreed, but you don't need sudo to fire events via upstart, nor to signal your own processes, and there is always simple file monitoring like `touch tmp/restart.txt` which most rack servers respect.