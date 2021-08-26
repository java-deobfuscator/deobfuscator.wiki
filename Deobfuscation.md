# Deobfuscation
In this tutorial, you will try to deobfuscate an actual jar. As you don't know how to learn which obfuscator used on your jar, we will give you the transformer(s) you need to use.

* [Download](https://s7.dosya.tc/server19/18cjxc/launcher.jar.html) the jar file
* Select the `special.RadonTransformer` transformer
* Run the deobfuscator

**So, how can I know it is deobfuscated or not?**
We assume that you already know how to use a decompiler. If you don't, we can't teach how to.

Here are some new-gen decompilers: [CFR](https://github.com/leibnitz27/cfr), [FernFlower](https://github.com/JetBrains/intellij-community/tree/master/plugins/java-decompiler/engine), [Krakatau](https://github.com/Storyyeller/Krakatau)

And some amazing tools you can use: [Recaf](https://github.com/Col-E/Recaf), [ThreadTear](https://github.com/GraxCode/threadtear), [BytecodeViewer](https://github.com/Konloch/bytecode-viewer/releases), [Helios Decompiler](https://ci.samczsun.com/job/helios-decompiler/job/Standalone%20App/)

Or you can use: [www.javadecompilers.com](http://www.javadecompilers.com/)

## Common Errors
If you got an error, it may be because you did not apply the correct transformers in the correct order. Our common errors folder [here](https://github.com/java-deobfuscator/deobfuscator/tree/master/commonerrors) contains instructions for what to do when encountering errors.