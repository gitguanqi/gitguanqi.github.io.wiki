### 1.数组排序

#### 1.1升序

```js
//数组元素为数字的排序（升序）
function sortArrayUp(a,b) {
    return b - a;
}
```

#### 1.2降序

```js
//数组元素为数字排序（降序）
function sortArrayDown(a,b) {
    return a - b;
}
```

#### 1.3 数组成员为对象的排序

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

**排序小例子**

```js
var arr = [12,13,234,121,1212,334,212,520,125];
var resa = arr.sort(sortArrayUp);
var resb = arr.sort(sortArrayDown);
console.log(resa); //result is [1212, 520, 334, 234, 212, 125, 121, 13, 12];
console.log(resb); //result is [12, 13, 121, 125, 212, 234, 334, 520, 1212];

var arrb = [
    {num: 12,name: 'orange'},
    {num: 112,name: 'banana'},
    {num: 42,name: 'apple'},
    {num: 31,name: 'orange'}
]
var resc = arrb.sort(sortObject('num','up'));
var resd = arrb.sort(sortObject('num','down'));
console.log(resc); 
/* result is
{num: 112,name: 'banana'},
{num: 42,name: 'apple'},
{num: 31,name: 'orange'},
{num: 12,name: 'orange'}
*/
console.log(resd); 
/* result is
{num: 12,name: 'orange'},
{num: 31,name: 'orange'},
{num: 42,name: 'apple'},   
{num: 112,name: 'banana'}
*/
```