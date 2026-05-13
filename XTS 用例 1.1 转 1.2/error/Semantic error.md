## Semantic Error

## ESE0127

**message:** "No matching {} signature for {}"

### **explain**

报这个错主要是找不到匹配的调用签名，大部分是函数参数类型不匹配，需要将参数变成转为具体匹配函数的类型。

如果是函数调用，这个错误可能会报很多个，找到最内层的，将最内层的问题解决掉，链路上的错误可能都没了。

### example

**No matching indexing signature for $_set("0", "a")**

```
let obj: Record<string, ESObject> = {};
obj['0'] = "a";	//Semantic error ESE0127: No matching indexing signature for $_set("0", "a")
```

这里说ESObject和"a"类型不匹配，可以有多种改法，可以把类型改成string

```
let obj: Record<string, string> = {};
obj['0'] = "a";
```

