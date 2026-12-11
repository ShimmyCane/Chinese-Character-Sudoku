# 经验教训 (lessons)

记录做 3.0 描红「5 个级别」（v0.8.0）时学到的东西，下次改字表可以直接照着做。

## 改字表的流程（顺序不能乱）
1. 改 `assets/phrases.json`（`lessonChars` 或 `level5Chars`）。
2. `python3 tools/build_data.py` — 补拼音和繁体。它会重写 `phrases.json` / `characters.json`，运行后看一下 `git diff`，确认只多了预期的内容。
3. `python3 tools/build_strokes.py <hanzi-writer-data 的 package 文件夹>` — 笔顺数据（现在是 240 + 70 = 310 字，约 614 KB）。
4. `python3 tools/build_font.py <lxgw-wenkai-webfont 的 package/files>` — 字体子集（现在约 99 KB）。
5. `node tools/test_engine.js`，再在浏览器里切换各级别看一遍。
6. 改了用户能看到的东西：升 `APP_VERSION`，在 `CHANGELOG` 加一行。

## 取得数据和依赖
- 笔顺数据：`npm pack hanzi-writer-data`；字体：`npm pack lxgw-wenkai-webfont`；解压后把文件夹路径传给脚本。
- Python 依赖：`pip install pypinyin opencc-python-reimplemented fonttools brotli`（新容器里默认没有）。

## 设计决定
- 第 1–4 级不另存数据：运行时把「第4级总字表」240 字按顺序每 60 个切一段（`app.js` 的 `loadData` 算出 `S.data.levels`）。第 4 级正好等于 `lessonChars`。
- 第 5 级的 70 字只在 3.0 里用：有拼音、笔顺、字体，但**不放进字库分类**，所以不会出现在 1.0 / 2.0 的题目和备选字里。`build_data.py` 把它们算进 `chars`（拼音），不算进 `categories`。
- 第 5 级大多数字还没有对应的词，卡片上不显示例词；加词后自然会出现。

## 容易踩的坑
- 照片里的字是我手抄的：每次都要检查数量（第 5 级必须是 70 个、不重复），并请用户核对。
- 旧缓存：`loadData` 把数据存进 localStorage。没联网又只有旧缓存时，里面没有 `levels`，3.0 会提示没有可以描红的字。以后改数据结构时，要考虑旧缓存。
- 设置值是数字的（`n`、`lines`、`traceLevel`）要在 `setSetting` 里转成数字，否则按钮不亮。
- `git checkout -b` 遇到分支已存在会失败，但后面的命令仍会在当前分支上继续：提交前先 `git branch --show-current` 确认。

## GitHub / 流程
- 草稿 PR 不能直接合并，要先改成正式（ready for review）。
- 公开仓库：不写名字和学校信息；词要适合小朋友。
