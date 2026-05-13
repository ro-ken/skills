---
name: 迁移工具测试用例生成
description: 当需要生成迁移工具的测试用例时调用这个skill
---

# 迁移工具扫描修复验证

## 任务背景

ArkTS 语言正在进行升级，从 ArkTS-Dyn（动态类型）升级到 ArkTS-Sta（静态类型），类似于从 JavaScript 升级到 Java 的过程，将类型校验提前到编译期进行。

语言升级伴随着大量语法点的变更。所有变更规则的官方文档：
- **总文档**: [OpenHarmony ArkTS 迁移指南](https://gitcode.com/openharmony/docs/blob/OpenHarmony_feature_20250702/zh-cn/application-dev/quick-start/arkts-sta-user-guide.md)

**重要**：在执行验证任务前，必须先阅读上述官方文档，理解具体的迁移规则。这些文档是判断误扫和漏扫的唯一权威依据。

迁移工具用于扫描这些差异规则，但工具可能出现：
- **误扫**：某一行不是差异，但被扫描出来了。
- **漏扫**：某一行是差异，但没有被扫描出来。

## 用例生成

我会给你具体的规则，你需要根据规则的描述来生成具体的迁移工具ArkTS-Dyn测试用例，来看护迁移工具的准确性。

用例包括如下两部分：

**1、兼容用例：（规则之外）**

兼容用例是ArkTS-Dyn和ArkTS-Sta兼容的代码，不需要修改，也就是不匹配迁移规则，不符合迁移规则，也就不能扫出来。这些问题扫出来后就是误扫。

你可以根据具体的规则描述，尝试生成该规则可能会误扫的用例。

**2、不兼容用例：（规则之内）**

和兼容用例相反，不兼容用例ArkTS-Dyn和ArkTS-Sta不兼容的代码，出现这种ArkTS-Dyn代码时，迁移工具要扫出来，提醒开发者修改，若没有扫出来就是漏扫。

你可以根据具体的规则描述，生成各种符合该规则的用例，来做好对迁移工具的看护。

## 要求

1、生成的用例要尽可能多的覆盖不同场景。

2、规则内的用例要尽可能多的写出不同的写法。

3、新生成一个arkts文件，生成的用例写在里边

## 格式要求

如果生成的是ArkTS-Dyn和ArkTS-Sta不兼容的用例，即需要扫出来，需要在代码行末标注 // (规则名)

如果生成的是ArkTS-Dyn和ArkTS-Sta兼容的用例，不需要扫出来，需要在代码行末标注 // [规则名]

## 例子

如果是arkts-invalid-identifier这条规则

规则的描述是

==================================》

### 限定关键字

**规则：** `arkts-invalid-identifier`

**规则解释：**

ArkTS-Sta中不能使用关键字或保留字作为变量、函数或类型的名称。

**变更原因：**

ArkTS-Sta严格定义了关键字和保留字，代码中不能将其用作变量、函数或类型的名称。

以下硬关键字在所有上下文中均为保留字，不能用作标识符（包括变量名、函数名、类型名等）：

```
abstract enum let this as export native throw async extends new true await false null try break final overload typeof case for override undefined class function private while const if protected constructor implements public continue import return default in static do instanceof switch else interface super
```

预定义类型的名称和别名均属于硬关键字，不能用作标识符（包括变量名、函数名、类型名等）：

```
Any bigint BigInt boolean Boolean byte Byte char Char double Double float Float int Int long Long number Number Object object short Short string String void
```

以下标识符同样被视为软关键字，保留供将来使用或当前用于TypeScript中：

```
is struct var yield
```

《==================================

### 生成用例

```
// 以下需要扫出来
let abstract = 123		// (arkts-invalid-identifier){abstract 不能作为变量名，需要扫出来}
function enum(){		// (arkts-invalid-identifier){enum 不能作为function名，需要扫出来}
}

// 以下不能扫出来
let hello = "234"	// [arkts-invalid-identifier] {hello 不是关键字，可以作为名称，不需要扫出来}
class hh{		// [arkts-invalid-identifier] {hh 不是关键字，可以作为名称，不需要扫出来}
}
```
