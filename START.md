# SeeZee 思绎 1.0.3｜开始使用 · Quick start

*See beyond the notes.*　于笔记之外，见知识之联。

[中文许可](RIGHTS.md) · [English license](RIGHTS.en.md) · [授权咨询 / Permissions](CONTACT.md) · [引用 / Citation](CITATION.md)

## 开始前

从[官方发布页](https://github.com/OldAlanLee/SeeZee-Releases/releases/tag/v1.0.3)的 **Assets** 下载 `SeeZee-1.0.3-Offline.zip`，解压到本机。若已解压，直接阅读随包许可，无须重复下载。符合条件的一般个人可在许可范围内免费使用。高校教师的全部使用、任何教育阶段的教师演示、学术机构或组织化使用、商业使用，均须事先取得书面授权。

## 从笔记到证据

1. 用现代桌面浏览器打开 `SeeZee-1.0.3.html`。界面为中文。解压后即可离线运行，初始页没有预置资料。请使用本地浏览器打开文件，避免在压缩包或 GitHub 预览窗口内运行。
2. 选择「打开笔记库」，打开 Obsidian 库根目录或 UTF-8 Markdown 文件。若有同名笔记，选择文件夹以保留路径。首次试用可单独准备几篇非敏感的笔记。
3. 可选：从 Zotero 导出 **CSL JSON**，通过「载入书目」打开。也可先选书目，再打开笔记。请勿选择 Zotero 数据库。示例：两篇笔记引用同一著作时，可在「关系图谱」查看共引书目，回到具体段落核对语境。
4. 在「待核对」确认或忽略条目。关闭或刷新前，使用 **研究进度 → 导出进度** 保存 JSON。下次打开原库和对应书目，选择 **研究进度 → 导入进度**，预览后合入。也可选用 SeeZe 1.0.2 或 Historia 1.0.x 的旧索引。
5. 选择 **成果导出** 获取网络分析表、专题页或当前视图的成果。进度文件不保存阅读位置。

程序只读处理所选原始资料。索引无法替代笔记备份。索引、图片和报告可能含文件名、路径、关系与原文摘录；分享前请逐项核查，切勿上传个人资料至公开 Issue。知识关联只提供查证线索。

## Get started

Download `SeeZee-1.0.3-Offline.zip` from the [official release](https://github.com/OldAlanLee/SeeZee-Releases/releases/tag/v1.0.3) under **Assets**. Extract it and read [the license](RIGHTS.en.md) before use. Eligible individuals may use the program without an application. All use by higher-education teaching staff, teacher demonstrations at any level, institutional or organized use, and commercial use require prior written authorization.

1. Open `SeeZee-1.0.3.html` locally in a modern desktop browser. The interface is in Chinese. No installation, account, network connection or preloaded data is required.
2. Choose **打开笔记库** to select a folder of UTF-8 Markdown notes. Folder selection preserves paths. Optionally use **载入书目** for a CSL JSON export from Zotero. Do not select the Zotero database.
3. Explore connections in **关系图谱**, check the original passages, and review uncertain matches in **待核对**. A connection is a lead to investigate.
4. Choose **研究进度 → 导出进度** to save confirmed and ignored items before closing. Reopen the notes and bibliography and select **研究进度 → 导入进度** to preview and merge a progress file or legacy index. Keep a separate backup of your notes.
5. Use **成果导出** for tables, graphs and standalone HTML pages. Check exports for sensitive information.

## 校验程序 · Verify the HTML

在解压目录运行其一，将结果与随包 `SHA256SUMS.txt` 中 HTML 对应行比对。 / From the extracted directory, compare the result with the HTML entry in `SHA256SUMS.txt`.

- Windows PowerShell: `Get-FileHash .\SeeZee-1.0.3.html -Algorithm SHA256`
- macOS: `shasum -a 256 SeeZee-1.0.3.html`
- Linux: `sha256sum SeeZee-1.0.3.html`

© 2026 李书军（OldAlanLee）。保留所有权利。 / All rights reserved.
