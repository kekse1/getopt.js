<img src="without.svg" /><br>
<img src="https://kekse.biz/github.php?draw&override=github:getopt.js" />

<br><br>

> [!IMPORTANT]
> This is my **newest** version, updated **2026-10-18**.
> The original, old code can be found in [`./src.OLD/`](./src.OLD/).
> The new code is really **re-created all from scratch**!

> [!TIP]
> Now with my most efficient radix conversion (or number parsing)
> functionality, using a **LookUp-Table** (`Uint8Array`) this time!

<br>

> [!NOTE]
> It's **not yet finished**.. just the current state.
> See also the [**Features/TODO** section](#features--todo).

<br><br>

<!--# `getopt.js`-->
# `class GetOpt extends Array`
This is my own interpretation of the well known `getopt` functionality.

**ZERO dependencies**, only plain **Vanilla JavaScript**.

But of course you need the [Node.js](https://nodejs.org/) interpreter.
I don't know if it works with [Bun](https://bun.com/).

<br><br>

## Download
As said above.. this code is still **TODO**. It works great right now,
but some features are not yet fully implemented (e.g. the `{vector}` thing).

But you can use it nevertheless..

<br>

* [`./src/getopt.js`](./src/getopt.js): the **new** version;
* plus some [**test** scripts](./src/test/);

<br>

As usual, it's plain **Vanilla JavaScript**. So **no other dependencies**!!

<br>

### Modules
Now (**2026-08-31**) all five modules are integrated in the one
[`getopt.js`](./src/getopt.js) file (exporting the whole
**`class GetOpt extends Array`**).

<br><br>

## Features / TODO

> [!WARNING]
> Parts of the code are really **untested**!
>

<br>

- [x] Both **LONG** and **SHORT** parameters possible (optionally!). .. w/ an extended alphabet for your keys.
- [x] Possible (configurable) type casts, both for any parameter, specific parameters and/or the regular `argc`.
- [x] My favorite **radix cast** logics, smth. like `--perm '(8)1777'` or `--big '(16n)ffff'`.
- [x] An (optional, as usual) automatic **(un-)escape** of cmdline arguments and parameters.
- [x] If activated, it's using the **camel case** logics to correct 'wrong' key strings.
- [x] Type list for checking parameter value types.
- [x] Many `{options}`, both global per instance and local per {vector}-item (the possible parameters).
- [x] Either simple logics (to use all recognized parameters) or the possibility for a special {vector};
- [x] With a special {vector} each of its items can contain both **long** and **short** to be grouped under it!
- [x] When such items are defined without **short** keys, they can be automatically and kinda intelligent be auto-inserted.
- [x] Any `--help / -h / -?` parameter can be catched/queried/...
- [ ] .. but yet missing my automatic help generation (TTY output, when a {vector} is defined);
- [x] Short parameters can be 'extended' to define multiple keys and use kinda 'queue' waiting for the values
- [x] While with**out** extending shorts any following string (after the one char keys) will be the new value.
- [x] Throw errors or not.. configurable.
- [x] A special error case is handled by the 'all' option: allow or disallow/throw unknown parameters (w/ {vector});
- [x] Lists instead of only single skalars possible. Either by multiple usage of keys or via special list value syntax.
- [ ] Default (-/+) index possible if lists occur, so a parameter query will not return the whole list, but a special item
- [x] Assignments via `=` value syntax - also to reset any possible, previous list value..
- [x] Space splitting on arguments like `'--key value'` (so as one string);
- [x] Of course the well-known `--` argument is possible, to take all following arguments into the vector[] base (unhandled);
- [x] All in one `class GetOpt extends Array` - either access arguments by index, or use my interface with parameter keys.
- [ ] Some more features are missing yet...!! Also most of the {vector} thing.. it's prepared, but not yet (fully) running.
- [ ] Much testing is still necessary..!
- [ ] A good/full (markdown) **documentation** here in this repository is also still TODO!
- [x] My most efficient radix conversion (or string-to-number parser) now also included here (using a **LookUp Table**)!
- [x] Option to **keep only** long or short keys w/ values. The rest comes to the regular argv[] (either directly on parsing or any time later);

<br>

> [!NOTE]
> Please do not set your `{vector}` yet. Then it'll work great. The rest will be done s00n.

<br>

> [!TIP]
> See also my TINY [`TODO.txt`](./docs/TODO.txt).

<!--
> [!TIP]
> In this `README.md` there's some text commented out (see the source of this markdown file).
> I'll partially use it as a reference. Don't know how much of it. Just seeing ideas.

<br>

### Features
I'm not sure if the following list is really complete. But most things are encountered here:

* Efficient design using also `Map` and `Set`, resulting in better performance (even if not really much more here, since we're using relatively small amounts)
* Keys etc. are defined in a special 'vector', which is an `Object` for the main `getopt()` function
* The resulting object after parsing the/a command line (or list) is an array with: .. (a) regular elements pushed to it; .. (b) known keys by their vector indices
* The vector keys are those to be addressed when using the parse result, but they may(!) contain different { long, short }, etc.
* It's possible to enqueue multiple parameters consecutive, after which the values are collectable in order (so `-ab eins zwei` or `--one --two eins zwei`)
* Multiple short parameters with only one `-` prefix are possible (e.g. `-abc` will be enforced (then) to `-a -b -c`, or `-abc=def` to `-a=def -b=def -c=def`)
* Values after equal sign assignment can sometimes be an advantage (`--key=value`); they also can encode lists, separated by `,` (escapable!)
* All values can be parsed (so checking for Numbers, RegExp, Booleans, ..); also the normally pushed parameters (without key match), if wished
* If a single `--` occures in the command line, the regular behavior is (usually) to abort the process and add the rest as regular list items
* Undefined parameters or those without any value will result in an Integer which counts the amount of their occurences
* BUT if defaults are defined in the vector, these will be used (can be either for all, or separately one for undefined keys and one for empty keys, without values)
* Defaults can be optionally cloned.. and if `.params>1` in a vector item plus an array as default value, the array items will be used adequately
* By default multiple values are possible (use `.params` vector item).
* Use the `group` vector item to group all defined values together in the `(result).group[]` array (beneath their original `(result).index`s)
* It's possible to let short keys be found automatically (finding nearest possible character)
* Automatically created help pages/views (if no manuall `--help / -?` override defined in the vector); using `.help` vector items to show each ones descriptions
* \[2024-02-25\] **Update**: now w/ `-p8080`, e.g.. so _direct_ parameters on `[short]` items..

### Function call
This is the exported function `getopt(_vector, _parse, _parse_values, _assign, _assigned_list, _list = process.argv, _start = 0);`

All other functions are not reachable above the exported `getopt`, I'm most times using anonymous (closure) functions for the rest.

### Vector items
These are the items your getopt vector (first argument to `getopt()`, is an object) supports.

| Key         | Type(s)          | Description                                                                                               |
| ----------: | :--------------- | :-------------------------------------------------------------------------------------------------------: |
| `long`      | Boolean, String  | The long key index, with `--` double dash prefix in the command line                                      |
| `short`     | Boolean, String  | Short key index, with `-` single dash prefix                                                              |
| `params`    | Boolean, Integer | How many arguments per key index, or if at all any                                                        |
| `index`     | Boolean, Integer | If multiple values are defined, in the end this setting will select one of the elements                   |
| `parse`     | Boolean          | Recongnizing RegExp, Numbers, etc..                                                                       |
| `assign`    | Boolean          | If '--key=value' are allowed (otherwise these ones will be only regular cmdline elements)                 |
| `list`      | Boolean          | If comma `,` in the values of `=` assignments (only there!) should create array elements (if not escaped) |
| `group`     | String           | All results will be referenced in a `(result)[GROUP]` array, too.. out of possibly more than one key/index|
| `default`   | Array, \*        | Default value(s) for unspecified parameters (if `.params > 0`!): will set BOTH `null` and `undefined`     |
| `null`      | Array, \*        | If a parameter is given by it's index keys, but no value for it defined                                   |
| `undefined` | Array, \*        | If a parameter is not given by index keys at all; so no `--key`, not only a missing value                 |
| `clone`     | Boolean, Integer | The both default values can optionally be cloned every time (**Integer**s are still TODO)                 |
| `help`      | String           | Automatically created help pages/views use this for the switches' descriptions                            |

### Configuration
Just some `const DEFAULT_*` on top of the file. The `DEFAULT_EXPAND` is the most important one, because it is a global setting,
no default value for the getopt vector.. the rest is just being used if it's vector items are not properly set-up.

| Name                         | Description                                                                                          |
| ---------------------------: | :--------------------------------------------------------------------------------------------------- |
| `DEFAULT_EXPAND`             | Multiple shorts in one dash `-` item (`-abc` to `-a -b -c` or `-abc=def` to `-a=def -b=def -c=def`)  |
| `DEFAULT_GROUPS`             | Possibility to globally disable any group feature (but why should you?)                              |
| `DEFAULT_PARSE`              | If no `.parse` vector item defined, this will be the default (list parsing will have the same value) |
| `DEFAULT_ASSIGN`             | Default behavior for `=` assignments                                                                 |
| `DEFAULT_ASSIGN_LIST`        | Default setting whether to enable assigned (only!) lists, separated by `,` (escpable)                |
| `DEFAULT_CLONE`              | The default setting for cloning default elements (or not, or the depth)                              |
| `DEFAULT_HELP`               | If `--help / -?` should be inserted automatically, if not already present                            |
| `DEFAULT_HELP_INDENT`        | Base indention for the help view                                                                     |
| `DEFAULT_HELP_INDENT_PREFIX` | Prefix for the real `[help]` strings                                                                 |
| `DEFAULT_HELP_INDENT_DOUBLE` | More indention for more types of (help) parameters                                                   |
| `DEFAULT_HELP_INDENT_KEYS`   | And the last indention (all above and this are integers (>=0)                                        |

### **`DEFAULT_EXPAND`**
If enabled, arguments like `-abc` (so **short**s!) are expanded to `-a -b -c`, or with assignment `-abc=def` to `-a=def -b=def -c=def`.

> **Warning**
> If enabled, you can't use strings with `.length > 1`, so only single chars! Otherwise also possible 'd be `-short`.

  -->

<br><br><br>

# Contact
<img src="https://kekse.biz/github.php?override=github:getopt.js&draw&text=getopt.js@kekse.biz&angle=6&size=38pt&fg=150,20,90&font=OpenSans&ro&readonly&h=64&v=16" />

<br>

# Copyright and License
The Copyright is [(c) Sebastian Kucharczyk](COPYRIGHT.txt),
and it's licensed under the [MIT](LICENSE.txt) (also known as 'X' or 'X11' license).

<a href="https://kekse.biz/">
<img src="favicon.png" alt="Favicon" />
</a>

