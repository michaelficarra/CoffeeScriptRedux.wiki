The goal of this page is to build an exhaustive list of deviations (either in accepted language or output semantics) from jashkenas/coffee-script. 

 * **Unintentional deviations** that are known will be listed among [the issues labeled `bug`](https://github.com/michaelficarra/CoffeeScriptRedux/issues?direction=desc&labels=bug&page=1&sort=created&state=open) or on [the roadmap](https://github.com/michaelficarra/CoffeeScriptRedux/wiki/Roadmap). 

 * **Intentional deviations** will not be listed here, as the command line and module interfaces have been drastically changed. It was never a goal of this project to have compatible interfaces suitable for drop-in replacement.


## About CS bugs fixed in Redux

Many bugs from jashkenas/coffee-script have been fixed in this implementation. I tagged all open bugs which were fixed by this project with `fixed in redux`.

Although some have since been fixed in jashkenas/coffee-script, [many are still open](https://github.com/jashkenas/coffee-script/issues?labels=fixed+in+redux&page=1&state=open). At the time of this writing: 43 are still open; 64 have been closed.

A couple quick examples:

 * The most notable fixed bug—which involves a fairly major change to the language—is the sub-block terminator issue, [coffee-script #1275](https://github.com/jashkenas/coffee-script/issues/1275). Each indentation level must be consistently indented until its parent is closed. 

 * Another change comes from fixing [coffee-script #1601](https://github.com/jashkenas/coffee-script/issues/1601), which proposed removing postfix `::`.

----

_And now, on to the deviations!_

----

## Intentional Deviations

* **explicit `require.extensions` registration:** In order to require `.coffee` files, you must [explicitly register](https://github.com/michaelficarra/CoffeeScriptRedux/commit/23a597e7d30d6b3c4360a5975ed544fc19cdad74) the CoffeeScript compiler instance with that extension. Simply call the module's `CoffeeScript.register` method or require `coffee-script-redux/register`. This corresponds to the <del>planned</del> change in [jashkenas/coffee-script#2323](https://github.com/jashkenas/coffee-script/issues/2323)<del>, but it is not implemented yet in jashkenas/coffee-script, so could easily trip people up</del>.

* **semicolon operator:** Semicolons are semantic. See [the discussion in #208](https://github.com/michaelficarra/CoffeeScriptRedux/issues/208#issuecomment-18436278). They will still work at the end of most lines, but you should only use them as you would JavaScript’s sequence (comma) operator. Using semicolons as line terminators has always been highly discouraged.

* **`@`-variables in parameter lists** can no longer be accessed using their local variable names, e.g. `(@a) -> a`. See [#1007](https://github.com/jashkenas/coffee-script/issues/1007).

* **assignment as right operand of higher-precedence infix operators:** See [#43](https://github.com/michaelficarra/CoffeeScriptRedux/issues/43).

* **a `try`-`finally` where the `finally` block is empty** implies an empty `catch` just like `try` with no `catch` or `finally`. See [#197](https://github.com/michaelficarra/CoffeeScriptRedux/pull/197).
