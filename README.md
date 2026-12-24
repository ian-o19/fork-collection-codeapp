# codeapp — Fork 快照（專屬倉庫）

- 分類：AI 工具
- 上游：[thebaselab/codeapp](https://github.com/thebaselab/codeapp)
- Fork：[ian-o19/codeapp](https://github.com/ian-o19/codeapp)
- 快照日期：2026-12-24
- 上游 commit：`5033a0d3fad327afecbc07f3fcd341b3b6980a6c`
- 本倉庫是 Ian fork 合集的一部分，索引見 [fork-index](https://github.com/ian-o19/fork-index)，主合集見 [fork-collection](https://github.com/ian-o19/fork-collection)。
- 推送通道限制：只能推送 UTF-8 文字檔；1813 個二進位／符號連結／workflow 檔無法經此通道推送，其路徑、大小與 SHA-256 記錄在 `manifest.json`，完整內容在 fork 倉庫 ian-o19/codeapp。

---

# Code App

Bringing desktop-like editing experience to iPad, available on [App Store](https://apps.apple.com/us/app/code-app/id1512938504) and [TestFlight](https://testflight.apple.com/join/EgZ8sE2P).

![Code App Screenshot](https://thebaselab.com/code/clang.png)

## About the repository

This repository contains the source code of the app. We also work on issues, listen to your feedback and publish our development plan here.

## Documentation

See [code.thebaselab.com](https://code.thebaselab.com)

## The Plan

Use [VS Code](https://github.com/microsoft/vscode) as a design template while providing key functionalities with [monaco-editor](https://github.com/microsoft/monaco-editor) and native code:

- Version Control (Git clone, commits, diff editor, push, pull and gutter indicator) ✅
- Embedded terminal (70+ commands available) ✅
- Local web development environment (Node + PHP) ✅
- Built in Python runtime ✅
- C/C++ Runtime with WebAssembly (with clang) ✅
- Local Java (OpenJDK) ✅
- SSH Support ✅
- [LSP](https://microsoft.github.io/language-server-protocol) support (Python & Java) ✅ 

## Building the project

1. `git clone https://github.com/thebaselab/codeapp`
2. `./downloadFrameworks.sh`
3. Open Code.xcodeproj
4. Switch to CodeUI target if you wish to run the app on a simulator
5. Click build

The source code of the built-in languages are hosted on these repositories.
| Language | Repository |
|-----------------|-------------------|
| Python 3.9.2 | [cpython](https://github.com/holzschu/cpython/tree/3.9)|
| Clang 14.0.0 | [llvm-project](https://github.com/holzschu/llvm-project)|
| PHP 8.3.2 | [php-src](https://github.com/bummoblizard/php-src/tree/PHP-8.3.2)|
| Node.js 18.19.0 | [nodejs-mobile](https://github.com/1Conan/nodejs-mobile)|
| OpenJDK 8 | [android-openjdk-build-multiarch](https://github.com/thebaselab/android-openjdk-build-multiarch)|
