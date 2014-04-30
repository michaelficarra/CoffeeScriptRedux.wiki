The goal of this page is to build an exhaustive list of deviations (either in accepted language or output semantics) from jashkenas/coffee-script. 

 * **Unintentional deviations** that are known will be listed among [the issues labeled `bug`][reduxBugs] or on [the roadmap][reduxRoadmap]. 

 * **Intentional deviations** will not be listed here, as the command line and module interfaces have been drastically changed. It was never a goal of this project to have compatible interfaces suitable for drop-in replacement.


## About CS bugs fixed in Redux

Many bugs from jashkenas/coffee-script have been fixed in this implementation. I tagged all open bugs which were fixed by this project with `fixed in redux`.

Although some have since been fixed in jashkenas/coffee-script, [many are still open][openCsIssuesFixedInRedux]. At the time of this writing: 37 are still open; 91 have been closed.

A couple quick examples:

 * **[coffee-script #1275][cs1275]**: The most notable `fixed in redux` bug—which involves a fairly major change to the language—is the sub-block terminator issue. Each indentation level must be consistently indented until its parent is closed. 

 * **[coffee-script #1601][cs1601]:** Fixed in redux. This issue proposed removing the postfix operator (`::`).

----

_And now, on to the deviations!_

----

## Intentional Deviations

* **[coffee-script #2323][cs2323]: Explicit `require.extensions` registration.** In order to require `.coffee` files, you must [explicitly register][reduxCommitRegister] the CoffeeScript compiler instance with that extension. Simply call the module’s `CoffeeScript.register` method or require `coffee-script-redux/register`. <del>This corresponds to the planned change in [jashkenas/coffee-script#2323][cs2323], but it is not implemented yet in jashkenas/coffee-script, so could easily trip people up.</del> <ins>Now fixed in CoffeeScript!</ins>

* **[#208][redux208]: Semicolon operator.** Semicolons are semantic. See [the issue discussion][redux208]. They will still work at the end of most lines, but you should only use them as you would JavaScript’s sequence (comma) operator. Using semicolons as line terminators has always been highly discouraged.

* **[coffee-script #1007][cs1007]: `@`-parameters.** `@`-parameters can no longer be accessed using their local variable names (e.g. `(@a) -> a`).

* **[#43][redux43]: Assignment as right operand of higher-precedence infix operators.**

* **[#197][redux197]: A `try`/`finally` block, where the `finally` block is empty.** This implies an empty `catch`, just like `try` with no `catch` or `finally`.

----

[openCsIssuesFixedInRedux]: https://github.com/jashkenas/coffee-script/issues?labels=fixed+in+redux&page=1&state=open

[reduxCommitRegister]: https://github.com/michaelficarra/CoffeeScriptRedux/commit/23a597e7d30d6b3c4360a5975ed544fc19cdad74

[reduxBugs]: https://github.com/michaelficarra/CoffeeScriptRedux/issues?direction=desc&labels=bug&page=1&sort=created&state=open

[reduxRoadmap]: https://github.com/michaelficarra/CoffeeScriptRedux/wiki/Roadmap

[cs1007]: https://github.com/jashkenas/coffee-script/issues/1007
[cs1275]: https://github.com/jashkenas/coffee-script/issues/1275
[cs1601]: https://github.com/jashkenas/coffee-script/issues/1601
[cs2323]: https://github.com/jashkenas/coffee-script/issues/2323

[redux43]: https://github.com/michaelficarra/CoffeeScriptRedux/issues/43
[redux197]: https://github.com/michaelficarra/CoffeeScriptRedux/pull/197
[redux208]: https://github.com/michaelficarra/CoffeeScriptRedux/issues/208#issuecomment-18436278