---
name: arkts-static-compile-error-repair
description: 当需要通过arkts-sta编译错误来修复源代码时调用这个Skill。
---

# ArkTS 静态编译错误修复工具

## 背景

**背景：**

ArkTS 语言正在从动态类型（ArkTS-Dyn v1.1）升级到静态类型（ArkTS-Sta v1.2），类似于 JavaScript 到 Java 的演进，将类型校验提前到编译期。

**要求：**

当前有很多ArkTS-Dyn工程需要迁移成ArkTS-Sta工程，直接将ArkTS-Dyn工程用ArkTS-Sta编译器编译会报很多错，你需要通过这些报错信息以及借助一些参考资料来修正这些错误，将ArkTS-Dyn代码修改成符合ArkTS-Sta语法的代码。

**参考资料**：

- ArkTS 1.2 语法规范：查阅 `/arkts-static-spec` Skill
- 当前目录资料

```
skill目录
├── SKILL.md
├── SemanticError # 语义错误目录
│   ├──  ESE0062.md
│   ├──  ESE0127.md
│   └── ...
├── SyntaxError # 语法错误目录
│   ├──  ESY0040.md
│   ├──  ESY0194.md
│   └── ...
└── arkts-dyn-to-sta # ArkTS-Dyn和ArkTS-Sta 差异文档目录
    ├── arkts-dyn-to-sta-syntax-rules.md  # 基础语法差异目录，包括操作符、类、对象、字面量等相关差异。
    ├── arkts-dyn-to-sta-concurrency-rules.md  # 并发差异文档目录，包括Promise、taskool、worker、concurrent等并发相关差异。
    ├── arkts-dyn-sta-ui-rules.md # arkui差异目录，包括arkui组件以及状态管理装饰器等。
    └── ...
```

## 输入要求

1. **源代码**：ArkTS-Dyn代码，默认当前目录为工程目录。
2. **编译命令**：编译该工程的命令。

## 执行流程

### Step 1: 编译并收集错误

- [ ] 执行编译命令
- [ ] 提取所有错误信息
- [ ] 按以下格式分类：
  ```
  文件路径:行号:列号 | 错误类型 | 错误代码 | 错误消息
  ```
- [ ] 统计错误类型和数量（**只考虑Error信息**，Warning信息忽略）
- [ ] 识别高频错误（相同错误码出现多次）

### Step 2: 分析并修改

对错误整体进行分析，有一个全局视角，多个相同错误要一起批量修改。评估每个错误码的修改难度。

对每个错误按以下优先级尝试修复：

#### 修改策略优先级

**1、直接修改** (明确知道如何改)

- 分析源代码和错误信息，能修改直接修改
- **附录**里常见差异能匹配该错误，能修改就修改。
- 如果明确无法修改（如 API 删除），跳过并标记

**2、查错误码表** (不确定如何改)

- 根据错误代码（如 ESE0291）查找对应文档
- 查找目录：
  - `SemanticError/` 目录下的 `{错误码}.md`
  - `SyntaxError/` 目录下的 `{错误码}.md`
- 如果找到文档，按照示例修改，如果未找到或示例不清楚，进入下一步

**3、查差异文档**

在arkts-dyn-to-sta 记录了ArkTS-Dyn和ArkTS-Sta的大部分重要差异，可以根据具体错误类型，查找相应的文档。

- arkts-dyn-to-sta-syntax-rules.md：为ArkTS基础语法差异，包括操作符、类、对象、字面量等相关差异

- arkts-dyn-to-sta-concurrency-rules.md：并发相关差异，包括Promise、taskool、worker、concurrent等并发相关差异）
- arkts-dyn-sta-ui-rules.md：arkui差异目录，包括arkui组件以及状态管理装饰器等。

**4、查 Spec 规范** 

还可以借助ArkTS-Sta Spec，即查阅/arkts-static-spec这个SKILL。通过分析代码和错误信息，确定属于Spec的那种错误，在哪个章节，去查阅该章节，尝试修改。如果仍然不知道如何修改，那则保留此问题，留给用户修改。

**5、标记为无法修改**

- 记录在最终报告中
- 说明原因（如：API 不兼容、需要业务逻辑调整等）

#### 修改原则

- ✅ 一次性修改所有相同模式的错误
- ✅ 保持代码语义不变
- ✅ 优先使用具体类型而非 any/ESObject
- ❌ 不要引入新的类型错误
- ❌ 不要过度修改未报错的代码

### Step 3: 验证结果

再次编译验证修改结果是否正确，若需要再次修改则跳到Step2继续修改。

**重要：最多(编译三次，修改两次)**，不再修改代码。防止越改越乱，除非用户显示要求。所以你需要知道自己编译了几次，修改了几次。如果你想进行第三次修改，需要向用户申请，用户允许后再进行修改。

**过程：**第一次编译 -> 第一次修改（有错误的话） -> 第二次编译 -> 第二次修改（有错误的话） -> 第三次编译 -> 输出报告 （有错误也不再修改）。

- [ ] 统计修改效果：
  - 已修复的错误数量
  - 仍然存在的错误数量
  - 新引入的错误（如果有）
- [ ] 生成修改报告

### Step 4: 总结报告

生成修改报告，包含：

1. **修改统计**
   - 总错误数
   - 已修复数
   - 仍存在数
   - 修复率

2. **修改详情**
   - 已修复的错误列表（文件、行号、修改说明）
   - 仍存在的错误列表（原因分析）

3. **示例补充建议**（可选）
   - 识别有代表性的修复案例
   - 询问用户是否补充到知识库

#### 输出报告模板

```markdown
## ArkTS 编译错误修复报告

### 📊 修改统计
- 总错误数: X
- 已修复: Y
- 仍存在: Z
- 修复率: Y/X * 100%

### ✅ 已修复的错误

#### 1. ESE0291 - ESObject 对象字面量问题
- **文件**: `entry/src/main/ets/Example.ets`
- **行号**: 86
- **修改**: 将 `ESObject` 返回类型改为具体接口 `ToJSONResult`
- **影响**: 同时修复了 5 处相同错误

#### 2. ESE0062 - 对象字面量缺少类型
- **文件**: `entry/src/main/ets/Test.ets`
- **行号**: 1266
- **修改**: 为对象字面量添加 `SimpleObj` 类型声明
- **影响**: 修复了 3 处类似错误

### ❌ 仍存在的错误

#### 1. ESE0127 - 测试框架签名不匹配
- **文件**: `entry/src/main/test/Test.ets`
- **行号**: 205
- **原因**: hypium 测试框架 API 变更，需要手动适配
- **建议**: 查阅 hypium 框架最新文档

### 💡 改进建议

发现 2 个新的错误模式可以补充到知识库：
1. ESE0291 的递归类型处理
2. ESE0063 的树形结构类型定义
```

# 附录

## 常见陷阱

### 1. 修改引入新错误

**现象**: 修改一个错误后，编译出现新的错误
**原因**: 

- 修改不完整
- 类型定义有循环依赖
- 类型推断失败

**对策**:

- 一次性修改所有相关的地方
- 修改后立即进行语法检查
- 避免复杂的类型推断，显式添加所有类型注解

### 2. 批量修改遗漏

**现象**: 同一个错误在多个地方出现
**原因**: 复制粘贴或同一模式
**对策**:

- 使用全局搜索找出所有相同模式
- 批量修改而非逐个修改
- 修改后再次全局搜索确认无遗漏

### 3. 类型定义冲突

**现象**: 修改后出现类型不兼容
**原因**: 新类型与现有代码不兼容
**对策**:

- 检查所有使用该类型的地方
- 确保类型转换正确
- 必要时使用联合类型

### 4. ESObject 滥用

**现象**: 过度使用 ESObject 作为万能类型
**原因**: 习惯性使用 ArkTS 1.1 的写法
**对策**:

- 始终定义具体接口
- 使用联合类型替代 ESObject
- 仅在真正必要时使用 ESObject

## 快速参考：常见差异

### 字面量赋值必须加类型

**ArkTS 1.1**:

```typescript
let obj: ESObject = { a: 1, b: 2 };
```

**ArkTS 1.2**:

```typescript
interface MyObj {
  a: number;
  b: number;
}
let obj: MyObj = { a: 1, b: 2 };
```

### 数组需要预分配

**ArkTS 1.1**:

```typescript
let arr: Object[] = [];
arr[0] = obj;
```

**ArkTS 1.2**:
```typescript
let arr: Object[] = new Array<Object>(1);
arr[0] = obj;
```

### 正则表达式用构造函数

**ArkTS 1.1**:

```typescript
let regex = /abc/g;
```

**ArkTS 1.2**:

```typescript
let regex: RegExp = new RegExp("abc", "g");
```

### 泛型必须指定参数

**ArkTS 1.1**:

```typescript
let map = new Map([["a", 1]]);
let set = new Set([1, 2, 3]);
```

**ArkTS 1.2**:

```typescript
let map: Map<string, number> = new Map<string, number>([["a", 1]]);
let set: Set<number> = new Set<number>([1, 2, 3]);
```

### 类不能在函数内定义

**ArkTS 1.1**:

```typescript
function test() {
  class MyClass {
    prop: string = "value";
  }
  let obj = new MyClass();
}
```

**ArkTS 1.2**:

```typescript
class MyClass {
  prop: string = "value";
}

function test() {
  let obj = new MyClass();
}
```

### Number转Int

ArkTS 1.2引入了int类型，很多函数都参数都改成了需要传入int类型，但传入的还是之前的number，会产生错误，类似

**示例1：**

**ArkTS 1.1**:

```
let i: number = 0;
    while (i < str.length) {
    let code: number = str.charCodeAt(i); // Type 'Double' is not compatible with type 'Int' at index 1
}
```

**ArkTS 1.2**: 改为如下

```
let i: int = 0;	// 修改成需要的int类型
    while (i < str.length) {
    let code: number = str.charCodeAt(i); 
}
```

**示例2：**

**ArkTS 1.1**:

```
let str: string = "Hello";
expect(str.endsWith("Hel", 3e0)).assertTrue();	Type 'Double' is not compatible with type 'Int|undefined'
```

**ArkTS 1.2**: 改为如下

```
let str: string = "Hello";
expect(str.endsWith("Hel", 3e0 as int)).assertTrue();	// 把double 转成 int
```

**示例3：**

很多numer的最大值，最小值等，要换成int的最大值，最小值。

```
Number.MAX_SAFE_INTEGER 改为 Int.MAX_VALUE
Number.MIN_SAFE_INTEGER 改为 Int.MIN_VALUE
```



### Sleep差异

**ArkTS 1.1**：

```
function sleep(time: number): Promise<void> {
  return new Promise((re) => {
    setTimeout(() => {
      re();
    }, time);
  });
}
```

**ArkTS 1.2**：

```
// sleep 返回 promise的，直接替换成下面的就行。
async function sleep(count:int) : Promise<int> {
    return new Promise<int>((resolve, reject) => {
      setTimeout(() => {
        resolve(0)
      }, count)
    })
}
```

## 错误代码

#### 常见错误：

##### ESE0127

**message:** **No matching call signature for ("xxx", (() => void))**

这种很可能是括号内错误导致的，不用管他，例如下面一行报这个错的话不用管，其他问题解决，这一行报错就消失了。

```
describe('JSONStringifyClassBasicTest', () => {
```



## 示例补充标准

### 何时补充示例

1. **新错误码**：目录中没有对应 `{错误码}.md` 文件
2. **示例不足**：现有示例不够清晰或不全面
3. **新模式**：发现了新的修改模式或场景

### 示例质量标准

**必须包含**：

- 错误消息（完整）
- 解释（清晰说明原因）
- 简化示例

**建议包含**：

- 修改前后的对比
- 常见场景说明
- 边界情况处理

### 文件组织

- **Semantic Error** → `SemanticError/` 目录
- **Syntax Error** → `SyntaxError/` 目录
- **大小**: 包含必要信息但不冗长

## 检查清单

### 修改前检查
- [ ] 已理解错误原因
- [ ] 确认修改方案正确
- [ ] 检查是否有相同模式的其他错误

### 修改后检查
- [ ] 代码语义未改变
- [ ] 没有引入新的类型错误
- [ ] 相关的代码已同步修改

### 报告前检查
- [ ] 统计数据准确
- [ ] 修改说明清晰
- [ ] 无法修改的原因已说明
- [ ] 示例补充建议已识别
