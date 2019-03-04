### js小技巧(一)

#### 返回参数中的最大值

下面是js的返回最大值的一种方法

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

var large = max(10,20,1111,1212);
console.log(large); // result is 1212;
```

当然了，这只是其中一种。