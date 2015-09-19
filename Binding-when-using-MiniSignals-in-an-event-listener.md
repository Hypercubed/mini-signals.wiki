The following won't work because in JavaScript events bind the callback to the emitting object (see [The value of this within the handler](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener#The_value_of_this_within_the_handler) ).  In this case the `signal.dispatch` is called with the `this === window`.

```
window.addEventListener("load", signal.dispatch);
```

The following will work

```
window.addEventListener("load", signal.dispatch.bind(signal));
```