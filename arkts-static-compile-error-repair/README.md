# ArkTS 静态编译错误修复工具

自动修复 ArkTS-Dyn (v1.1) 到 ArkTS-Sta (v1.2) 迁移过程中的编译错误。

## 功能特性

- 自动收集和分类编译错误
- 智能修复策略（直接修改 → 查错误码表 → 查差异文档 → 查规范）
- 批量修复相同模式错误
- 生成详细修复报告
- 最多编译 3 次，防止过度修改

## 使用方法

提供以下信息：
1. **源代码**：ArkTS-Dyn 工程目录
2. **编译命令**：编译该工程的命令

**示例：**

1、创建好静态1.2的工程，把动态ets文件移动到工程目录下

2、在1.2的工程根目录下，然后打开opencode

3、输入如下提示词 ，编译命令换成自己的编译命令，

```
/arkts-static-compile-error-repair 当前目录为工程目录，帮我修改该工程代码，编译命令如下
"D:\Program Files\DevEco\DevEco Studio_1_2_84\tools\node\node.exe" "D:\Program Files\DevEco\DevEco Studio_1_2_84\tools\hvigor\bin\hvigorw.js" --mode module -p product=default -p module=entry@default assembleHap --analyze=normal --parallel --incremental --no-daemon
```

> 如何找编译命令，点击build按钮，build日志第一行就是编译命令。

## 执行流程

1. **编译并收集错误** - 执行编译命令，提取并分类所有错误
2. **分析并修改** - 按优先级策略修复错误
3. **验证结果** - 重新编译验证（最多 3 次）
4. **总结报告** - 输出修复统计和详情

## 参考资料

```
├── SemanticError/        # 语义错误文档（ESE系列）
├── SyntaxError/          # 语法错误文档（ESY系列）
└── arkts-dyn-to-sta/     # 语法差异文档
    ├── arkts-dyn-to-sta-syntax-rules.md      # 基础语法差异
    ├── arkts-dyn-to-sta-concurrency-rules.md # 并发差异
    └── arkts-dyn-sta-ui-rules.md             # UI组件差异
```

详细说明见 [SKILL.md](./SKILL.md)
