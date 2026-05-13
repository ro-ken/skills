---
name: 迁移工具扫描修复验证
description: 当需要用迁移工具验证某个工程时调用这个Skill
---

# 迁移工具扫描修复验证

## 任务背景

ArkTS 语言正在进行升级，从 ArkTS-Dyn（动态类型）升级到 ArkTS-Sta（静态类型），类似于从 JavaScript 升级到 Java 的过程，将类型校验提前到编译期进行。

语言升级伴随着大量语法点的变更。所有变更规则的官方文档：
- **总文档**: [OpenHarmony ArkTS 迁移指南](https://gitcode.com/openharmony/docs/blob/OpenHarmony_feature_20250702/zh-cn/application-dev/quick-start/arkts-sta-user-guide.md)

**重要**：在执行验证任务前，必须先阅读上述官方文档，理解具体的迁移规则。这些文档是判断误扫和漏扫的唯一权威依据。

迁移工具用于扫描这些差异规则，但工具可能出现：
- **误扫**：某一行不是差异，但被扫描出来了
- **漏扫**：某一行是差异，但没有被扫描出来

你的任务是验证迁移工具扫描的准确性，找出误扫和漏扫的问题。

## 执行步骤

### 步骤 0: 阅读官方迁移规则文档

**这是最关键的步骤！** 在开始扫描前，必须先阅读官方文档：

1. 访问 [OpenHarmony ArkTS 迁移指南](https://gitcode.com/openharmony/docs/blob/OpenHarmony_feature_20250702/zh-cn/application-dev/quick-start/arkts-sta-user-guide.md)
3. 理解各个迁移规则的具体要求
4. 如果文档无法在线访问，尝试使用 WebFetch 或 WebSearch 获取相关信息

### 步骤 1: 执行迁移工具扫描

迁移工具位于：`D:\version\linter\easytrans`

执行扫描命令（替换 `{工程路径}` 为实际工程目录，替换 `{工程名}` 为实际工程工程名称）：

```bash
cd "D:\version\linter\easytrans" && node dist/tslinter.js --homecheck --ide-interactive --arkts-2 --sdk-external-api-path "D:\version\sdk\linterSdk\hms\ets\dynamic" --sdk-default-api-path "D:\version\sdk\linterSdk\openharmony\ets\dynamic" --arkts-whole-project-path "{工程路径}" --project-folder "{工程路径}" > {工程名}.log
```

扫描完成后，会在 `D:\version\linter\easytrans\{工程名}.log` 生成扫描结果文件。然后把这个文件移动到out/目录下面，如果没有这个目录就创建出来。

### 步骤 2: 读取并分析扫描结果

1. 读取 `test.log` 文件，提取所有扫描到的问题
2. 对每个问题，记录：
   - 文件路径
   - 行号和列号
   - 规则名称（rule）
   - 问题描述（problem）
   - 严重程度（severity）

### 步骤 3: 验证扫描结果（检查误扫）

对每个扫描出的问题，读取对应的源代码文件，分析：

**判断标准**：

- 如果代码已经符合 ArkTS-Sta 规范，但工具仍然报错 → **误扫**
- 如果代码使用了 ArkTS 合法特性（如内置装饰器），但被误识别为 TS 特性 → **误扫**

**常见误扫场景**：

- `@Component`, `@PropRef`, `@Link`, `@Provide`, `@StorageLink` 等是 ArkTS 内置装饰器，不应被标记为 TS 装饰器
- 已使用 `'use static'` 声明的文件

### 步骤 4: 检查漏扫

扫描整个工程的所有 `.ets` 文件，查找可能存在的 ArkTS-Dyn 语法：

**需要检查的常见模式**：

1. `any` 类型的使用
2. 未声明类型的变量和参数
3. TypeScript 特有装饰器（非 ArkTS 内置）
4. `in` 和 `instanceof` 操作符的某些用法
5. 解构赋值中的某些模式
6. 可选链和空值合并的某些用法
7. as 类型断言的某些用法
8. 动态属性访问
9. for-in 循环
10. 某些内置类型的特殊用法

### 步骤 5: 生成验证报告

按照以下格式输出报告，报告输出到本地，markdown格式，在“C:\Users\rokin\Desktop\迁移工具\验证报告”目录下新建一个目录，目录名为项目名，然后把这个验证报告放到这个目录下。然后把之前迁移工具扫描出来的结果文件{工程名}.log通过json格式化后也放到此目录下。

```markdown
# 迁移工具验证报告

## 工程信息
- 工程路径: {工程路径}
- 扫描时间: {时间}

## 扫描结果统计
- 总问题数: {数量}
- 误扫数: {数量}
- 漏扫数: {数量}

## 误扫问题列表
### 问题 1: {文件路径}:{行号}
- **规则**: {规则名称}
- **原因**: {为什么是误扫}
- **代码**: {代码片段}

### 问题 2: ...

## 漏扫问题列表
### 问题 1: {文件路径}:{行号}
- **问题**: {描述}
- **代码**: {代码片段}
- **应该匹配的规则**: {规则名称}

### 问题 2: ...

## 总结与建议
- 工具整体准确性评估
- 改进建议
```

## 注意事项

1. **路径处理**: Windows 路径需要使用引号包裹
2. **文件编码**: 确保源代码文件是 UTF-8 编码
3. **工程状态**: 工程应该是可编译的状态
4. **报告质量**: 提供详细的代码片段和分析理由，便于定位问题
5. **上下文理解**: ArkTS-Sta 是静态类型语言，与 ArkTS-Dyn 有本质区别，理解这个差异很重要





