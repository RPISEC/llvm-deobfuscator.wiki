After Control Flow Flattening has been removed, it is trivial to recognize opaque predicates (note that these are not removed by the binja opaque predicate plugin). The opaque predicate is something of the form (though may be quite a bit uglier due to expression substitution):

```c
if ((y < 10 || x * (x + 1) % 2 == 0)
    break;
```

There are also bogus do-nothing instructions inserted before the conditional. `x` and `y` are both globals. More information on the pass can be found [here][BCF-source] (original source comment). In IDA, they look like this:

![](https://raw.githubusercontent.com/RPISEC/llvm-deobfuscator/master/IDA-bcf.png?token=AF9vVitkh1xexTxBRRd12koTQ7eht89wks5aD3w-wA%3D%3D)

In Binja, they look like this:

![](https://raw.githubusercontent.com/RPISEC/llvm-deobfuscator/master/BN-bcf.png?token=AF9vVmlLp6g86tolZBb-30EQeCjrKrgZks5aD3t5wA%3D%3D)

The identifying features here are the load to globals y and x (though this may change in the future as the LLVM-obfuscator guys have acknowledged this). Because this is an opaque predicate, it always evaluates to true, regardless of the values of the globals. For this case, you can simply always take the branch using binja. This will be automated later.

[BCF-source]: https://github.com/obfuscator-llvm/obfuscator/blob/llvm-4.0/lib/Transforms/Obfuscation/BogusControlFlow.cpp#L10