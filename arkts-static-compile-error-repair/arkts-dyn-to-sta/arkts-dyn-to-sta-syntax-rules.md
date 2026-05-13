# ArkTS-Sta语法迁移规则

ArkTS-Sta在引入了静态类型系统、增强的并发能力的同时，也引入了与ArkTS-Dyn在语法和语义上的一部分差异。本文罗列了所有在ArkTS-Sta中限制使用的ArkTS-Dyn特性，并提供了重构代码的建议。


## 限制void类型的使用场景

**规则：** `arkts-limited-void-type`

**规则解释：**

在ArkTS-Sta中，`void`不可用于类型断言、赋值、入参、值传递等场景，只能用于：

- 函数、方法的单独返回类型；

- 泛型参数。

**变更原因：**

在ArkTS-Dyn中，`void`类型可用于类型声明、类型断言、函数返回类型、泛型参数等场景。

在ArkTS-Sta中，对`void`类型的语义进行了约束，限制其使用场景以增强类型安全性。

**适配建议：**

视场景改为undefined或不做修改，不能作为值传递。

**示例：**

函数、方法单独返回void类型无需修改；函数、方法返回void联合类型需要改为undefined。

ArkTS-Dyn

```typescript
function foo1(): void { };
function foo2(): void | number { };
class TestClass {
  a: () => void = () => { };
  b: () => void | string = () => { };
}
```

ArkTS-Sta

```typescript
function foo1(): void { };
function foo2(): undefined | number { return undefined }; // 联合类型里的void需要改为undefined
class TestClass {
  a: () => void = () => { };
  b: () => undefined | string = () => { }; // 联合类型里的void需要改为undefined
}
```

## 不支持void操作符

**规则：** `arkts-no-void-operator`

**规则解释：**

ArkTS-Sta不支持void操作符获取undefined。

**变更原因：**

在ArkTS-Sta中，undefined是关键字，不能用作变量名称，因此无需使用void操作符获取undefined。

**适配建议：**

使用IIFE（立即执行函数表达式）来执行运算符的表达式，并返回undefined。

**示例：**

ArkTS-Dyn
```typescript
let s = void 'hello';
console.info(s);  // output: undefined

let a = 5;
let b = void (a + 1);

function logValue(value: string | undefined) {
  console.info(value);
}
logValue(void 'data');

let fn = () => void 0;
```

ArkTS-Sta
```typescript
(() => {
    'hello'
    return undefined;
})()

let a = 5;
let b = (() => {
    a + 1;
    return undefined;
})();  // 替换为 IIFE

let logValue = ((() => {
    'data';
    return undefined;
})());  // 替换为 IIFE

let fn = () => undefined;  // 直接返回 `undefined`
```

## 限定使用字面量类型

**规则：** `arkts-limited-literal-types`

**规则解释：**

ArkTS-Sta不支持数字字面量类型和布尔字面量类型。

**变更原因：**

ArkTS-Sta提供更细化的数值类型供开发者选择，关注数值范围而非特定数字值，同时简化代码，避免歧义，不引入复杂数值字面量类型语法。

**适配建议：**

请使用number和boolean类型替代字面量类型。

**示例：**

ArkTS-Dyn
```typescript
let n1: 1 = 1;
let n2: 0.1 = 0.1;
let f: true = true;

function getOne(): 1 {
  return 1;
}
function isAvailable(): true {
  return true;
}

function setFlag(flag: true) {
  console.info(flag.toString());
}
function setPrecision(precision: 0.1) {
  console.info(precision.toString());
}

interface Config {
  readonly enable: true;
  readonly threshold: 100;
}
```

ArkTS-Sta
```typescript
let n1: int = 1;
let n2: number = 0.1;
let f: boolean = true;

function getOne(): int {
  return 1;
}
function isAvailable(): boolean {
  return true;
}

function setFlag(flag: boolean) {
  console.info(flag);
}
function setPrecision(precision: number) {
  console.info(precision);
}

interface Config {
  readonly enable: boolean;
  readonly threshold: int;
}
```

## 增加数组越界运行时检查

**规则：** `arkts-runtime-array-check`

**规则解释：**

ArkTS-Sta会对数组索引的合法性进行运行时检查。

**变更原因：**

为了保证类型安全，ArkTS-Sta在校验索引的合法性后访问数组元素。

**适配建议：**

在访问数组前，必须对索引值进行校验。

**示例：**

ArkTS-Dyn

```typescript
let arr: Object[] = [];
arr[0] = arr;
```

ArkTS-Sta

```typescript
let arr: Object[] = new Array<Object>(1);
arr[0] = arr;
```

## 元组和数组是两种不同类型

**规则：** `arkts-no-tuples-arrays`

**规则解释：**

ArkTS-Sta中数组和元组是不同的类型，元组不支持Array拥有的接口和属性。

**变更原因：**

ArkTS-Sta中数组和元组是不同的类型，运行时使用元组类型可以获得更好的性能。

**适配建议：**

不要使用数组类型标注元组，而应正确使用对象类型。

**示例：**

ArkTS-Dyn

```typescript
const tuple1: [number, number, boolean] = [1, 3.14, true];
const array: (number | boolean) [] = tuple1;

const tuple2: Array<number | boolean> = [1, 3.14, true]; // 违反规则

function getTuple(input: (number | boolean)[]): (number | boolean)[] { // 违反规则
  return input;
}

getTuple([1, 3.14, true]); // 传入元组

type Point = (number | boolean)[]; // 违反规则
const p: Point = [3, 5, true];

let a: [number, string] = [1, "a"];
console.info("length=" + a.length); // 可以通过.length获取元组长度
```

ArkTS-Sta

```typescript
const tuple1: [number, number, boolean] = [1, 3.14, true];
const array: [number, number, boolean] = tuple1;

const tuple2: [number, number, boolean] = [1, 3.14, true]; // 正确使用元组

function getTuple(input: [number, number, boolean]): [number, number, boolean] { // 正确使用元组
  return input;
}

getTuple([1, 3.14, true]);

type Point = [number, number, boolean]; // 使用元组
const p: Point = [3, 5, true];

let a: [number, string] = [1, "a"];
console.info("length=" + 2); // 元组不支持.length接口，元组长度固定，直接输入长度
```


## 不支持正则表达式字面量

**规则：** `arkts-no-regexp-literals`

**规则解释：**

ArkTS-Sta不支持正则表达式字面量。

**变更原因：**

ArkTS-Sta是静态类型语言，不支持正则表达式字面量，使用严格的类型来定义正则。

**适配建议：**

使用RegExp类代替正则表达式字面量。

**示例：**

ArkTS-Dyn

```typescript
let regex1: RegExp = /bc*d/;
let regex2 = /\d{2,4}-\w+/g; // 违反规则
function matchPattern(str: string) {
  return str.match(/hello\s+world/i); // 违反规则
}

let text = "Hello world!";
let result = text.replace(/world/, "ArkTS"); // 违反规则

let items = "apple,banana, cherry".split(/\s*,\s*/); // 违反规则
```

ArkTS-Sta

```typescript
let regex1: RegExp = new RegExp('bc*d');
let regex2 = new RegExp('\\d{2,4}-\\w+', 'g'); // 使用 `RegExp` 类
function matchPattern(str: string) {
  let regex = new RegExp('hello\\s+world', 'i'); // 使用 `RegExp`
  return str.match(regex);
}

let text = "Hello world!";
let regex3 = new RegExp('world'); // 使用 `RegExp` 类
let result = text.replace(regex3, "ArkTS");

let regex4 = new RegExp('\\s*,\\s*'); // 使用 `RegExp`
let items = "apple,banana, cherry".split(regex4);
```

## 不支持为函数增加属性

**规则：** `arkts-no-func-props`

**规则解释：**

ArkTS-Sta不支持在函数上动态添加属性。

**变更原因：**

ArkTS-Sta是静态类型语言，不支持在函数，方法上动态增加属性；name属性可访问，不可修改。

**适配建议：**

使用类来封装函数和属性。

**示例：**

ArkTS-Dyn

```typescript
// 场景1，通过function关键字定义的函数
function foo(path: string): void {
  console.info(path);
}
foo.baz = 1; // ArkTS-Sta不支持function增加属性

// 场景2，箭头函数
const arrowFunc = (path: string) => {
  console.info(path);
}
arrowFunc.bar = 2; // ArkTS-Sta不支持function增加属性
```

ArkTS-Sta
```typescript
// ArkTS-Sta只能访问name属性
console.info(foo.name);
console.info(arrowFunc.name);

// ArkTS-Sta使用类封装属性
class T1 {	 
  static foo(path: string): void {	 
    console.info(path);	 
  } 

  static baz: number = 2; 
} 

T1.foo("example"); 
console.info(T1.baz);
```

## 不支持TS装饰器

**规则：** `arkts-no-ts-decorators`

**规则解释：**

ArkTS-Sta不支持通过自定义装饰器动态改变类、方法、属性或函数参数。

**变更原因：**

由于自定义装饰器需要动态改变类、方法、属性，而ArkTS-Sta是静态类型语言，所以不支持自定义装饰器。

## 类实现接口时，不能用类方法替代对应interface属性

**规则：** `arkts-no-method-overriding-field`

**规则解释：**

在ArkTS-Sta中，类在实现接口时，lambda属性和方法不能混用。即不能用方法实现属性，也不能用属性实现方法。

**变更原因：**

在ArkTS-Dyn中，方法类型与函数属性类型兼容，类实现接口时可以混用。

在ArkTS-Sta中，属性和方法有本质区别，函数属性类型与方法类型不再兼容，因此不支持这种写法。

**适配建议：**

实现接口时，不要混用lambda属性和方法，确保实现与声明保持一致。

**示例：**

ArkTS-Dyn

```typescript
interface Person {
  cb1: () => void;
  cb2(): void;
}
class Student implements Person {
  cb1() { }          // 用方法实现lambda属性，ArkTS-Sta编译错误
  cb2:() => void = () => {}   // 用lambda属性实现方法，ArkTS-Sta编译错误
}
```

ArkTS-Sta

```typescript
interface Person {
  cb1: () => void;
  cb2();
}
class Student implements Person {
  cb1: () => void = () => { }  // 修改为lambda属性，与声明保持一致
  cb2() { }     // 修改为方法，与声明保持一致
}
```

## 限定switch语句中case语句类型

**规则：** `arkts-switch-expr`

**规则解释：**

ArkTS-Sta的switch表达式类型只能为number、string、enum。

**变更原因：**

提高代码可读性和执行性能。

**适配建议：**

使用number、string、enum作为switch表达式类型。

**示例：**

ArkTS-Dyn

```typescript
let isTrue: boolean = Boolean(1);
switch (isTrue) {
  case true:
    console.info('It\'s true');
    break;
  case false:
    console.info('It\'s false');
    break;
}

interface IObj {
  value: number
}

const obj: IObj = { value: 1 };
switch (obj) {
  case { value: 1 } as IObj:
    console.info('Matched');
    break;
}

const arr = [1, 2, 3];
switch (arr) {
  case [1, 2, 3]:
    console.info('Matched');
    break;
}
```

ArkTS-Sta

```typescript
const isTrue = 'true';
switch (isTrue) {
  case 'true':
    console.info('It\'s true');
    break;
  case 'false':
    console.info('It\'s false');
    break;
}

const objValue = 1; // 仅存储值
switch (objValue) {
  case 1:
    console.info('Matched');
    break;
}

const arrValue = '1,2,3'; // 变成字符串
switch (arrValue) {
  case '1,2,3':
    console.info('Matched');
    break;
}
```

## 不支持lazy关键字

**规则：** `arkts-no-lazy-import`

**规则解释：**

ArkTS-Sta不需要lazy关键字。

**变更原因：**

ArkTS-Sta默认支持懒加载，无需使用lazy关键字。

**适配建议：**

移除lazy关键字。

**示例：**

ArkTS-Dyn

```typescript
// file1.ets
let a='a';
let b='b';
let c='c';
export {a,b,c};

// file2.ets
import lazy { a } from './file1';
import lazy { b, c } from './file1'; // 违反规则
```

ArkTS-Sta

```typescript
// file1.ets
let a='a';
let b='b';
let c='c';
export {a,b,c};

// file2.ets
import { a } from './file1';
import { b, c } from './file1'; // 移除lazy
```

## 不支持globalThis

**规则：** `arkts-no-globalthis`

**规则解释：**

ArkTS-Sta不支持globalThis。

**变更原因：**

ArkTS-Sta不支持动态更改对象布局，因此不支持全局作用域和globalThis。

**示例：**

ArkTS-Dyn

```typescript
// globalThis里设置abc
globalThis.abc = 123;

// 从globalThis引用'abc'
const x: number = globalThis.abc;
```

## 不支持将类作为对象

**规则：** `arkts-no-classes-as-obj`

**规则解释：**

在ArkTS-Sta中，不支持将class用作对象。

**变更原因：**

在ArkTS-Sta中，class声明的是一个新的类型，而不是一个值。因此，不支持将class用作对象，例如赋值给变量。

**示例：**

ArkTS-Dyn

```typescript
class MyClass {
  constructor() {
  }

  static test: string = "test";
}
let obj = MyClass; // obj是类型，并非对象
console.info(MyClass.test); // 输出：test
console.info((MyClass as object)['test']); // 输出：test
```

## 不支持Structural Typing

**规则：** `arkts-no-structural-typing`

**规则解释：**

ArkTS-Sta不支持Structural Typing（结构化类型系统），Structural Typing是一种类型系统，其类型兼容性基于类型的实际结构而非声明名称。例如，两个类的属性和方法完全相同，即使名称不同，也被认为是同一个类型，可以互相赋值。

**适配建议：**

自行添加类型转换方法。

**示例：**

ArkTS-Dyn

```typescript
// 类型定义
class A {
  v: number = 0;
}

class B {
  v: number = 0;
}

class C<T> {
  u?: T
}

// 场景1，类型转换
let a = new B() as A;
// 场景2，泛型
let b: C<B> = new C<A>();
// 场景3，返回类型
let func = (): A => {
  return new B();
}
```

ArkTS-Sta

NA

## 不支持类TS重载

**规则：** `arkts-no-ts-overload`

**规则解释：**

ArkTS-Sta不支持TS-like的重载。

**变更原因：**

重载时使用不同的函数体可以提高执行效率。

**适配建议：**

重载时分别使用不同的函数体。

**示例：**

ArkTS-Dyn

```typescript
function foo(): void;

function foo(x: string): void;

function foo(x?: string): void {
  console.info(x);
}

class A {
  public foo(): void;

  public foo(x: string): void;  

  public foo(x?: string): void {  
    console.info(x);
  }
}
```

ArkTS-Sta

```typescript
function foo(x?: string): void {  // ArkTS-Sta中声明与实现一一对应，删除多余声明
  console.info(x);
}

class A {
  public foo(x?: string): void {  // ArkTS-Sta中声明与实现一一对应，删除多余声明
    console.info(x);
  }
}
```

## enum/class/interface的属性/方法名称须使用合法标识符

**规则：** `arkts-identifiers-as-prop-names`

**规则解释：**

ArkTS-Sta不支持将字符串作为class、interface、enum等属性或元素的名称，仅支持合法标识符作为属性。

**变更原因：**

在ArkTS-Sta中，为了增强对边界场景的约束，对象的属性名不能使用数字或字符串。

**适配建议：**

将属性名从字符串改为标识符。

**示例：**

ArkTS-Dyn

```typescript
enum A{
 'red' = '1'
}
```

ArkTS-Sta

```typescript
enum A{
  red = '1'
}
```

## 创建泛型实例需要类型实参

**规则：** `arkts-no-inferred-generic-params`

**规则解释：**

在ArkTS-Sta中，创建泛型实例时需要指定类型实参。

**变更原因：**

ArkTS-Sta遵循空安全，未指定泛型类型实参时，创建实例时无法明确元素或属性类型。

**适配建议：**

创建泛型实例时指定类型实参。

**示例：**

ArkTS-Dyn

```typescript
// 类型定义
class A<T> {
  constructor(value: T) {
  }
}
class B {
  static get<T>(value:T): string {
    return 'res';
  }
}

let a = new A(42); // 可省略泛型类型
let b = B.get('param');  // 可省略泛型类型
```

ArkTS-Sta

```typescript
// 类型定义
class A<T> {
  constructor(value: T) {
  }
}
class B {
  static get<T>(value:T): string {
    return 'res';
  }
}

let a = new A<number>(42); // 创建泛型实例，需要显式指定类型
let b = B.get('param');  // 调用泛型函数，可省略泛型类型
```

## 不支持[]访问对象属性

**规则：** `arkts-no-props-by-index`

**规则解释：**

不能使用[]的方式动态访问object类型对象的属性。

**变更原因：**

在ArkTS-Sta中，对象结构在编译时已确定。为避免运行时错误并提升性能，不能使用[]方式动态访问object类型对象的属性。

**适配建议：**

使用点访问符代替[]。

**示例：**

ArkTS-Dyn

```typescript
interface Person {
  name: string;
  age: number;
}

function foo(u: object) {
  u['key'];
}

const person: Person = { name: "Alice", age: 30 };
console.info((person as object)['name']);

const data: object = JSON.parse('{ "name": "Alice" }');
console.info(data['name']);
```

ArkTS-Sta

```typescript
interface Person {
  name: string;
  age: number;
}

function foo(m: Map<string, Object>) {
  m.get('key'); // 使用 `Map`
}

const person: Person = {name: 'John',age: 30};
console.info(person.name); // 直接使用 `.` 访问

class UserData {
  name?: string;
}
const data =  JSON.parse<UserData>('{ "name": "Alice" }', Type.from<UserData>())!;
console.info(data.name); // 直接使用点访问符
```

## 对象字面量只包含属性不包含方法

**规则：** `arkts-obj-literal-props`

**规则解释：**

ArkTS-Sta中不支持在对象字面量中定义方法。

**变更原因：**

静态语言中，类的方法被所有实例共享，无法通过对象字面量重新定义。

**适配建议：**

使用属性赋值方式。

**示例：**

ArkTS-Dyn

```typescript
class A {
  foo: () => void = () => {
  }
}

let a: A = {
  foo() {
    console.info('hello');
  }
}

interface Person {
  sayHello: () => void;
}

let p: Person = {
  sayHello() {
    console.info('Hi');
  }
};
```

ArkTS-Sta

```typescript
class A {
  foo: () => void = () => {
  }
}

let a: A = {
  foo: () => { // 使用属性赋值方式
    console.info('hello')
  }
}

interface Person {
  sayHello: () => void;
}

let p: Person = {
  sayHello: () => { // 使用属性赋值方式
    console.info('Hi');
  }
};
```

## 类的静态属性需要有初始值

**规则：** `arkts-class-static-initialization`

**规则解释：**

在ArkTS-Sta中，为了遵循null-safety（空安全），需要为属性赋上初始值。

**变更原因：**

ArkTS-Sta遵循null-safety（空安全），需要为类的静态属性赋初始值（具有默认值的类型除外）。

**适配建议：**

为静态属性赋初始值。

**示例：**

ArkTS-Dyn

```typescript
class O {
}

class A {
  static o: O;
}

class B {
  static count: number;
}

interface IConfig {
  theme: string;
}

```

ArkTS-Sta

```typescript
class O {
}

class A {
  static o: O = new O(); // 提供初始值
}

class B {
  static count: number = 1; // 提供初始值
}
```

## `Function`类型的调用方式与Typescript不同

**规则：** `arkts-no-ts-like-function-call`

**规则解释：**

ArkTS-Dyn中`Function`类型可以直接用括号调用。

ArkTS-Sta中`Function`类型的调用方式与Typescript不同，需要使用`unsafeCall`方法调用。

**变更原因：**

ArkTS-Sta对函数类型进行严格编译期检查，要求函数返回类型严格定义。`Function`对象必须通过`unsafeCall`调用后转换类型，以确保类型安全，替代ArkTS-Dyn中的括号调用。

**适配建议：**

使用`unsafeCall`方法代替括号调用`Function`类型。

**示例：**

ArkTS-Dyn

```typescript
let fn: Function = (): number => { return 11 };
let res: number = fn();
```

ArkTS-Sta

```typescript
let fn: Function = (): number => { return 11 };
let res: number = fn.unsafeCall() as number;
```

## 不支持可选方法

**规则：** `arkts-optional-methods`

**规则解释：**

ArkTS-Sta不支持类中的可选方法。

**变更原因：**

在ArkTS-Sta中，类的方法由所有实例共享。增加可选方法支持会增加开发者判断空值的成本，影响性能。

**适配建议：**

用可选属性代替可选方法。

**示例：**

ArkTS-Dyn

```typescript
interface InterfaceA {
  aboutToDisappear?(): void;
}
class ClassA {
  aboutToDisappear?(): void {};
}
```

ArkTS-Sta

```typescript
interface InterfaceA {
  aboutToDisappear?: () => void;
}
class ClassA {
  aboutToDisappear?: () => void = () => {};
}
```

## namespace内方法不能重名

**规则：** `arkts-no-duplicate-function-name`

**规则解释：**

在ArkTS-Sta中，相同namespace中的方法不能重名。

**变更原因：**

由于ArkTS-Sta中会将名称相同的namespace合并成一个namespace，同名方法会导致冲突。

**适配建议：**

相同namespace中的方法不能重名。

**示例：**

ArkTS-Dyn

```typescript
namespace A {
  function foo() {
    console.info('test1');
  }
}

namespace A {
  function foo() {
    console.info('test2');
  }
}
```

ArkTS-Sta

```typescript
namespace A {
  function foo1() {
    console.info('test1');
  }
}

namespace A {
  function foo2() {
    console.info('test2'); // 修改函数名称，避免命名冲突
  }
}
```

## 不支持tagged templates

**规则：** `arkts-no-tagged-templates`

**规则解释：**

ArkTS-Sta不支持Tagged templates（标签模板字符串）。

**变更原因：**

ArkTS-Sta规范函数调用方式，支持字符串相加，但不支持Tagged templates（标签模板字符串）。

**示例：**

ArkTS-Dyn

```typescript
function myTag(strings: TemplateStringsArray, value: string): string {
  return strings[0] + value.toUpperCase() + strings[1];
}

const name = 'john';
const result1 = myTag`Hello, ${name}!`;
```

## 不支持确定赋值断言

**规则：** `arkts-no-definite-assignment`

**规则解释：**

ArkTS-Sta不支持确定赋值断言，例如：`let v!: T`。

**变更原因：**

ArkTS-Sta语法层面不支持。

**适配建议：**

修改声明方式。

**示例：**

ArkTS-Dyn

```typescript
let x!: number; // 提示：在使用前将x初始化

initialize();

function initialize() {
  x = 10;
}

console.info('x = ' + x);
```

ArkTS-Sta

```typescript
function initialize(): number {
  return 10;
}

let x: number = initialize();

console.info('x = ' + x);
```

## 不支持逻辑赋值运算

**规则：** `arkts-unsupport-operator`

**规则解释：**

ArkTS-Sta暂不支持`&&=`、`||=`、`??=`这三种逻辑赋值运算符。

**变更原因：**

语言层面暂不支持`&&=`、`||=`、`??=`，但是支持`&=`、`|=`、`?=`这类逻辑赋值运算符。

**适配建议：**

开发者自行替换为运算后赋值的写法，如：`x &&= y`替换为`x = x && y`。

**示例：**

ArkTS-Dyn

```typescript
let a = 1;
a &&= 2;    // 结果: 2，ArkTS-Sta暂不支持
a ||= 3;   // 结果: 2，ArkTS-Sta暂不支持
a ??= 4;  // 结果: 2，ArkTS-Sta暂不支持
```

ArkTS-Sta

```typescript
let a = 1;
a = a && 2;   // 结果: 2
a = a || 3;   // 结果: 2
a = a ?? 4;   // 结果: 2
```

## 非十进制bigint字面量

**规则：** `arkts-only-support-decimal-bigint-literal`

**规则解释：**

ArkTS-Sta暂不支持非十进制bigint字面量。

**变更原因：**

语言层面暂不支持。

**适配建议：**

开发者自行替换为BigInt()函数。

**示例：**

ArkTS-Dyn

```typescript
let a1: bigint = 0xBAD3n;  // 十六进制字面量，ArkTS-Sta暂不支持
let a2: bigint = 0o777n;   // 八进制字面量，ArkTS-Sta暂不支持
let a3: bigint = 0b101n;  // 二进制字面量，ArkTS-Sta暂不支持
```

ArkTS-Sta

```typescript
let a1: bigint = BigInt(0xBAD3);
let a2: bigint = BigInt(0o777);
let a3: bigint = BigInt(0b101);
```

## 数值类型和bigint类型的比较

**规则：** `arkts-numeric-bigint-compare`

**规则解释：**

ArkTS-Sta暂不支持数值类型和bigint类型的比较。

**变更原因：**

语言层面暂不支持。

**适配建议：**

开发者需将值转换为BigInt类型再进行比较。

**示例：**

ArkTS-Dyn

```typescript
let n1: number = 123;
let n2: bigint = 456n;

n1 <= n2;   // 编译通过
n1 == n2;   // 编译失败
n1 >= n2;   // 编译通过
```

ArkTS-Sta

```typescript
let n1: number = 123;
let n2: bigint = 456n;

BigInt(n1) <= n2;
BigInt(n1) == n2;
BigInt(n1) >= n2;
```

## 不支持空数组/稀疏数组 

**规则：** `arkts-no-sparse-array`

**规则解释：**

ArkTS-Sta要求数组元素类型明确（显式声明类型或可通过上下文推导类型），禁止稀疏存储（避免内存浪费），且不允许undefined空位（确保空值安全）。

**变更原因：**

1. ArkTS-Sta遵循静态类型，如果空数组无法根据上下文推导出元素类型，会导致编译错误。

2. ArkTS-Sta的数组是连续存储的，使用空位（如 [1, , , 2]）会浪费内存。

3. ArkTS-Sta遵循空值安全，无法使用默认undefined表示空缺。

**适配建议：**

为数组标注合适的类型，不使用具有空洞的数组。

**示例：**

ArkTS-Dyn

```typescript
let a = []; // ArkTS-Sta，编译错误，需要从上下文中推导数组类型
let b = [1, , , 2]; // 不支持数组中的空位
b[1];  // undefined 
```

ArkTS-Sta

```typescript
let a: number[] = [];  // 支持，ArkTS-Sta上可以从上下文推导出类型
let b = [1, undefined, undefined, 2];
```

## 智能类型差异

**规则：** `arkts-no-ts-like-smart-type`

**规则解释：**

在ArkTS-Sta中，线程共享对象在做[智能转换](#智能转换)时会表现的与ArkTS-Dyn不一致。

**变更原因：**

在ArkTS-Sta中，由于线程共享对象在多线程中使用，编译器在做类型推导和分析时需要考虑并发场景下变量类型/值的变化。在ArkTS-Dyn中支持全局变量、局部变量、函数参数和对象属性的智能转换，可以使用逻辑运算符、instanceof和typeof操作符进行类型收窄来触发智能转换。而在ArkTS-Sta中，只支持局部变量和函数参数的智能转换，只可以使用逻辑运算符和instanceof操作符进行类型收窄来触发智能转换。

**适配建议：**

要避免对全局变量和对象属性进行智能转换，避免使用typeof操作符进行类型收窄。

**示例：**

ArkTS-Dyn

```typescript
class A {
  a: number = 1.0;
}

class B {
  b: A | null = new A();
}

let globalA: A | null = new A();

function fun1() {
  if (globalA != null) {
    globalA.a = 2.0; // smart type，全局变量a的类型收窄为A
  }
}

function fun2() {
  let aObj: A | null = new A();
  if (aObj != null) {
    aObj.a = 2.0; // smart type，局部变量a的类型收窄为A
  }
}

function fun3(aObj: A | null) {
  if (aObj != null) {
    aObj.a = 2.0; // smart type，函数参数a的类型收窄为A
  }
}

function fun4() {
  let bObj = new B();
  if (bObj.b != null) {
    bObj.b.a = 2.0; // smart type，对象属性的类型收窄
  }
}

function fun5() {
  let aObj: A | null = new A();
  if (aObj instanceof A) {
    aObj.a = 2.0; // smart type，基于instanceof的局部变量a的类型收窄为A
  }
}

function fun6(aObj: string | null) {
  if (typeof aObj === 'string') {
    aObj = '2.0'; // smart type，基于typeof的函数参数a的类型收窄为A
  }
}
```

ArkTS-Sta

```typescript
class A {
  a: number = 1.0;
}

class B {
  b: A | null = new A();
}

let globalA: A | null = new A();

function fun1() {
  (globalA as A).a = 2.0; // 使用as断言明确类型，避免智能转换
}

function fun2() {
  let aObj: A | null = new A();
  if (aObj != null) {
    aObj.a = 2.0; // smart type，局部变量a的类型收窄为A
  }
}

function fun3(aObj: A | null) {
  if (aObj != null) {
    aObj.a = 2.0; // smart type，函数参数a的类型收窄为A
  }
}

function fun4() {
  let bObj = new B();
  (bObj.b as A).a = 2.0; // 使用as断言明确类型，避免智能转换
}

function fun5() {
  let aObj: A | null = new A();
  if (aObj instanceof A) {
    aObj.a = 2.0; // smart type，基于instanceof的局部变量a的类型收窄为A
  }
}

function fun6(aObj: string | null) {
  if (aObj instanceof string) {
    aObj = '2.0'; // 将typeof类型操作符改为instanceof操作符
  }
}
```

## 数组/元组类型在继承关系中遵循不变性原则

**规则：** `arkts-array-type-immutable`

**规则解释：**

在ArkTS-Sta中，数组在继承关系中遵循不变性原则，会通过编译时检查保证类型安全。

**变更原因：**

在ArkTS-Sta中，数组在继承关系中遵循不变性原则，编译时检查确保类型安全，将潜在的运行时错误提前到编译期，避免运行时失败，提高执行性能。

**适配建议：**

避免将不同类型的数组互相赋值。

**示例：**

ArkTS-Dyn

```typescript
class A {
  a: number = 0;
}

class B {
  b: number = 0;
}

let arr1: A[] = [new A()];
let arr2: (A | B)[] = arr1;   // ArkTS-Sta编译错误
```

ArkTS-Sta

```typescript
class A {
  a: number = 0;
}

class B {
  b: number = 0;
}

let arr1: [ A | B ] = [new A()];
let arr2: [ A | B ] = arr1;  // 需要相同类型的元组
```

## 默认参数必须放在必选参数之后

**规则：** `arkts-default-args-behind-required-args`

**规则解释：**

在ArkTS-Sta中，函数、方法及lambda表达式的默认参数必须放在必选参数之后。

**变更原因：**

将默认参数置于必选参数前没有实际意义，开发者仍需为每个默认参数提供值。

**适配建议：**

默认参数放在必选参数之后。

**示例：**

ArkTS-Dyn

```typescript
function add(left: number = 0, right: number) { 
  return left + right;
}
```

ArkTS-Sta

```typescript
function add(left: number, right: number = 0) {
  return left + right;
}
```

## Enum不可以通过索引访问成员

**规则：** `arkts-enum-no-props-by-index`

**规则解释：**

ArkTS-Sta强化枚举静态类型约束（运行时保留类型信息），禁止通过索引访问枚举成员。

**适配建议：**

通过枚举的API来实现对应功能。

**示例：**

ArkTS-Dyn

```typescript
enum TEST {
  A,
  B,
  C
}

TEST['A'];       // ArkTS-Sta上不支持这种语法
TEST[0];    // ArkTS-Sta上不支持这种语法
```

ArkTS-Sta

```typescript
enum TEST {
  A,
  B,
  C
}

TEST.A;          // 使用点操作符或者enum的值
TEST.A.getName();  // 使用enum对应的方法获取enum的key
```

## 对象没有constructor

**规则：** `arkts-obj-no-constructor`

**规则解释：**

ArkTS-Sta不支持通过constructor获取类型信息。

**变更原因：**

ArkTS-Sta支持天然共享的能力，运行时需要确定类型信息，实现上不再是基于原型的语言，而是基于class的语言。

**适配建议：**

使用反射接口获取类型。

**示例：**

ArkTS-Dyn

```typescript
class A {}
let a = new A().constructor;   // ArkTS-Sta上编译错误
```

ArkTS-Sta

```typescript
class A {}
let a = new A();
let cls = Type.of(a); 
```

## 子类有参构造函数需要显式定义，且必须调用父类的构造函数

**规则：** `arkts-subclass-must-call-super-constructor-with-args`

**规则解释：**

ArkTS-Sta禁止隐式传递参数，子类有参构造函数需要显式定义，且必须调用父类的构造函数。

**变更原因：**

ArkTS-Dyn在运行时不对函数调用进行检查，并使用arguments机制获取所有参数并传入父类构造函数。

ArkTS-Sta不支持arguments机制，在编译时会对函数参数的个数和类型进行检查，以确保程序的安全性和正确性。子类显式定义有参构造函数，显式调用父类构造函数，可以避免继承二义性问题。

**适配建议：**

按规则声明对应的有参构造函数。

**示例：**

ArkTS-Dyn

```typescript
class A {
  constructor(a: number) {}
}
class B extends A {}       // ArkTS-Sta上编译报错
let b = new B(123);
```

ArkTS-Sta

```typescript
class A {
  constructor(a: number) {}
}
class B extends A {
  constructor(a: number) {
    super(a)
  }
}
let b = new B(123);
```

## 不支持超大数字字面量

**规则：** `arkts-no-big-numeric-literal`

**规则解释：**

ArkTS-Sta禁止超出int/long/double范围的数字字面量（编译报错），以避免隐式转换的性能损耗和浮点精度损失风险。

**适配建议：**

数字字面量和具体的数值类型相匹配。

**示例：**

ArkTS-Dyn

```typescript
let s = 1000000000000000000000000000000000000; // 在ArkTS-Dyn中，该值会被转换为浮点形式数据，而ArkTS-Sta中则会导致编译错误。
let t = 1E+309;                               // 在ArkTS-Dyn中，该值会被转换为Infinity，而在ArkTS-Sta中则会导致编译错误。
```

ArkTS-Sta

```typescript
let s = 1000000000000000000000000000000000000.0; // ok，浮点形式数据
let t = Infinity;                                // ok，值为Infinity
```

## 不能将超出枚举范围的值赋值给枚举类型的变量

**规则：** `arkts-out-of-enum-index`

**规则解释：**

ArkTS-Sta中不能将超出枚举范围的值赋值给枚举类型的变量。

**变更原因：**

ArkTS-Sta采用类型安全的枚举设计，编译器执行严格的编译期值域检查，杜绝非法枚举赋值。枚举值为编译期常量，任何运行时越界赋值将触发类型错误，保障代码健壮性。

**适配建议：**

没有直接的替代写法，建议使用类或容器等结构实现。

**示例：**

ArkTS-Dyn

```typescript
enum T {
  A = 0,
  B = 1,
  C = 2
}

let num: number = 123;

let t1: T = 0;
let t2: T = -1;
let t3: T = num;
```

ArkTS-Sta

NA

## 不支持不定长的元组类型

**规则：** `arkts-no-unfixed-len-tuple`

**规则解释：**

ArkTS-Sta上不支持可变元组。

**变更原因：**

ArkTS-Sta不支持可变元组，以保证类型安全和提高执行性能。

**适配建议：**

使用数组代替可变元组。

**示例：**

ArkTS-Dyn

```typescript
const s: [string, ...boolean[]] = ['', true];
```

ArkTS-Sta

```typescript
const s: (string | boolean)[] = ['', true];
```

## 类实例不支持关系表达式

**规则：** `arkts-no-class-instance-relational-expression`

**规则解释：**

ArkTS-Sta限制关系表达式仅适用于基本类型（数值、字符串、布尔、枚举），不支持对象比较。

**变更原因：**

1. 在ArkTS-Sta中，为确保类型安全，关系表达式操作符仅限于数值、字符串、布尔和枚举类型，以避免隐式转换导致的非预期异常。

2. 对象的比较缺乏默认语义，会破坏语言的一致性。

**适配建议：**

通过方法或属性来比较对象。

**示例：**

ArkTS-Dyn

```typescript
class A {
  valueOf () {
    return 3;
  }
}

class B {
  valueOf () {
    return 4;
  }
}

let a = new A();
let b = new B();
console.info('a<b:', a < b);
```

ArkTS-Sta

```typescript
class A {
  valueOf () {
    return 3;
  }
}

class B {
  valueOf () {
    return 4;
  }
}

let a = new A();
let b = new B();
console.info(a.valueOf() < b.valueOf());
```