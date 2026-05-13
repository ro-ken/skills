---
name: ArkTS 1.1 XTS工程用例编译调试
description: 当需要编译调试 ArkTS 1.1 XTS工程时调用这个Skill
---

# ArkTS 1.1 XTS工程用例编译调试

预置条件：

已经有一个ArkTS1.1工程，且主机已连接好了调试设备（例如手机，RK板）

## 工作流程

### 0. 准备工作

#### 读取配置信息
首先需要从工程配置文件中获取关键信息：

1. **读取bundleName**：从`AppScope/app.json5`中读取`bundleName`字段
2. **确认DevEco路径**：默认路径为`C:\Program Files\Huawei\DevEco Studio_6_0\tools`

#### 检查设备连接
```
hdc list targets
```
如果返回设备ID，说明设备已连接。如果没有设备，提示用户先连接设备。

#### 代码审查
在编译前先检查测试用例文件，查找常见错误：
- 断言期望值是否明显错误（如拼写错误、多余字符）
- 测试套注册是否正确
- import语句是否完整

### 1. 编译

#### 1.1 编译主hap包
切换到工程根目录，执行：
```bash
"C:\Program Files\Huawei\DevEco Studio_6_0\tools\node\node.exe" "C:\Program Files\Huawei\DevEco Studio_6_0\tools\hvigor\bin\hvigorw.js" --mode module -p product=default assembleHap --analyze=normal --parallel --incremental --daemon
```

**成功标志**：看到`BUILD SUCCESSFUL in XXX ms`

**常见错误**：

- 语法错误：会指出具体的文件和行号
- 类型错误：ArkTS类型检查失败
- 依赖错误：缺少必要的模块或包

#### 1.2 编译测试hap包
```bash
"C:\Program Files\Huawei\DevEco Studio_6_0\tools\node\node.exe" "C:\Program Files\Huawei\DevEco Studio_6_0\tools\hvigor\bin\hvigorw.js" --mode module -p module=entry@ohosTest -p isOhosTest=true -p product=default -p buildMode=test assembleHap --analyze=normal --parallel --incremental --daemon
```

**成功标志**：看到`BUILD SUCCESSFUL in XXX ms`

### 2. 安装hap包

#### 2.1 卸载旧包（如果存在）
```bash
hdc uninstall [bundleName]
```
例如：`hdc uninstall com.example.arkts1_1test`

**注意**：如果包不存在，会提示失败，可以忽略。

#### 2.2 安装主hap包
```bash
hdc install "entry\build\default\outputs\default\entry-default-signed.hap"
```

**成功标志**：`install bundle successfully.`

#### 2.3 安装测试hap包
```bash
hdc install "entry\build\default\outputs\ohosTest\entry-ohosTest-signed.hap"
```

**成功标志**：`install bundle successfully.`

### 3. 运行测试

#### 3.1 运行完整测试套
```bash
hdc shell aa test -b [bundleName] -m entry_test -s unittest OpenHarmonyTestRunner -s timeout 15000
```
例如：`hdc shell aa test -b com.example.arkts1_1test -m entry_test -s unittest OpenHarmonyTestRunner -s timeout 15000`

#### 3.2 运行单个测试单元
```bash
hdc shell aa test -b [bundleName] -m entry_test -s unittest OpenHarmonyTestRunner -s class [测试单元名] -s timeout 15000
```
例如：`hdc shell aa test -b com.example.arkts1_1test -m entry_test -s unittest OpenHarmonyTestRunner -s class ActsAbilityTest -s timeout 15000`

### 4. 测试结果分析

测试输出会包含以下关键信息：

#### 4.1 测试摘要
最后一行会显示：
```
OHOS_REPORT_RESULT: stream=Tests run: X, Failure: Y, Error: Z, Pass: W, Ignore: V
OHOS_REPORT_CODE: [0=全部通过, -1=有失败]
```

#### 4.2 失败详情
如果有失败的测试用例，会输出：
```
OHOS_REPORT_STATUS: test=[测试用例名]
OHOS_REPORT_STATUS_CODE: -2
OHOS_REPORT_STATUS: stream=Error in [测试用例名], expect [实际值] equals [期望值]
```

#### 4.3 堆栈信息
失败时会输出完整的堆栈信息：
```
OHOS_REPORT_STATUS: stack=Cannot get SourceMap info, dump raw stack:
    at [函数名] ([文件名]:[行号]:[列号])
    ...
```

### 5. 调试策略

#### 5.1 编译阶段错误
1. **语法错误**：查看错误信息中的文件名和行号，修复语法问题
2. **类型错误**：ArkTS类型检查严格，确保类型匹配
3. **路径错误**：检查import路径是否正确

#### 5.2 运行阶段错误
1. **断言失败**：
   - 检查期望值是否符合实际逻辑
   - 查看堆栈信息定位问题代码
   - 使用console.log或hilog输出中间值

2. **超时错误**：
   - 增加timeout参数值（默认15000ms）
   - 检查是否有死循环或异步操作未正确处理

3. **模块未找到**：
   - 检查模块是否正确注册
   - 检查import路径是否正确

#### 5.3 常见问题模式
1. **断言期望值错误**：如期望值拼写错误、多余字符
   - 示例错误：`expect(value).assertEqual('Motorcycle, Bus, Car2')`
   - 正确应为：`expect(value).assertEqual('Motorcycle, Bus, Car')`

2. **测试用例未注册**：新添加的测试单元未在`List.test.ets`中注册

3. **异步处理不当**：异步操作需要正确处理Promise

### 6. 完整调试循环

```
读取配置 → 设备检测 → 代码审查 → 编译 → 安装 → 运行 → 结果分析
                                                                    ↓
                                                              失败？→ 修复代码
                                                                    ↓
                                                              重新编译
```

## 用例规范

### 测试用例目录结构
```
entry\src\ohosTest\ets\test\
├── List.test.ets          # 测试套入口（必须）
├── Ability.test.ets        # 测试单元示例
└── ...                     # 其他测试单元
```

### List.test.ets 入口文件
所有的测试单元必须在这里注册，否则不会被执行：

```typescript
import abilityTest from './Ability.test';
// 导入其他测试单元
// import stringTest from './String.test';
// import arrayTest from './Array.test';

export default function testsuite() {
  abilityTest();
  // stringTest();
  // arrayTest();
}
```

### 测试单元文件示例

```typescript
import { hilog } from '@kit.PerformanceAnalysisKit';
import { describe, beforeAll, beforeEach, afterEach, afterAll, it, expect } from '@ohos/hypium';

export default function abilityTest() {
  describe('ActsAbilityTest', () => {
    // 测试套开始前执行一次
    beforeAll(() => {
      // 初始化操作
    })

    // 每个测试用例开始前执行
    beforeEach(() => {
      // 预设操作
    })

    // 每个测试用例结束后执行
    afterEach(() => {
      // 清理操作
    })

    // 测试套结束后执行一次
    afterAll(() => {
      // 清理资源
    })

    // 测试用例1：基础断言
    it('assertContain', 0, () => {
      hilog.info(0x0000, 'testTag', '%{public}s', 'it begin');
      let a = 'abc';
      let b = 'b';
      expect(a).assertContain(b);    // 断言a包含b
      expect(a).assertEqual(a);       // 断言a等于a
    })

    // 测试用例2：Intl API测试
    it('listFormatTest', 0, (): void => {
      let listform = new Intl.ListFormat("en", {
        style: 'narrow',
        type: 'conjunction'
      });
      let vehicles = ['Motorcycle', 'Bus', 'Car'];
      let value = listform.format(vehicles);
      console.log('ListFormatTest: ' + value);
      expect(value).assertEqual('Motorcycle, Bus, Car');  // 确保期望值正确
    })

    // 测试用例3：异步操作测试
    it('asyncTest', 0, async (): Promise<void> => {
      let result = await someAsyncOperation();
      expect(result).assertEqual('expected value');
    })
  })
}
```

### 测试命名规范
1. **测试套名称**：使用`Acts`前缀 + 模块名 + `Test`
   - 示例：`ActsAbilityTest`, `ActsStringTest`

2. **测试用例名称**：使用驼峰命名，描述测试内容
   - 示例：`assertContain`, `listFormatTest`, `asyncOperationTest`

3. **文件命名**：测试单元文件名 = 模块名 + `.test.ets`
   - 示例：`Ability.test.ets`, `String.test.ets`

### 断言方法说明
```typescript
// 相等性断言
expect(actual).assertEqual(expected)           // actual == expected
expect(actual).assertStrictEqual(expected)     // actual === expected

// 包含性断言
expect(actual).assertContain(expected)         // 字符串包含或数组包含
expect(actual).assertInstanceOf(Constructor)   // 实例类型检查

// 比较断言
expect(x).assertLarger(y)          // x > y
expect(x).assertLargerOrEqual(y)   // x >= y
expect(x).assertLess(y)            // x < y
expect(x).assertLessOrEqual(y)     // x <= y

// 真值断言
expect(value).assertNull()         // value === null
expect(value).assertUndefined()    // value === undefined
expect(value).assertFalse()        // value === false
expect(value).assertNaN()          // isNaN(value) === true

// 异常断言
expect(() => someFunction()).assertThrowError()

// Promise断言
await promise.expect().assertPromiseIsResolved()
await promise.expect().assertPromiseIsRejected()
```

## 最佳实践

### 1. 测试用例设计
- **独立性**：每个测试用例应该独立，不依赖其他用例的执行结果
- **可重复性**：多次运行应该得到相同的结果
- **简洁性**：每个用例只测试一个功能点
- **清晰性**：用例名称应清楚描述测试内容

### 2. 错误处理
```typescript
it('errorHandling', 0, (): void => {
  try {
    let result = riskyOperation();
    expect(result).assertEqual('success');
  } catch (error) {
    hilog.error(0x0000, 'testTag', `Error: ${error}`);
    throw error;  // 重新抛出以标记测试失败
  }
})
```

### 3. 日志输出
```typescript
// 使用hilog输出日志
hilog.info(0x0000, 'testTag', 'Test started');
hilog.warn(0x0000, 'testTag', 'Warning message');
hilog.error(0x0000, 'testTag', 'Error: %{public}s', errorDetails);

// 或使用console（会输出到测试报告）
console.log('Debug info:', data);
```

## 注意事项

1. **DevEco路径**：如果DevEco Studio安装路径不同，需要修改所有命令中的路径
2. **bundleName**：务必从`AppScope/app.json5`中读取，不要硬编码
3. **设备连接**：确保设备已连接且处于开发者模式
4. **签名问题**：如果签名有问题，需要重新配置签名信息
5. **超时设置**：复杂测试用例可能需要增加timeout值
6. **测试隔离**：不要在测试用例间共享状态，使用beforeEach和afterEach进行隔离
7. **异步测试**：异步测试用例必须返回Promise或使用async/await

## 常见错误排查清单

- [ ] bundleName是否正确
- [ ] 设备是否已连接
- [ ] DevEco路径是否正确
- [ ] 测试单元是否已在List.test.ets中注册
- [ ] import路径是否正确
- [ ] 断言期望值是否正确
- [ ] 异步操作是否正确处理
- [ ] 类型是否匹配（ArkTS严格类型检查）
- [ ] 是否有语法错误
- [ ] 是否有编译警告
