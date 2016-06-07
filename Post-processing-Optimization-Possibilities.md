The following is an ad hoc listing of v1.0 cross-compiled code and the
potential to optimize using post-processing passes.

## push-if-pop pattern

This pattern is seen when an `if` operator is emitted.  Because of the execution branch, all trace state must be flushed prior to the if-conditional.  This leads to the following pattern:

```javascript
var _2Y = $get($1.encs, $1.j); /*2570*/
$k[$j++] = _2Y; /*2570*/
if ($eq($type(_2Y), "stringtype")) { /*2570*/
   var _2b = $get($k[--$j], 0); /*2570*/
   $k[$j++] = _2b; /*2570*/
}
```

The `$j++` on the second line inhibits var-elimination, which is actually beneficial here.  We can deduce that the push-expression on the second line can be eliminated and the `_2Y` temp-variable can be directly substituted for the `$k[--$j]` pop-expression on the forth line.  This leads to the code:

```javascript
var _2Y = $get($1.encs, $1.j); /*2570*/
if ($eq($type(_2Y), "stringtype")) { /*2570*/
   var _2b = $get(_2Y, 0); /*2570*/
   $k[$j++] = _2b; /*2570*/
}
```

That removes significant operand stack side-effects, allowing a var-elimination pass to further reduce code:

```javascript
var _2Y = $get($1.encs, $1.j); /*2570*/
if ($eq($type(_2Y), "stringtype")) { /*2570*/
   $k[$j++] = $get(_2Y, 0); /*2570*/
}
```

This optimization is both a performance and code-size win.

## ifelse-push-pop pattern

Common pattern seen due to the trace state flush when exiting a branch:

```javascript
if ($1.ea) { /*2654*/
   $k[$j++] = $1.numSA; /*2654*/
} else { /*2654*/
   $k[$j++] = $1.numEA; /*2654*/
} /*2654*/
var _50 = $get($k[--$j], $1.i); /*2654*/
```

This optimization will look at the last line of both the `if` and `else` branches.  If both contain a push-expression followed by a subsequent line with a pop-expression, a temp variable can be substituted for the push/pop sequences:

```javascript
if ($1.ea) { /*2654*/
   var __T = $1.numSA; /*2654*/
} else { /*2654*/
   var __T = $1.numEA; /*2654*/
} /*2654*/
var _50 = $get(__T, $1.i); /*2654*/
```

Code size is not significantly reduced but it provides better opportunity for the js-engine to optimize.

## ident-mark-def pattern

Common code seen for building arrays on the operand stack:

```javascript
$k[$j++] = "msgtmp"; /*2657*/
$k[$j++] = Infinity; /*2657*/
$aload($1.msgtmp); /*2657*/
$j--; /*2657*/
$k[$j++] = $1.fn4; /*2657*/
var _56 = $a(); /*2657*/
$1[$k[--$j]] = _56; /*2657*/
```

Due to postscript's stack architecture, when defining a local dictionary entry, the name of the entry (`msgtmp` here) is pushed onto the stack long before it is actually used.  We can safely optimize this pattern when:
  1. An identifier is pushed immediately prior to a stack-marker push (the `Infinity`).
  2. A subsequent construct-array call (the `$a()`) or construct-dictionary call (`$d()`).  This call must be at the same block level as the ident-push and marker-push.
  3. An immediate assignment of the temp-variable to the local dictionary `$1`, with a pop-expression to retrieve the identifier.

Those constraints would result in:

```javascript
$k[$j++] = Infinity; /*2657*/
$aload($1.msgtmp); /*2657*/
$j--; /*2657*/
$k[$j++] = $1.fn4; /*2657*/
var _56 = $a(); /*2657*/
$1.msgtmp = _56; /*2657*/
```

A subsequent var-elimination pass would eliminate the `_56` temp-variable and assign the constructor return directly, which was not possible before due to the pop-expression in the `$1` dictionary expression.

This is primarily a code-size optimization.


