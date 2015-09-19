Use [Function.prototype.bind()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/bind) method

```
var MiniSignal = require('mini-signals');

var signal = new miniSignals();
var ctx = { name: 'ctx' };

var fn = function() {
  console.log.apply(console, arguments);
  console.log(this);
}

signal.add(fn.bind(ctx, 'testing', 'testing'), ctx);

signal.dispatch(1,2,3);
```