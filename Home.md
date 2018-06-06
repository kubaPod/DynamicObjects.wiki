# Welcome to the DynamicObjects wiki!

Features provided by this package require you to understand them. While very simple cases will work out of the box, to use this package effectively you should read the wiki.

## Background

The concept is simple, `Dynamic` updating is governed by symbols mutation. But it is not smart enough to care about symbols values structure. E.g.: 

```Mathematica
{Dynamic @ x[[1]], Dynamic @ x[[2]]}
````

Now, when `x[[2]] = 2` is set, both `Dynamics` are triggered. Usually the FrontEnd will be smart enough to realize that what `x[[1]]` evaluates to didn't change so it does not need to be re-rendered but it will ask the Kernel for confirmation anyway. And even if `x` is `DynamicModule's` variables the time is spent to 'check if it needs to be re-rendered'. 

It gets slow pretty quickly. 

The solution is to use separate symbols e.g. `x1` and `x2` but while you can do 

```Mathematica
Do[ With[{i=i}, x[[i]] = i^2], {i, 2}]
```

It will not be so easy with `xi`:


```Mathematica

Do[ 
  With[{i=i}
  , ToExpression[
      "x" <> ToString[i], StandardForm, Function[symbol, symbol = i^2, HoldFirst]
    ]
  ]
, {i, 2}]

```

And it gets more messy for more complicated cases. Not to mention that I pity a newbie who would have to maintain this type of code.

The idea is to provide tools to convert user friendly code to system friendly more scalable apps.

It won't scale to infinity but at least to the point of what FrontEnd can handle without any case specific optimizations.

