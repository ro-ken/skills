---
name: ArkTS 1.1 XTS用例生成
description: 当要用思维导图 生成ArkTS 1.1 XTS用例时调用这个Skill
---

# XTS用例生成

## 要求

你需要把思维导图的每一个点生成 ArkTS 1.1 XTS用例，用例生成后要编译调试，使用"ArkTS工程编译调试"Skill，来验证用例的正确性。arkts运行结果要与nodejs里运行结果一致。

ArkTS 是在 TypeScript 基础上的扩展，增加了一些类型限制。进一步可以参考当前目录下的ArkTS_1.1_Syntax_Rules_Complete.md文件。

## 🎯 核心原则

**以Node.js为准，ArkTS结果应与Node.js完全一致**

- 如果ArkTS与Node.js结果不一致 → 报告为ArkTS bug
- 如果某个测试用例一直无法通过 → 注释掉并报告给用户判断
- 避免反复尝试修改期望值，先用Node.js验证标准行为

## 📋 完整工作流程

### 步骤1：阅读思维导图，规划测试结构

- 理解测试范围和功能点，确定需要多少个测试文件
- 思维导读的每个测试点如果比较复杂可以生成多条用例来测试

### 步骤2：生成测试用例

测试文件不要用中文描述，一些必要注释也用英文描述

已生成String_FromCharCode接口测试用例为例。

#### 测试文件组织

```
entry/src/ohosTest/ets/test/
├── List.test.ets              # 测试套入口
├── Ability.test.ets           # 其他测试
└── String_FromCharCode/                    # 思维导图要测试的接口名
    ├── StringFromCharCodeBasicTest.ets		# 具体的测试点
    ├── StringFromCharCodeBMPTest.ets
    └── ...
```

#### 命名规范

- **测试套件**：`模块名 + Test`，如 `StringFromCharCodeBasicTest`
- **测试用例**：`模块名 + 功能 + 序号`，如 `StringFromCharCode_StaticMethod_001`
- **测试编号**：`SUB_BUILTINS_模块_功能_序号`

#### ETS测试用例模板

```typescript
/*
* Copyright (C) 2026 HiHope Open Source Organization.
* Licensed under the Apache License, Version 2.0 (the "License");
* you may not use this file except in compliance with the License.
* You may obtain a copy of the License at
*
*   http://www.apache.org/licenses/LICENSE-2.0
*
* Unless required by applicable law or agreed to in writing, software
* distributed under the License is distributed on an "AS IS" BASIS,
* WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
* See the License for the specific language governing permissions and
* limitations under the License.
*/
import { describe, beforeAll, beforeEach, afterEach, afterAll, it, expect, TestType, Level, Size } from '@ohos/hypium';

function sleep(time: number): Promise<void> {
  return new Promise((re) => {
    setTimeout(() => {
      re();
    }, time);
  });
}

export default function StringFromCharCodeBasicTest() {
  describe('StringFromCharCodeBasicTest', () => {
    // Defines a test suite. Two parameters are supported: test suite name and test suite function.
    beforeAll(() => {
      // Presets an action, which is performed only once before all test cases of the test suite start.
      // This API supports only one parameter: preset action function.
    })
    beforeEach( async () => {
      await sleep(20);
      // Presets an action, which is performed before each unit test case starts.
      // The number of execution times is the same as the number of test cases defined by **it**.
      // This API supports only one parameter: preset action function.
    })
    afterEach(() => {
      // Presets a clear action, which is performed after each unit test case ends.
      // The number of execution times is the same as the number of test cases defined by **it**.
      // This API supports only one parameter: clear action function.
    })
    afterAll(() => {
      // Presets a clear action, which is performed after all test cases of the test suite end.
      // This API supports only one parameter: clear action function.
    })

    /**
     * @tc.name   StringFromCharCode_StaticMethod_001
     * @tc.number SUB_BUILTINS_STRING_FROMCHARCODE_STATIC_0100
     * @tc.desc   Test fromCharCode with single code unit
     * @tc.type   FUNCTION
     * @tc.size   SMALLTEST
     * @tc.level  LEVEL1
     */
    it('StringFromCharCode_StaticMethod_001', TestType.FUNCTION | Size.SMALLTEST | Level.LEVEL1, async () => {
      let result: string = String.fromCharCode(65);
      expect(result).assertEqual('A');
    });

    /**
     * @tc.name   StringFromCharCode_StaticMethod_002
     * @tc.number SUB_BUILTINS_STRING_FROMCHARCODE_STATIC_0200
     * @tc.desc   Test fromCharCode with multiple code units
     * @tc.type   FUNCTION
     * @tc.size   SMALLTEST
     * @tc.level  LEVEL1
     */
    it('StringFromCharCode_StaticMethod_002', TestType.FUNCTION | Size.SMALLTEST | Level.LEVEL1, async () => {
      let result: string = String.fromCharCode(65, 66, 67);
      expect(result).assertEqual('ABC');
    });
      
    ...
    
```

#### 需要用JS文件的情况

当遇到以下情况时，需要将测试逻辑写在JS文件中，然后在ETS中调用：

1. 使用了ArkTS不支持的语法（如Symbol）如果在ArkTS能改就按照规则改，改不了的报错的都写到JS里面，然后在arkts里面去调用）
2. 使用了对象字面量作为值
3. 使用了需要运行时确定类型的场景
4. JS的文件名不能和ets文件名一致，应为import时是不带后缀的文件名一致就会导致冲突
5. 如果要创建js文件，只创建一个js文件就行了，其他ets就调用这一个js文件就行

##### JS测试文件模板

```javascript
/*
* Copyright (C) 2026 HiHope Open Source Organization.
* Licensed under the Apache License, Version 2.0 (the "License");
* you may not use this file except in compliance with the License.
* You may obtain a copy of the License at
*
*   http://www.apache.org/licenses/LICENSE-2.0
*
* Unless required by applicable law or agreed to in writing, software
* distributed under the License is distributed on an "AS IS" BASIS,
* WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
* See the License for the specific language governing permissions and
* limitations under the License.
*/

// string_test_JS.js
export function test001() {
  const result = someOperation();
  return { result, expected };
}

export function test002() {
  const obj = { key: 'value' };
  return obj;
}
```

##### ETS调用JS

```typescript
import { test001, test002 } from './string_test_JS';

it('test001', TestType.FUNCTION | Size.SMALLTEST | Level.LEVEL1, async () => {
  const result = test001();
  expect(result.result).assertEqual(result.expected);
});
```

### 步骤3：更新List.test.ets

```typescript
import abilityTest from './Ability.test';
import stringFromCharCodeBasicTest from './String_FromCharCode/StringFromCharCodeBasicTest';
import stringFromCharCodeBMPTest from './String_FromCharCode/StringFromCharCodeBMPTest';

export default function testsuite() {
  abilityTest();
  stringFromCharCodeBasicTest();
  stringFromCharCodeBMPTest();
}
```

### 步骤4：编译验证

如下面的命令进行编译，保证编译通过。arkts不支持的语法，放到js里，js如果都编译出错，那可能是bug，报告给用户。

```
"C:\Program Files\Huawei\DevEco Studio_6_0\tools\node\node.exe" "C:\Program Files\Huawei\DevEco Studio_6_0\tools\hvigor\bin\hvigorw.js" --mode module -p module=entry@ohosTest -p isOhosTest=true -p product=default -p buildMode=test assembleHap --analyze=normal --parallel --incremental --daemon
```



### 步骤5：创建Node.js验证脚本

针对编译运行失败的用例，需要创建Node.js来验证，结果要与Node.js结果一致，否则就是问题，需要报告。

```javascript
// 验证脚本：string_verify.js
// 运行：node string_verify.js

console.log('=== 字符串长度测试 ===');
console.log("'It\\'s a test'.length:", 'It\'s a test'.length);
console.log("'line1\\nline2'.length:", 'line1\nline2'.length);
console.log("'Hi你好😀'.length:", 'Hi你好😀'.length);

console.log("\n=== Unicode测试 ===");
console.log("'😀'.length:", '😀'.length);
console.log("'😀😃😄😁'.length:", '😀😃😄😁'.length);

console.log("\n=== 方法测试 ===");
console.log("'hello world'.slice(-6):", JSON.stringify('hello world'.slice(-6)));
console.log("'a ≤ b ≥ c'.length:", 'a ≤ b ≥ c'.length);
```

运行验证：

```bash
node string_verify.js
```

将Node.js的输出结果作为测试用例的期望值。

## 问题处理流程

### 遇到测试失败

1. **检查期望值是否正确**：用Node.js验证
2. **检查是否ArkTS bug**：对比Node.js结果
3. **检查测试逻辑**：确认测试用例设计合理
4. **报告问题**：
   - 如果是ArkTS与Node不一致 → 报告为bug
   - 如果是用例设计问题 → 注释掉并报告用户

## 📝 生成后检查清单

- [ ] 是否遵守ArkTS语法限制
- [ ] 测试文件是否按模块组织（推荐子目录）
- [ ] List.test.ets是否已更新import路径
- [ ] 是否已编译、运行通过

## 💡 最佳实践总结

1. **模块化组织**：使用子目录管理相关测试
2. **避免反复尝试**：遇到问题先用标准验证
3. **及时报告**：发现不一致立即报告bug
4. **保持简洁**：每个用例只测试一个功能点
