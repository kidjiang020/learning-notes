# learning-notes

Learning in public. This repo is a running log of things I pick up about tools and automation.

## Log

**Shell**
- `set -euo pipefail` at the top of scripts saves a lot of confusion.
- `xargs -n1` when a command only takes one argument at a time.

**Git**
- `git switch -c` instead of `checkout -b`.
- Small commits make `git bisect` actually useful.

**Automation**
- If I do something three times by hand, it gets a script.
- cron is fine for most things; check the logs before blaming the job.

## Why

Writing things down is the only way I remember them.
# learning-notes
Running log of things I learn about tools and automation.

## 2026-12-27
- 记一个小习惯：新工具先看官方文档的快速开始，比到处搜教程省时间。
- 笔记写短一点，之后才愿意回来看。

## 2026-12-30 学习记录
- 把自动化脚本的日志按天拆分后，排查问题先看当天那份，找报错快了不少。

## 2027-01-02
- 学习记录：试着用 shell 别名把几个常用命令缩短，记下来免得下次又忘。
