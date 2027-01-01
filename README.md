# 星页 220（镜像仓库）

给 Nokia 220 4G（TA-1148）的 240×320 网页阅读器 —— 用手机自带的 Opera Mini 直接打开，无需安装、无 JavaScript。

**在线书架：https://kwkykite.github.io/**

> 正式站点托管在用户站仓库 [kwkykite.github.io](https://github.com/kwkykite/kwkykite.github.io)，本仓库保留同一份站点文件作为镜像。

## 是什么

- 纯静态 HTML + CSS，按键机友好：每行 15 个全角字、每页 9 行，构建时已折好行（`<br>`），不依赖浏览器自动换行
- 每页一个独立小页面（约 1 KB），底部固定「上一页 · 目录 · 下一页」
- 书架 / 封面 / 全文一页三种入口
- 内置三篇公版散文：朱自清《春》《背影》、老舍《济南的冬天》

## 目录

- `index.html` 书架
- `chun/` `beiying/` `jinan/` 三本书的分页正文
- `style.css` 样式

本站由交付包里的 `build_reader.py` 生成。把任意 UTF-8 / GB18030 的 `.txt` 放进 `books/` 再运行生成器即可加书。
