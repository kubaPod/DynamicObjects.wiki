While they help a lot one needs to know what is going on because using them requires changing a mindset from Kernel/evaluation centered to FrontEnd/DynamicModule life cycle centered. Will explain what I mean by that.

# Big picture (so far)

- `FrontEndModule[expr]` evaluates and parses `expr` in order to replace `FrontEndSymbols` with real symbols, it also gathers them in order to scope those real symbols in `DynamicModule`. This implies that only explicitly found `FrontEndSymbols` will be scoped/work properly. Support for manual/ad hoc declarations is on todo list.

- `FrontEndModule` does not hold, it aims at `FrontEndSymbols` located in held gui expressions (`Dynamic`, `Button` etc). So you can declare a `Table` of `Sliders` which use `FrontEndSymbols` and they will be nicely replaced.

- Regular evaluation of `FrontEndSymbol[...]` should fail. It only makes sense when evaluated from within a `DynamicModule`. That is evaluations sent from `Initialization`, `Dynamic`, `Button` or other controllers actions.

- `FrontEndSymbol[...]`, when evaluated in `DynamicModule`, returns the value as any other symbol e.g. one can do `x = Echo @ FrontEndSymbol[...]` etc.

- but `FrontEndSymbol[...]` can not be used as any other symbol. To set its value only regular `Set` can be used. `FrontEndSymbol[...] = whatever`. Support for more values types and bulk assignments is in on the todo list.

# Details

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


