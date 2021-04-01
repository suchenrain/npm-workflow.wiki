## `npm script`初探

> 首先介绍创建 `package.json` 文件的科学方法，目标是掌握 `npm init` 命令。然后，通过在终端中运行自动生成的 `test` 命令，详细讲解 `npm` 脚本基本执行流程。 然后，动手给项目增加 `eslint` 命令，熟悉创建自定义命令的基本流程。

### 如何科学地创建 `package.json`?

通过`npm init`命令回答一系列问题，确认后便生成了`package.json`:

```bash
$ npm init
package name: (npm-workflow.wiki)
version: (0.1.0)
description: hello npm script
entry point: (index.js)
test command:
git repository: (https://github.com/suchenrain/npm-workflow.wiki.git)
keywords: npm, script
license: (MIT)
```

不想回答问题？使用`npm init -f`(即`--force`或者使用`--yes`)直接跳过参数问答，快速生成带有默认参数的`package.json`.

可能你不喜欢默认的参数，比如`version`默认为`0.0.1`，那么你可以使用以下命令去修改参数默认值：

```bash
npm config set init.author.email "suchenxiaoyu@qq.com"
npm config set init.author.name "zchen"
npm config set init.author.url "http://github.com/suchenrain"
npm config set init.license "MIT"
npm config set init.version "0.1.0"
```

### `npm run`可以执行什么？
