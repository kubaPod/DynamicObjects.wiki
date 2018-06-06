While they help a lot one needs to know what is going on because using them requires changing a mindset from Kernel/evaluation centered to FrontEnd/DynamicModule life cycle centered. Will explain what I mean by that.

## `FrontEndModule` 

`FrontEndModule[expr]` **evaluates** `expr` and then replaces `FrontEndSymbol[_String, _String|_Integer ..]` with appropriate symbols. 

```Mathematica
FrontEndModule[
  Dynamic[ FrontEndSymbol["name", #] ]& /@ Range[10]
]
```

Will create, more or less:

```Mathematica
DynamicModule[{ name1, name2, ..., name10}
, {Dynamic[name1], ..., Dynamic[name10] }
]
```

## `FrontEndSymbol`

`FrontEndSymbol` can be used in **unevaluated** parts of your view (`Dynamic[here], Button["lbl", here,...], Initialization:>(here)`) where `FrontEndModule` will replace it with symbols.

Only `FrontEndSymbol[_String, _String|_Integer ..]` will be replaced. But you can still do:

```Mathematica
FrontEndModule @ DynamicModule[{i = 2}
, ...
; Button["run", FrontEndSymbol["x", i] = 15]
]
```
where `i` is another variable because `FrontEndSymbol` has `UpValues` that will manage this. Assuming `i` is a string or an integer when you click the button.

`UpValues` are limited so you can't assume `_FrontEndSymbol` will behave like regular symbol. **Currently you can only `Set` value.**

But whatever you do with `FrontEndSymbol` it only makes sense from within **created/instanciated** `DynamicModuleBox`. That means you can't:

```Mathematica
FrontEndModule[
   FrontEndSymbol["x", 1] = 1; (*this line does not make sense*)
   {Slider @ #, # }& @ Dynamic @ FrontEndSymbol["x", 1]
]
```
because initial evalaution of `DynamicModule's` *body* happens before it is instanciated. Associated front end symbol does not exist yet. That is why I said "can be used in **unevaluated** parts of your view".

If you want to set an initial value you can do this from `Initialization`:

```Mathematica
FrontEndModule[   
  {Slider @ #, # }& @ Dynamic @ FrontEndSymbol["x", 1]
, Initialization :> (
    FrontEndSymbol["x", 1] = 1
  )
]
```
because it is evaluated separately when `DynamicModuleBox` is displayed. This is the FrontEnd oriented mindset I mentioned.

Related topics:

[What is the equivalent of $ModuleNumber for DynamicModule](https://mathematica.stackexchange.com/q/108850/5478)

[Working with DynamicModule: ScheduledTasks with local variables](https://mathematica.stackexchange.com/q/103336/5478)


