# ArkTS Experimental Features Reference

## Fixed-Size Arrays (FixedArray<T>)

### Syntax

```typescript
let chars: FixedArray<string> = ['a', 'b', 'c']
let nums: FixedArray<number> = [1, 2, 3]
```

### Characteristics

- **Fixed length**: Set once at runtime, cannot be changed
- **Better performance**: Optimized compared to resizable arrays
- **No methods**: Unlike `Array<T>`, FixedArray has no methods (push, pop, etc.)
- **Type incompatible**: `FixedArray<T>` and `Array<T>` are not compatible

### Creation Methods

**Array literal:**

```typescript
let a: FixedArray<number> = [1, 2, 3]
a[1] = 7                    // Modify element
let y = a[2]                // Access element
let count = a.length        // Get length
// y = a[3]                 // Runtime error: out of bounds
```

**Constructors:**

```typescript
// Using default value
let a = new FixedArray<number>(3)        // [0.0, 0.0, 0.0]

// Fill with specified value
let b = new FixedArray<string>(3, "a")   // ["a", "a", "a"]

// Generate with function
let c = new FixedArray<int>(3, (inx: int) => 3 - inx)  // [3, 2, 1]
```

### Type Incompatibility

```typescript
function foo(a: FixedArray<number>, b: Array<number>) {
  a = b  // ERROR: cannot assign Array to FixedArray
  b = a  // ERROR: cannot assign FixedArray to Array
}
```

**Status:** Partly implemented (`frontend_status: Partly`)

---

## Character Type (char)

### Syntax

```typescript
// Character literal with 'c' prefix (REQUIRED)
let ch: char = c'A'

// Using constructor
let a_char = new char
a_char = c'B'

// Escape sequences
let newline: char = c'\n'
let hex: char = c'\x7F'
let unicode: char = c'\u0000'
```

**Important:** Character literals MUST use the `c'...'` syntax. Using regular string literals like `'A'` is **incorrect**.

```typescript
// ❌ WRONG - This will cause compile error
let ch: char = 'A'

// ✅ CORRECT
let ch: char = c'A'
```

### Characteristics

- **32-bit Unicode code points**: Values from U+0000 to U+10FFFF
- **Class type**: `char` is a class type, subtype of `Object`
- **No relational operators**: Cannot use `<`, `>`, `<=`, `>=` with char
- **Equality only**: `==`, `===`, `!=`, `!==` supported

### Equality Operators

```typescript
let a0 = new char
let a1 = new char
a0 = c'a'
a1 = c'a'

console.log(a0 == a1)   // true
console.log(a0 === a1)  // true

// ❌ ERROR: Relational operators not supported
a0 < a1  // Compile-time error

// ❌ ERROR: Cannot compare char with number
let x: number = 1
a0 == x  // Compile-time error
```

**Status:** Partly implemented (`frontend_status: Partly`)

---

## Function Overloading

```typescript
function processNumber(n: number): string {
  return x.toString()
}
function processString(s: string): number {
  return parseInt(s, 10)
}
overload process {processNumber, processString}
```

**Status:** Partly implemented

---

## Native Functions

```typescript
native function nativeApi(): void
```

**Rules:**
- Cannot have body
- Implemented in native code

---

## For-Of Explicit Type Annotation

```typescript
for (let element: number of [1, 2, 3]) {
  console.log(element)
}
```

**Status:** Experimental

---
### 17.9 Explicit Overload Declarations

ArkTS 支持**显式重载声明**（Explicit Overload Declarations），这是一种创新的托管重载形式。

#### Syntax

```typescript
// 函数重载声明
function process(x: number): string
function process(x: string): number
function process(x: number | string): string | number {
  if (typeof x === "number") {
    return x.toString()
  }
  return parseInt(x, 10)
}
```

**说明**：
- 前两个是**重载签名**（没有函数体）
- 最后一个是**实际实现**（有函数体）
- 编译器根据参数类型选择正确的重载

#### 元数据

- **frontend_status**: **None**（未实现）
- 与传统函数重载不同，显式重载声明使用 `overload` 关键字

#### 语法规则

1. **显式重载声明**必须使用 `overload` 关键字
2. 重载列表必须用 `{}` 包围
3. 必须至少有一个实现（有函数体）
4. 所有重载必须有相同的名称

#### 应用范围

显式重载声明可用于：
- **Functions**（包括命名空间中的函数）
- **Class methods**
- **Interface methods**
- **Constructors**

#### 示例

```typescript
// 命名空间中的函数重载
namespace Utils {
  overload function parse(x: string): number
  overload function parse(x: number[]): string

  function parse(x: string | string[]): string | number {
    if (typeof x === "string") {
      return parseInt(x, 10)
    }
    return x.join(",")
  }
}
```

#### 限制

- 必须使用 `overload` 关键字
- 不能与隐式重载混用
- 编译器需要在编译时确定调用哪个重载

**注意**：此特性当前状态为 **未实现**（frontend_status: None）

---

## Readonly Parameters

```typescript
function foo(arr: readonly number[]): void {
  console.log(arr[0])  // OK
  arr[0] = 5  // ERROR: readonly
}
```

---

## Important Notes

1. **Experimental features** may change or be removed
2. **Compiler support** varies by feature
3. **Check `frontend_status`** in specification for implementation status
4. **FixedArray<T>** requires concrete type `T` (not type parameter)
