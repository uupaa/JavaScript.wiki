
<a id="wiki-objectmixin">
## Object.mixin

Object.mixin(base:Object/Function, extend:Object, override:Boolean = false):base は、 base に extend で指定された object を追加します。

base に extend で指定された key が既にある場合は追加しません。
override が true の場合は既にある値を extend の値で上書きします。

```js
function Object_mixin(base,       // @arg Object/Function: base object
                      extend,     // @arg Object: Object
                      override) { // @arg Boolean(= false):
                                  // @help: Object.mixin
                                  // @desc: object mixin
    for (var key in extend) {
        if (override || !(key in base)) {
            base[key] = extend[key];
        }
    }
    return base;
}
```

<a id="wiki-objectpolyfill">
## Object.polyfill

Object.polyfill(base:Object/Function, extend:Object, override:Boolean = false):base は、 base に extend で指定された object を追加します。追加は、Object.defineProperty を使って行います。

base に extend で指定された key が既にある場合は追加しません。
override が true の場合は既にある値を extend の値で上書きします。

```js
function Object_polyfill(base,       // @arg Object/Function: base Object
                         extend,     // @arg Object: extend object
                         override) { // @arg Boolean(= false):
                                     // @ret Object/Function:
                                     // @help: Object.polyfill
                                     // @desc: prototype extend without enumerability,
                                     //        do not look prototype chain.
    for (var key in extend) {
        _extends(base, key, extend[key], override || false);
    }
    return base;
}

function _extends(baseObject, // @arg Object/Function:
                  key,        // @arg String:
                  value,      // @arg Any:
                  override) { // @arg Boolean(= false):

    override = override || false;

    var defineProperty = Object["defineProperty"] || polyfill_defineProperty;

    if ( override || !(key in baseObject) ) {
        defineProperty(baseObject, key, {
            "configurable": true, // false is immutable
            "enumerable": false,  // false is invisible(for in loop)
            "writable": true,     // false is read-only
            "value": value
        });
    }
}
```

<a id="wiki-objectfallback">
## Object.fallback

Object.fallback(base:Object/Function, extend:Object, override:Boolean = false):base は、Object.polyfill の alias です。

### Object.polyfill と Object.fallback の使い分けについて

Object.polyfill は、最新のブラウザで利用できる機能を **違和感なく利用できるようにする** ために使い、  
Object.fallback は、最新のブラウザで利用できる機能を **一部だけでも利用できるようにする** ために使います。

通常利用に耐えられるレベルで補完(エミュレート)できてるいる場合に、Object.polyfill を使い、条件つきながらなんとか使えるレベルでエミュレートしている場合は Object.fallbak を使います。