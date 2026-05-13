# 入参checklist

# 1、TypedArray类型数据

 

| 类型              | 取值范围                                     | 检查项（边界、越界值）                                       | 测试点                        |
| ----------------- | -------------------------------------------- | ------------------------------------------------------------ | ----------------------------- |
| Int8Array         | -128~127                                     | -128、 127  -129、128                                        |                               |
| Uint8Array        | 0~255                                        | 0、255  -1、256                                              |                               |
| Uint8ClampedArray | 0~255                                        | 0、255  -1、256                                              | 超出范围的数据会限制在[0-255] |
| Int16Array        | -32768~32767                                 | -32768、32767  -32769、32768                                 |                               |
| Uint16Array       | 0~65535                                      | 0、65535  -1、65536                                          |                               |
| Int32Array        | -2147483648~2147483647                       | -2147483648、2147483647  -2147483649、2147483648             |                               |
| Uint32Array       | 0~4294967295                                 | 0、4294967295  -1、4294967296                                |                               |
| Float32Array      | -3.4E38 到 3.4E38 并且 1.2E-38 是最小的正数  | - 3.4028234663852886e38、3.4028234663852886e38  -3.5e38、3.5e38 |                               |
| Float64Array      | -1.8E308 到 1.8E308 并且 5E-324 是最小的正数 | -1.7976931348623157e308、1.7976931348623157e308  -1.8E308、1.8E308 |                               |
| BigInt64Array     | -263 ~ 263 - 1                               | -9223372036854775808n  9223372036854775807n     -9223372036854775809n  9223372036854775808n(263 ) |                               |
| BigUint64Array    | 0 到 264 - 1                                 | 0n  18446744073709551615n  18446744073709551616n(264 )       |                               |

# 2、TypedArray特殊值存储规则

| TypedArray类型    | 传入Infinity | 传入-Infinity | 传入NaN     |
| ----------------- | ------------ | ------------- | ----------- |
| Float32Array      | Infinity     | -Infinity     | NaN         |
| Float64Array      | Infinity     | -Infinity     | NaN         |
| Int8Array         | 0            | 0             | 0           |
| Uint8Array        | 0            | 0             | 0           |
| Int16Array        | 0            | 0             | 0           |
| Uint16Array       | 0            | 0             | 0           |
| Int32Array        | 0            | 0             | 0           |
| Uint32Array       | 0            | 0             | 0           |
| Uint8ClampedArray | 255          | 0             | 0           |
| BigInt64Array     | *TypeError*  | *TypeError*   | *TypeError* |
| BigUint64Array    | *TypeError*  | *TypeError*   | *TypeError* |

# 3、String类型数据

| 描述                                              | 检查项                                                       | 测试点                                                       |
| ------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| undefined                                         | undefined                                                    | 是否有报错                                                   |
| null                                              | null                                                         | 是否有报错                                                   |
| 空字符                                            | ""                                                           | 是否有报错                                                   |
| 特殊字符全量覆盖                                  | !"#$%&'()*+,-./:;<=>?@[\]^_`{\|}~                            | 特殊字符均可识别                                             |
| ASCII码全量覆盖（除制表符，制表符可以用循环生成） | !"#$%&'()*+,-./0123456789:;<=>?@ABCDEFGHIJKLMNOPQRSTUVWXYZ[\]^_`abcdefghijklmnopqrstuvwxyz{\|}~ | ascii码说有字符均可识别                                      |
| 特殊字符全量覆盖（2遍）                           | !!""##$$%%&&''(())**++,,--..//::;;<<==>>??@@[[\\]]^^__``{{\|\|}}~~ | 特殊字符连接起来可正常识别                                   |
| 特殊转移字符                                      | \a   \b   \f   \n   \r   \t   \v   \\   \'   \"   \?   \0   \ddd   \xhh | 转义字符正常识别，且与其ascii编码值对应  与预期结果相符合  \a 响铃  \b 退格  \f 换页  \n 换行  \r 回车  \t 水平制表  \v 垂直制表  \\ 反斜杠  \' 单引号  \" 双引号  \? 问号  \0 空字符  \ddd 八进制任意数字  \xhh 十六进制任意数字 |
| 表情符号以及其Unicode编码                         | 👆   👿   👀   💯   🎅   😼   🔧   💇   🤼‍♂️  🛢   🀄   🏴   \ud83d\udc46  \ud83d\udc7f  \ud83d\udc40  \ud83d\udcaf  \ud83c\udf85  \ud83d\ude3c  \ud83d\udd27  \ud83d\udc87   \ud83e\udd3c\u200d\u2642\ufe0f  \ud83d\udee2  \ud83c\udc04  \ud83c\udff4 | 表情符号以及其unicode编码是对应关系  查看表情符号是否与预期结果符合  👆 === \ud83d\udc46  👿 === \ud83d\udc7f  👀 === \ud83d\udc40  💯 === \ud83d\udcaf  🎅 === \ud83c\udf85  😼 === \ud83d\ude3c  🔧 === \ud83d\udd27  💇 === \ud83d\udc87  🤼‍♂️ === \ud83e\udd3c\u200d\u2642\ufe0f  🛢 ===\ud83d\udee2  🀄 === \ud83c\udc04  🏴 === \ud83c\udff4 |
| 非法unicode编码                                   | \udc04  \ud83d  \udff4                                       | 非法unicode编码是否会出现crash                               |
| 关键字                                            | "0"  "NaN" “”                                                | 关键字可识别，并且关键字结果稳定                             |
| treeString类型                                    | function init(size: number): string { // 构造超过size的字符串   let ans = '[';   while (ans.length < size) {    ans += '{"a":1},'; // 通过数组模式json拼接,每次增加长度9，treestring路径大约为size/9   }   ans += '{"a":1}]'; // json串结尾   return ans | 与正常string数据对比性能                                     |
| sliceString类型                                   | str = "{k1:value1,k2:value2}"  result =str.substring(0,str.length()-2);对result | 进行多次循环调用，看是否存在值发生变化的场景                 |
| 内存占用                                          | str =  "a".repeat(100000000); console.log(process.memoryUsage()) | 检查超大字符串的内存占用                                     |
| GC 行为                                           | 创建超大字符串后释放引用，观察内存是否回收                   | 检查垃圾回收是否正常处理大字符串                             |

# 4、number类型数据：

| 描述                    | 检查项                                                  |                                 |
| ----------------------- | ------------------------------------------------------- | ------------------------------- |
|                         | 0                                                       | 正常执行                        |
|                         | undefined                                               |                                 |
|                         | NaN                                                     | 正常执行                        |
|                         | -0                                                      | 正常执行                        |
| 正无穷                  | Infinity                                                | 正常执行                        |
| 负无穷                  | -Infinity                                               | 正常执行                        |
| double类型              | Math.floor(1.5)                                         | 正常执行                        |
| Number.MAX_VALUE        | 1.7976931348623157e+308  最大正数                       | 正常执行                        |
| Number.MIN_VALUE        | 5e-324   最小正数                                       | 正常执行                        |
| Number.EPSILON          | 2.220446049250313e-16   1和大于1的最小浮点数之间的差值  | 正常执行                        |
| Number.MAX_SAFE_INTEGER | Number能表示的最大安全整数（2^53  - 1）                 |                                 |
| byte                    | -128~127                                                | 根据情况看精度是否缺失，越界    |
| short                   | -32768  到 32767                                        | 根据情况看精度是否缺失，越界    |
| int                     | -2147483648  到 2147483647                              | 根据情况看精度是否缺失，越界    |
| long                    | -9223372036854775808  到 9223372036854775807            | 根据情况看精度是否缺失，越界    |
| float                   | ±1.40129846432481707e-45  到 ±3.40282346638528860e+38   | 根据情况看精度是否缺失，越界    |
| double                  | ±4.94065645841246544e-324  到 ±1.79769313486231570e+308 | 根据情况看精度是否缺失，越界    |
| char                    | 0 到  65535                                             | 根据情况看精度是否缺失，越界    |
| bigint值                | BigInt(0xdecafafecacefade)                              |                                 |
| double值                | 123.456                                                 |                                 |
| float                   | 0xcafebabe                                              |                                 |
| 16进制                  | 0x0102                                                  |                                 |
| 32进制                  | 0x01020304                                              |                                 |
| 8进制                   | 0x3                                                     |                                 |
| 指数运算符              | 2 ** 3 ->  8                                            |                                 |
| 科学计数法              | 1e3，2.5e-2                                             |                                 |
| 大整数                  | BigInt(9007199254740991n)                               | 使用n后缀声明，支持任意精度整数 |

# 5、boolean类型数据：

| 对             | true      |       |
| -------------- | --------- | ----- |
| 否             | false     |       |
| 常作为flase    | 0         | false |
| 常作为flase    | NaN       | false |
| 常作为flase    | ""        | false |
| 常作为flase    | null      | false |
| 常作为flase    | undefined | false |
| !+其他数据类型 | !'s'      | false |
| !+其他数据类型 | !0        | true  |

# 6、array类型数据：

| 类型                                            | 示例                                                         | 测试点                                       |
| ----------------------------------------------- | ------------------------------------------------------------ | -------------------------------------------- |
| 正常unit8Array数组                              | [72, 101,  108, 108, 111, 87, 111, 114, 108, 100, 49, 50, 51, 63] | 该数组为HelloWorld123?的unit8Array           |
| 包含多个0的场景数组                             | [72, 101,  108, 108, 111, 87, 111, 114, 108,0,0,0,0,0, 100, 49, 50, 51, 63] | 查看length长度是否正确                       |
| 包含负数的Array数组转成unit8Array\unit16Array…… | [72, 101,  108, 108, 111, 87, -111, 114, 108, 100, -49, 50, 51, -63] | 与正数的应该是一样的                         |
| 特殊数组()                                      | const arr =[]  arr["abc"] = 111  arr["aaa"] = 222            | 查看这种不按照数字坐标的数组是否可以正常处理 |
| array中包含number转成typedArray                 | number类型数据                                               |                                              |
| 包含NaN/Infinity的数组                          | [72, 101,  NaN, Infinity, 108, 111]                          | 检查转换时如何处理非数值                     |
| 包含非数值类型                                  | [72,  "abc", true, null, undefined, 108]                     | 验证类型检查                                 |
| 空数组                                          | []                                                           | 长度为0的处理                                |
| 极大数值溢出                                    | [256, 65536,  32768]                                         | 超出目标类型范围                             |

 

JSdelete关键字覆盖

| 删除对象的属性：     | const obj = { a: 1, b: 2 };  delete obj.a; // 删除对象的属性 a  console.log(obj); // { b: 2 } |                                                    |
| -------------------- | ------------------------------------------------------------ | -------------------------------------------------- |
| 删除数组的元素：     | const arr = [1, 2, 3];  delete arr[1]; // 删除数组的第二个元素  console.log(arr); // [1, empty, 3] |                                                    |
| 删除不存在的属性：   | const obj = { a: 1 };  delete obj.b; // 删除一个不存在的属性，返回 true，但不会抛出错误  console.log(obj); // { a: 1 } |                                                    |
| 删除原型链上的属性： | const obj = { a: 1 };  Object.prototype.b = 2;  delete obj.b; // 删除 obj 对象上的 b 属性（如果存在）  console.log(obj.b); // 2，因为 b 仍在原型链上 |                                                    |
| 删除不可配置的属性： | const obj = { a: 1 };  Object.defineProperty(obj, 'b', { value: 2, configurable: false });  delete obj.b; // 删除不可配置的属性，不会抛出错误，但也不会成功  console.log(obj.b); // 2 |                                                    |
| 删除变量：           | var x = 1;  delete x; // 不会删除变量 x  console.log(x); // 1     let y = 2;  delete y; // 抛出语法错误 | delete 不能用于删除 var、let 或 const 声明的变量： |
| 删除函数：           | function foo() {}  delete foo; // 删除函数  console.log(typeof foo); // "undefined" |                                                    |

 

# 7、object类型数据

| 类型                     | 示例                                                         | 测试点                                                  |
| ------------------------ | ------------------------------------------------------------ | ------------------------------------------------------- |
| 普通对象                 | {a:1,  b:"test", c:[1,2,3]}                                  | 验证基础属性遍历和值处理                                |
| 嵌套对象                 | {a:1,  b:{c:2, d:{e:3}}}                                     | 检查嵌套结构的递归处理能力                              |
| 包含Symbol键的对象       | {[Symbol("key")]:  "value", a:1}                             | 验证Symbol类型键的处理逻辑                              |
| 包含函数属性的对象       | {a:1,  b:()=>{}}                                             | 检查函数属性是否被排除或特殊处理                        |
| 带继承链的对象           | Object.create({parentProp:1})                                | 验证原型链属性的处理方式                                |
| 不可枚举属性             | Object.defineProperty(obj,  'a', {enumerable:false, value:1}) | 检查不可枚举属性的处理机制                              |
| Symbol键与普通键混合     | {a:1,  [Symbol("s")]:2, b:3}                                 | 验证混合类型键的遍历顺序                                |
| 包含ArrayBuffer的对象    | {buffer:  new ArrayBuffer(16)}                               | 检查二进制数据的处理方式                                |
| 包含DataView的对象       | {view: new  DataView(new ArrayBuffer(16))}                   | 验证DataView类型的处理逻辑                              |
| 空对象                   | {}                                                           | 验证空对象的处理边界情况                                |
| 极大对象                 | Object.fromEntries([...Array(10000).keys()].map(i=>[i,i]))   | 测试大规模对象的性能表现                                |
| 原型链污染对象           | Object.create({__proto__:  {injected:1}})                    | 检查原型链污染的防御机制                                |
| 不可扩展对象             | Object.preventExtensions({a:1})                              | 验证对象扩展性限制的处理                                |
| 冻结对象                 | Object.freeze({a:1})                                         | 检查冻结对象的属性访问                                  |
| 密封对象                 | Object.seal({a:1})                                           | 验证密封对象的处理方式                                  |
| 包含undefined属性        | {a:undefined,  b:1}                                          | 检查undefined值的处理逻辑                               |
| 包含null属性             | {a:null,  b:1}                                               | 验证null值的处理方式                                    |
| 包含NaN属性              | {a:NaN,  b:1}                                                | 检查特殊数值的处理机制                                  |
| 包含Infinity属性         | {a:Infinity,  b:1}                                           | 验证无穷大数值的处理                                    |
| 包含TypedArray属性的对象 | {buffer:  new Uint8Array([72,101,108,108,111])}              | 验证TypedArray作为属性值的处理方式（数据访问/类型识别） |
| 包含Map属性的对象        | {map: new  Map([['key1', 'value1'], ['key2', {a:1}]])}       | 检查Map集合的键值对处理能力（嵌套结构/迭代顺序）        |
| 包含Set属性的对象        | {set: new  Set([1,2,3,2,1])}                                 | 验证Set集合的唯一性处理（去重逻辑/迭代顺序）            |
| 包含Promise属性的对象    | {promise:  new Promise((resolve) => setTimeout(() => resolve('done'), 100))} | 检查Promise对象的处理方式（异步状态/thenable处理）      |
| 包含正则表达式属性的对象 | {regex:  /abc/gi, flags: /def/m}                             | 验证RegExp对象的处理（模式匹配/标志位保留）             |

 