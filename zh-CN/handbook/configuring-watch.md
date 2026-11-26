---
title: "配置监视"
source: https://www.typescriptlang.org/docs/handbook/configuring-watch.html
translated: true
---

自 TypeScript 3.8 起，TypeScript 编译器公开了一些配置，用于控制它如何监视文件和目录。在此版本之前，配置需要使用环境变量，这些环境变量仍然可用。

## 背景

编译器的 `--watch` 实现依赖于 Node 的 `fs.watch` 和 `fs.watchFile`。这两种方法各有优缺点。

`fs.watch` 依赖文件系统事件来广播被监视文件和目录中的变化。这个命令的实现依赖于操作系统且不可靠——在许多操作系统上，它并不能按预期工作。此外，一些操作系统限制了可以同时存在的监视数量（例如某些 [Linux](https://www.typescriptlang.org/docs/handbook/https:/man7.org/linux/man-pages/man7/inotify.7.html) 发行版）。在大型代码库中大量使用 `fs.watch` 有可能超出这些限制，导致不良行为。不过，由于这一实现依赖基于事件的模型，CPU 使用量相对较轻。编译器通常使用 `fs.watch` 来监视目录（例如编译器配置文件所包含的源目录，以及模块解析失败的目录等）。TypeScript 用这些来弥补单个文件监视器可能出现的失效。然而，这一策略有一个关键限制：Windows 和 macOS 支持目录的递归监视，但 Linux 不支持。这表明需要针对文件和目录监视的其他策略。

`fs.watchFile` 使用轮询，因此会消耗 CPU 周期。不过，`fs.watchFile` 是可用于订阅所关注文件和目录事件的最可靠机制。在这一策略下，TypeScript 编译器通常使用 `fs.watchFile` 来监视源文件、配置文件，以及根据引用语句看起来缺失的文件。这意味着使用 `fs.watchFile` 时 CPU 使用率会升高多少，直接取决于代码库中被监视的文件数量。

## 使用 `tsconfig.json` 配置文件监视

配置监视行为的推荐方法是通过 `tsconfig.json` 中新的 `watchOptions` 部分。我们在下面提供了一个示例配置。有关可用设置的详细描述，请参阅下一节。

```
{
  // Some typical compiler options
  "compilerOptions": {
    "target": "es2020",
    "moduleResolution": "node"
    // ...
  },

  // NEW: Options for file/directory watching
  "watchOptions": {
    // Use native file system events for files and directories
    "watchFile": "useFsEvents",
    "watchDirectory": "useFsEvents",

    // Poll files for updates more frequently
    // when they're updated a lot.
    "fallbackPolling": "dynamicPriority",

    // Don't coalesce watch notification
    "synchronousWatchDirectory": true,

    // Finally, two additional settings for reducing the amount of possible
    // files to track  work from these directories
    "excludeDirectories": ["**/node_modules", "_build"],
    "excludeFiles": ["build/fileWhichChangesOften.ts"]
  }
}
```

更多细节请参阅 [TypeScript 3.8 的发布说明](https://www.typescriptlang.org/docs/handbook/https:/www.typescriptlang.org/docs/handbook/release-notes/typescript-3-8.html#better-directory-watching-on-linux-and-watchoptions)。

## 使用环境变量 `TSC_WATCHFILE` 配置文件监视

| 选项 | 描述 |
| --- | --- |
| `PriorityPollingInterval` | 使用 `fs.watchFile`，但对源文件、配置文件和缺失的文件使用不同的轮询间隔 |
| `DynamicPriorityPolling` | 使用一个动态队列，频繁修改的文件以更短的间隔轮询，未变化的文件轮询频率更低 |
| `UseFsEvents` | 使用 `fs.watch`。在限制活动监视数量的操作系统上，当监视器创建失败时回退到 `fs.watchFile`。 |
| `UseFsEventsWithFallbackDynamicPolling` | 使用 `fs.watch`。在限制活动监视数量的操作系统上，回退到动态轮询队列（如 `DynamicPriorityPolling` 中所述） |
| `UseFsEventsOnParentDirectory` | 在所含文件的*父*目录上使用 `fs.watch`（产生一种折中方案：CPU 使用率低于纯 `fs.watchFile`，但准确性可能更低）。 |
| 默认值（未指定值） | 如果环境变量 `TSC_NONPOLLING_WATCHER` 设置为 true，则使用 `UseFsEventsOnParentDirectory`。否则，使用 `fs.watchFile` 监视文件，并对任何文件使用 `250ms` 作为超时时间。 |

## 使用环境变量 `TSC_WATCHDIRECTORY` 配置目录监视

对于那些原生不支持递归目录监视的平台（即非 macOS 和 Windows 的操作系统），目录监视通过递归地为每个子目录创建目录监视器来实现，具体使用 `TSC_WATCHDIRECTORY` 选择的不同选项。

**注意：** 在支持原生递归目录监视的平台上，`TSC_WATCHDIRECTORY` 的值会被忽略。

| 选项 | 描述 |
| --- | --- |
| `RecursiveDirectoryUsingFsWatchFile` | 使用 `fs.watchFile` 监视所含目录及其子目录。 |
| `RecursiveDirectoryUsingDynamicPriorityPolling` | 使用动态轮询队列来轮询所含目录及其子目录的变化。 |
| 默认值（未指定值） | 使用 `fs.watch` 监视所含目录及其子目录。 |
