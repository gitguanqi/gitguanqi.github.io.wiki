# js数组方法汇总

> 本篇主要是介绍一些日常用的数组的操作方法，每周都会不定期更新。

## 目录

1. [数组排序](#1数组排序)
2. [求多维数组的和](#2求多维数组的和)
3. [数组去重](#3数组去重)

## 1.数组排序

### 1.1升序

```js
//数组元素为数字的排序（升序）
function sortArrayUp(a,b) {
    return b - a;
}
```

### 1.2降序

```js
//数组元素为数字排序（降序）
function sortArrayDown(a,b) {
    return a - b;
}
```

### 1.3 数组成员为对象的排序

```js
//数组元素为对象排序
function sortObject(protoname,type) {
    // 如果type是up，是升序，否则为降序
    return function (a,b) {
        if (type == 'up') {
            return b[protoname] - a[protoname];
        } else {
            return a[protoname] - b[protoname];
        }
    }
}
```

### 1.4 排序小例子

```js
var arr = [12,13,234,121,1212,334,212,520,125];
var resa = arr.sort(sortArrayUp);
var resb = arr.sort(sortArrayDown);
console.log(resa); //result is [1212, 520, 334, 234, 212, 125, 121, 13, 12];
console.log(resb); //result is [12, 13, 121, 125, 212, 234, 334, 520, 1212];

var arrb = [{num: 12,name: 'orange'},{num: 112,name: 'banana'},{num: 42,name: 'apple'},{num: 31,name: 'orange'}]
var resc = arrb.sort(sortObject('num','up'));
var resd = arrb.sort(sortObject('num','down'));
console.log(resc); // result is {num: 112,name: 'banana'},{num: 42,name: 'apple'},{num: 31,name: 'orange'},{num: 12,name: 'orange'}
console.log(resd); // result is {num: 12,name: 'orange'}, {num: 31,name: 'orange'}, {num: 42,name: 'apple'}, {num: 112,name: 'banana'}
```

## 2.求多维数组的和

### 2.1 常用方法

```js
// 求多维数组的和
var total = 0; //初始值
function getArrSum(arr) {
    if ((arr instanceof Array) || (arr && typeof arr == 'object' && 'length' in arr)) {
        for (let i = 0; i < arr.length; i++) {
            if (!arr[i]) {
                continue;
            }
            if (typeof arr[i] == 'number') {
                total += arr[i];
            }else if ((arr[i] instanceof Array)  || (arr[i] && typeof arr[i] == 'object' && 'length' in arr[i])) {
                getArrSum(arr[i]);
            }
        }
    } else {
        throw new Error('getArrSum():arr must be array!');
    }
}
```

### 2.2 用es6的语法

```js
function arrSum(...values) {
  let sum = 0;
  values.flat(Infinity).map((x) => sum += x);
  return sum;
}
```

### 2.3 实例

```js
var arr = [1,[123],[45,[6,7,8]]];
getArrSum(arr);
console.log(total); //result is 190
console.log(arrSum(arr));
```

## 3.数组去重

### 3.1 支持数值和对象的去重

```js
// 数组去重
function arrayRemoveRepeat(arr,type,name) {
    var arr = arr; //数组
    var type = type; //类型，数组元素为对象，传'object',否则传'number'
    var name = name || ''; // 数组元素为对象，是对象的属性判断值；
    if ((arr instanceof Array) || (typeof arr == 'Object' && 'length' in arr)) {
        var newArr = [];
        var len = arr.length;
        for (let i = 0; i < len; i++) {
            if (!arr[i]) { continue; }
            if (type == 'object') {
                if (typeof arr[i] == 'object') {
                    if (newArr.indexOf(arr[i][name]) == -1) {
                        newArr.push(arr[i][name]);
                    }
                } else {
                    throw new Error("arrayRemoveRepeat():all element must be an object!");
                }
            } else if (type == 'number') {
                if (typeof arr[i] == 'number') {
                    if (newArr.indexOf(arr[i]) == -1) {
                        newArr.push(arr[i]);
                    } 
                } else {
                    throw new Error("arrayRemoveRepeat():all element must be an number!");
                }
            }
        }
        return newArr;
    } else {
        throw new Error("arrayRemoveRepeat():argument must be an array!");
    }
}
```

### 3.2 例子

```js
// 对象情况下:
var arr31 = [{num: 12},{num: 12},{num: 1},{num: 13},{num: 13},{num: 13}];
var arr32 = arrayRemoveRepeat(arr31,'object','num');
console.log(arr32); // result is [12, 1, 13];

// 数字情况下：
var arr22 = [12,12,11,212,1243,2321,11,1,123,261];
var arr32 = arrayRemoveRepeat(arr22,'number','');
console.log(arr32); // result is [12, 11, 212, 1243, 2321, 1, 123, 261];
```