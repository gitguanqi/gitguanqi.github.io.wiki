# js语法方法汇总

> 本篇主要是总结了一些js语法知识的常用方法技巧。

## 目录

1. [#1返回参数中的最大值](返回参数中的最大值)
2. [#2检测函数参数是否为制定个数](检测函数参数是否为制定个数)
3. [#3返回阶乘](返回阶乘)
4. [#4检测参数类型求和](检测参数类型求和)

## 1.返回参数中的最大值

### 1.1 方法

```js
function max() {
  var m = Number.NEGATIVE_INFINITY;
  for (let i = 0; i < arguments.length; i++) {
    const element = arguments[i];
    if (element > m) {
      m = arguments[i];
    }
  }
  return m;
}
```

### 1.2 例子

```js
var large = max(10,20,1111,1212);
console.log(large); // result is 1212;
```

## 2. 检测函数参数是否为制定个数

### 2.1 方法

```js
function sum(x,y,z) {
    var sum = 0;
    if (arguments.length != 3) {
        throw new Error('必须是三个参数！');
    }
    for (let i = 0; i < arguments.length; i++) {
        const element = arguments[i];
        sum += element;
    }
    return sum;
}
```

### 2.2 例子

```js
var res = sum(1,2,3);
var res1 = sum(1,3);
console.log(res); // result is 6;
console.log(res1); // result is Uncaught Error: 必须是三个参数！
```

## 3. 返回阶乘

### 3.1 

```js
// 返回阶乘
var stratum = function (num) {
    if (num <= 1) {
        return 1;
    }
    return num*arguments.callee(num-1);
}
```

```js
console.log(stratum(5)); // result is 120
```

## 4. 检测参数类型求和

### 4.1 方法

```js
// 参数类型
function getSum(a) {
    if ((a instanceof Array) || (a && typeof a == 'Object' && 'length' in a)) {
        var total = 0;
        for (let i = 0; i < a.length; i++) {
            let element = a[i];
            if (!element) { continue; }
            if (typeof element == 'number') {
                total += element;
            } else {
                throw new Error("sum():all array elements must be an number!");
            }
        }
        return total;
    } else {
        throw new Error("sum():argument must be an array!");
    }
}
```

### 4.2 例子

```js
var res1 = getSum([123,12,15,21,54]);
var res2 = getSum(121);
var res3 = getSum([12,31,'121']);
console.log(res1); // result is 225;
console.log(res2); // result is Uncaught Error: sum():argument must be an array!;
console.log(res3); // result is Uncaught Error: sum():all array elements must be an number!
```