---
name: xts用例 1.1 转 1.2
description: 当需要对ArkTS 1.1的用例转换成 ArkTS 1.2时调用这个SKILL
---

# XTS用例 1.1 转 1.2

## **背景：**

ArkTS 语言正在进行升级，从 ArkTS-Dyn（动态类型）v1.1 升级到 ArkTS-Sta（静态类型） v1.2，类似于从 JavaScript 升级到 Java 的过程，将类型校验提前到编译期进行。

ArkTS1.2的语法可以查阅/arkts-static-spec  这个SKILL。可按需查找

## **要求：**

给你输入的是一批ArkTS1.1语法的XTS用例，这些用例在ArkTS1.2编译器上运行会报错，你需要转换为符合ArkTS1.2语法的用例。

## 工程结构

你当前的目录就是工程的根目录。

```
entry\src\main\src\test 目录下有我的测试用例
```

```
entry\src\main\src\test\List.test.ets 这个文件来决定开启运行哪些用例
```

## 步骤：

### 1、删掉js用例

1.1 xts很多是从 js import进来的用例。1.1的js用例在1.2都不支持了，直接删掉就行。

你可以看ets文件的开头，是否import了js的一些函数，后面的xts测试用例如果用到了这些js函数，那就删除该条用例就行。

**注意：**每个ets文件都有一行import { describe, it, expect, TestType, Size, Level, beforeAll} from "../../../../hypium/index";这个是导入基础的功能，这一行不用管，忽略就行。

例子：JSONStringify_Enumerable_002 这条用例调用了JSONStringify_Enumerable这个js用例，这条用例删除就行。把import也删除掉。

```js
import { describe, it, expect, TestType, Size, Level, beforeAll} from "../../../../hypium/index";
import {
  JSONStringify_Enumerable
}from './JSONStringifyJS';

export default function JSONStringifyBasicTest() {
  describe('JSONStringifyBasicTest', () => {
    beforeAll(() => {
    })
    beforeEach(async () => {
      await sleep(20);
    })
    afterEach(() => {
    })
    afterAll(() => {
    })

    it('JSONStringify_Basic_String_001', TestType.FUNCTION | Size.SMALLTEST | Level.LEVEL1, async () => {
      let result: string = JSON.stringify("foo");
      expect(result).assertEqual('"foo"');
    });

    it('JSONStringify_Enumerable_002', TestType.FUNCTION | Size.SMALLTEST | Level.LEVEL1, async () => {

      expect(JSONStringify_Enumerable()).assertEqual('{"a":1}');
    });

  })
}
```

删完的结果如下，JSONStringifyJS.js这个文件不用删，留着就行。

```js
import { describe, it, expect, TestType, Size, Level, beforeAll} from "../../../../hypium/index";

export default function JSONStringifyBasicTest() {
  describe('JSONStringifyBasicTest', () => {
    beforeAll(() => {
    })
    beforeEach(async () => {
      await sleep(20);
    })
    afterEach(() => {
    })
    afterAll(() => {
    })

    it('JSONStringify_Basic_String_001', TestType.FUNCTION | Size.SMALLTEST | Level.LEVEL1, async () => {
      let result: string = JSON.stringify("foo");
      expect(result).assertEqual('"foo"');
    });
  })
}
```

### 2、编译

删除完js用例后，就可以编译了，在cmd下运行如下命令

```js
"D:\Program Files\DevEco\DevEco Studio_1_2_84\tools\node\node.exe" "D:\Program Files\DevEco\DevEco Studio_1_2_84\tools\hvigor\bin\hvigorw.js" --mode module -p product=default -p module=entry@default assembleHap --analyze=normal --parallel --incremental --no-daemon
```

### 3、修改用例

对于编译错误会有错误信息，你根据错误信息和/arkts-static-spec arkts1.2语法规范，尝试修改。修改完后回到第2步编译，知道全部编译通过。

如果不知道怎么改的，或者改了好几次还是报错的，不用强行改，可以把用例注释掉，报告给我，让我来改。

## 常见差异修改

> 一些常见1.1 和 1.2 的差异，指导你如何进行修改

### 1、字面量赋值必须加上具体类型

1.1中的ESObject可以表示任何类型，但1.2的ESObject是一个具体类型，不能接受字面量

例如 1.1之前有如下代码，

```
// arkts 1.1
let obj:ESObject = {a: 1, b: 2 };
```

修改为ArkTS 1.2

```
// arkts 1.2
interface A{
	a:number;
	b:number;
}
let obj:A = {a: 1, b: 2 };
```

2、数组越界

1.1 能直接使用

```
let arr: Object[] = [];
arr[0] = arr;
```

```
let arr: Object[] = new Array<Object>(1);
arr[0] = arr;
```

