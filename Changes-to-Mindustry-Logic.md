This wiki page documents changes to Mindustry Logic here, as they appear in the main branch. Listed are changes that affect compilers (new instructions, new properties, new built-in variables and so on). Minor bug fixes, especially when the bug hasn't been part of a release, aren't included.

I (cardillan) will update this page on a best-effort basis when new commits appear on Mindustry's main branch. Feel free to update the page to correct inaccuracies, omissions and errors, or use the [discussion page](https://github.com/cardillan/mindcode/discussions/217) for discussions.

Listed chronologically in descending order on a best-effort basis, starting from the last release of Mindustry 7 (v146). Dates link to the relevant commit.

## Mindustry 9

* [2026-08-26](https://github.com/Anuken/Mindustry/commit/9f0bd7f579b336b33b31f95d135653f8d16573bf) Allow world processors to configure and sense bridges/nodes/mass drivers.

## Mindustry 8

### 2026-09-20 [v8 Build 160.5](https://github.com/Anuken/Mindustry/releases/tag/v160.5)

* [2026-09-19](https://github.com/Anuken/Mindustry/commit/6500b5b6deb352cdf6a2754afe8d6c87ee6650ae) Fixes the mlog parser refusing or incorrectly parsing some decimal numbers. As of now, any number expressed in scientific notation (e.g., `-1.23e+15`) is parsed correctly.
* [2026-09-18](https://github.com/Anuken/Mindustry/commit/6500b5b6deb352cdf6a2754afe8d6c87ee6650ae) Fixes the mlog parser refusing to parse binary and hexadecimal unsigned literals larger than `Long.MAX_VALUE`. When expressed using a binary or hex literal, _any_ 64-bit number can now be parsed. 
* [2026-09-15](https://github.com/Anuken/Mindustry/commit/73d586590827e117950bfac624e234b3f08a03c3) Processor's text and graphics buffers are cleared on processor restart.

### 2026-09-14 [v8 Build 160.4](https://github.com/Anuken/Mindustry/releases/tag/v160.4)

No changes.

### 2026-09-13 [v8 Build 160.3](https://github.com/Anuken/Mindustry/releases/tag/v160.3)

No changes.

### 2026-09-12 [v8 Build 160.2](https://github.com/Anuken/Mindustry/releases/tag/v160.2)

* [2026-09-12](https://github.com/Anuken/Mindustry/commit/6df25c8308ab31eb86018556a8dcc55aa41b4afb) Coordinates passed to the world processor `setblock` instruction are truncated insteead of rounded (reverted commit [2026-06-21](https://github.com/Anuken/Mindustry/commit/cc278a3a6ef62784c7d3ab382af76650d0e8d717)).

### 2026-09-11 [v8 Build 160.1](https://github.com/Anuken/Mindustry/releases/tag/v160.1)

No changes.

### 2026-09-11 [v8 Build 160](https://github.com/Anuken/Mindustry/releases/tag/v160)

* [2026-09-08](https://github.com/Anuken/Mindustry/commit/12157feeca85e527c898cf0b4d766352392d8e76) Unicode escape sequences (`\uXXXX`) are also supported in string literals.
* [2026-09-08](https://github.com/Anuken/Mindustry/commit/04452e6ba80fd5cba59068c1996d15dcbce063a4) and [2026-09-08](https://github.com/Anuken/Mindustry/commit/cf8b1c6b34a993688615c7ea020810de754745d6) The `\"`, `\n` and `\\` escape sequences are supported in string literals. When the backslash is not followed by one of these three characters, it is interpreted as a regular character.
* [2026-09-02](https://github.com/Anuken/Mindustry/commit/fac33d08d78bbfb8f5f16a0b0e419c1ac2556b14) Allows memory blocks to store objects.
* [2026-08-30](https://github.com/Anuken/Mindustry/commit/4df53b8e04d1a23be5c852595f9ee298f26d8557) Draw commands in displays used as a source for the `draw image` operation are processed before thier content is drawn, even if the display is off-screen.
* [2026-08-30](https://github.com/Anuken/Mindustry/commit/37bf2d8c2d16b463d8faeb6e181f173a5eb59e54) Allows markers to be used as light sources (new marker type `light`).
* [2026-08-26](https://github.com/Anuken/Mindustry/commit/17f3d8930020fdd1b2ff1dc27aa61a6ef32370d5) The `@cameraX`, `@cameraY`, `@cameraWidth` and `@cameraHeight` can now only be sensed from a privileged processor. So far, these are the only privileged properties.
* [2026-08-08](https://github.com/Anuken/Mindustry/commit/53dba45410e6bd981b8276d610946405a2f7b0e5) It is now possible to sense `@memoryCapacity` on blocks (such as `@memory-cell`), not just buildings.
* [2026-08-03](https://github.com/Anuken/Arc/commit/04127890cd3d4090cdd0e5ca1d8989b0edf3c06c) **\[Arc\]** mlog parser should parse all numbers in the signed Long range (this change broke parsing unsigned longs, such as `0xffffffffffffffff`). 
* [2026-08-03](https://github.com/Anuken/Arc/commit/048e662e25422d7b8c4338a5a9f6d92f7ab9341e) **\[Arc\]** mlog parser now properly parses float/double values in scientific notation: `1.5e3` gets parsed as `1500`. 
* [2026-08-01](https://github.com/Anuken/Mindustry/commit/caa6801ec421dae00e60c9983c3966fbd03babea) `setrate` and `@ipt` are available to non-privileged processors.
* [2026-08-01](https://github.com/Anuken/Mindustry/commit/2ca5d373d5a8018cb23d6a35c3ec4c09e4ced4e8) Several new modes for the `cutscene` instruction.
* [2026-07-24](https://github.com/Anuken/Mindustry/commit/0fb3c6183e314e5b08fefc4b8da273c96f9f0e2d)
  * The `status` instruction now takes the staus as a built-in variable (e.g., `@status-wet`) instead of a status fixed keyword (`wet`). The game updates old code stored in processors or imported from the clipboard to the new syntax.
  * The `setprop` instruction now also accepts a status and its duration.
  * It is possible to sense a status on units using the built-in status variables. The returned value is the remaining duration of the status.

### 2026-07-19 [v8 Build 159.7](https://github.com/Anuken/Mindustry/releases/tag/v159.7)

No changes.

### 2026-07-13 [v8 Build 159.5](https://github.com/Anuken/Mindustry/releases/tag/v159.5)

* [2026-07-13](https://github.com/Anuken/Mindustry/commit/282f21e90342cfb3f1021df6cabd4e4e5b5bf2ac) New logic rule `musicVolume`.
* [2026-07-09](https://github.com/Anuken/Mindustry/commit/38fd53b544ed9a729cf1db7faf08ff29e16d2415) New `effect` parameter of the `spawn` instruction.

### 2026-07-11 [v8 Build 159.3](https://github.com/Anuken/Mindustry/releases/tag/v159.3)

No changes.

### 2026-07-07 [v8 Build 159](https://github.com/Anuken/Mindustry/releases/tag/v159)

* [2026-07-06](https://github.com/Anuken/Mindustry/commit/5e78db1a11aa68707aafd5a8d516c22fa67c5bef) Linked blocks can be read from remote processors using a link name or a numerical index with the `read` instruction.
* [2026-06-29](https://github.com/Anuken/Mindustry/commit/c423d24834598bf67b5a0d44ab4f921a94426ace) New sensable `LAccess` property `@flying`.
* [2026-06-21](https://github.com/Anuken/Mindustry/commit/fc867d38e6cadf2ce3eb0e46e8456bd67cef8c65) The `status` instruction now accepts even hidden statuses.
* [2026-06-21](https://github.com/Anuken/Mindustry/commit/cc278a3a6ef62784c7d3ab382af76650d0e8d717) Coordinates passed to the world processor `setblock` instruction are rounded instead of trucated.
* [2026-05-30](https://github.com/Anuken/Mindustry/commit/e11ada7ef22ab85910b235cb411a615359c51e15) New privileged `playmusic` instruction. Takes the name of the music file to play as a string.

### 2026-05-25 [v8 Build 158.1](https://github.com/Anuken/Mindustry/releases/tag/v158.1)

No changes.

### 2026-05-24 [v8 Build 158](https://github.com/Anuken/Mindustry/releases/tag/v158)

* [2026-05-18](https://github.com/Anuken/Mindustry/commit/986e99a4c5eeedc04de54d0061d66f0e4590acdd) and [2026-05-18](https://github.com/Anuken/Mindustry/commit/d2dbc5e7d596e9ec757d0cb5a9de20f8fdc54db6) Logic block configuration size (consisting of compressed mlog code and processor links configuration) is limited to 16,000 bytes.
* [2026-05-14](https://github.com/Anuken/Mindustry/commit/622c449a553ecdb0ef67485705444bf90a646536) `format` instruction textbuffer length limit change: the formatting is performed first and then the text buffer is truncated at 400 characters.
* [2026-04-24](https://github.com/Anuken/Mindustry/commit/12a9ced0700859a3292dc48a41262c640d03d53c) It is possible to sense `@armor` and `@range` on unit types.

### 2026-04-22 [v8 Build 157.4](https://github.com/Anuken/Mindustry/releases/tag/v157.4)

* [2026-04-22](https://github.com/Anuken/Mindustry/commit/9b55f270dbbc5ba603f7333e6b57e86fdd86dcc1) New mlog keywords for the `query` instruction (`circle`, `rectangle`).
* [2026-04-20](https://github.com/Anuken/Mindustry/commit/9b55f270dbbc5ba603f7333e6b57e86fdd86dcc1) New privileged `query` instruction generating a list of objects within a specific area. New `@queries` object holding the results produced by the instruction.
* [2026-04-18](https://github.com/Anuken/Mindustry/commit/2ddf32f7185d3aef5533e6e8f279c40f06cf83a5) Renamed `LAccess` properties `@lifetime` to `@bulletLifetime` and `@time` to `@bulletTime`.

### 2026-04-17 [v8 Build 157.3](https://github.com/Anuken/Mindustry/releases/tag/v157.3)

* [2026-04-17](https://github.com/Anuken/Mindustry/commit/3d691529dda10ac926eb846d939e62c8218f2f01)
  * New `bullet` (Spawn Bullet) instruction.
  * New sensable `LAccess` properties `@pingX`, `@pingY` and `@pingText`. To be sensed from a unit controlled by a player; return the coordinates and the text message of the last ping.
  * New settable properties `@lifetime` and `@time` on bullets (the `@time` property can't be sensed due to collision with the `@time` global variable).

### 2026-04-15 [v8 Build 157.2](https://github.com/Anuken/Mindustry/releases/tag/v157.2)

No changes.

### 2026-04-09 [v8 Build 157 - Beta](https://github.com/Anuken/Mindustry/releases/tag/v157)

* [2026-04-03](https://github.com/Anuken/Mindustry/commit/db3cf1fba322d20c74efa25fbadcc0b17916bb8e) When `read` fails, the output variable is set to `null`.
* [2026-03-31](https://github.com/Anuken/Mindustry/commit/b3e009b6b4100b15f46cbd6a78f82334cbd1805b) Fixed the comparison in the `jump strictEqual` instruction (previously compared references, replaced by the `equals()` method - the same as `op strictEqual`).

### 2026-03-27 [v8 Build 156.2 - Beta](https://github.com/Anuken/Mindustry/releases/tag/v156.2)

No changes.

### 2026-03-23 [v8 Build 156 - Beta](https://github.com/Anuken/Mindustry/releases/tag/v156)

* [2026-03-21](https://github.com/Anuken/Mindustry/commit/2bfe73da576b2aafff1b39d99943094378c4e4ed) The length of serialized byte arrays limited to 40,000. This puts a limit on the maximum size of a serialized processor configuration, which contains the processor's code, linked blocks and variable values.
* [2026-03-20](https://github.com/Anuken/Mindustry/commit/5c7415da1f681f1befb720b162cde798cc24abb2) New `disablePausing` game rule.
* [2026-03-15](https://github.com/Anuken/Mindustry/commit/26175c65b3b76f5703125f7ac6f4097345d6d5a7) New `large-canvas` block (increases the maximm possible size of a lookup array based on block names).
* [2026-02-28](https://github.com/Anuken/Mindustry/commit/f9fa92afc12123beedbee018df44d199deb4ef56) `LogicBlock.accumulator` is stored in map save and restored on a map load.
* [2026-02-27](https://github.com/Anuken/Mindustry/commit/6ad8d060159178345b47831b5521b701f4530439) The time already waited for a running `wait` instruction is stored in map save and restored on a map load.

### 2026-02-16 [v8 Build 155.4 - Beta](https://github.com/Anuken/Mindustry/releases/tag/v155.4)

No changes.

### 2026-02-09 [v8 Build 155 - Beta](https://github.com/Anuken/Mindustry/releases/tag/v155)

* [2026-02-08](https://github.com/Anuken/Mindustry/commit/47d28c0d20aada30b9a3a32f39e122ba0e3e14cb) New sensable `LAccess` properties `@buildX`, `@buildY`, `@building`, `@breaking`, `@selectedBlock` and `@selectedRotation`.
* [2026-02-07](https://github.com/Anuken/Mindustry/commit/67d3a9feb00571fd9f29ed43daca0daa4cfd0cb2) Added the ability to run code on a map objective completion (note this means the code runs without a logic block attached).
* [2026-02-04](https://github.com/Anuken/Mindustry/commit/025ac78e27bcf595ecc92192b27499fc7ddf6d5a) The `drawflush` instruction always clears the graphic buffer, even if the argument doesn't represent a valid display.
* [2026-01-16](https://github.com/Anuken/Mindustry/commit/f4fb105adc6e815eb1709ee70e382638626c64ab) The instruction accumulator is not decreased when an instruction yields. Guarantees that a `wait` instruction with a non-zero argument accumulates the number of instructions corresponding to the length of the wait to be run on the next frame update, regardless of the frame rate.
* [2026-01-15](https://github.com/Anuken/Mindustry/commit/f0186853ecd8743138c3cae6f2e170b709b8ed1d)
  * New sensable `LAccess` property `@maxUnits`. Returns the maximum number of units that a team can have. Can only be sensed from cores.
  * The number of active units of a given type can be read by sensing the unit type from a core.
* [2026-01-14](https://github.com/Anuken/Mindustry/commit/120fe619809ccefa0144fe04a5046f7c006e9a79) A `wait` instruction with a zero argument yields (ends the execution of the current tick), but is not executed again. Before this change, `wait 0` didn't yield and was equivalent to a `noop`.
* [2025-12-28](https://github.com/Anuken/Mindustry/commit/1a89fc9f8e441f746849341b5486343aab72a901) Allows displays to be used with `draw image` (draws the contents of another display on the current one).
* [2025-12-28](https://github.com/Anuken/Mindustry/commit/59c3b18a6f53edffbb3422c646ac6e0d3bf3dbf1) Allows textures/quad markers to use content or logic displays as their texture.

### 2025-12-21 [v8 Build 154.3 - Beta](https://github.com/Anuken/Mindustry/releases/tag/v154.3)

* [2025-12-19](https://github.com/Anuken/Mindustry/commit/b84d12407fb64be5941fee2bdd572adb5ca20b47) New `ucontrol deconstruct x y` instruction for deconstructing blocks. Requires the `logicUnitDeconstruct` game rule to be set (either use the GUI settings, or open the console and run `Vars.state.rules.logicUnitDeconstruct = true;`).

### 2025-12-18 [v8 Build 154.2 - Beta](https://github.com/Anuken/Mindustry/releases/tag/v154.2)

No changes.

### 2025-08-25 [v8 Build 151 - Beta](https://github.com/Anuken/Mindustry/releases/tag/v151)

* [2025-08-01](https://github.com/Anuken/Mindustry/commit/0320ccbccd1d257d359b0b94d98150db5fab74cb) Extension of the schematic file format (support for content ID mapping). The change is backwards compatible (older versions of Mindustry ignore the content map when present.)
* [2025-07-27](https://github.com/Anuken/Mindustry/commit/9cb3481ef20fc8fe72695612a4598c63a3b838c8) Ability to sense building requirement on block types (e.g., `@air-factory.@copper` returns the amount of copper needed to build the air factory). Returned values respect the game settings (infinite resources and build cost multiplier).

### 2025-07-26 [v8 Build 150.1 - Beta](https://github.com/Anuken/Mindustry/releases/tag/v150.1)

No changes.

### 2025-07-23 [v8 Build 150 - Beta](https://github.com/Anuken/Mindustry/releases/tag/v150)

* [2025-07-18](https://github.com/Anuken/Mindustry/commit/549fa1a065a021b1c2530b38a475bdc764ba4790) Assigning a non-numeric value to `@counter` is now effectively ignored.
* [2025-07-10](https://github.com/Anuken/Mindustry/commit/1283355f300548f7fcc35db834ceabe435ba4f5e) The `@bufferUsage` `LAccess` property has been renamed to `@bufferSize`.
* [2025-07-10](https://github.com/Anuken/Mindustry/commit/26b349e5dde7d14dc4ce69b0d8efcbcdd65133ed) The `read` and `write` instruction now recognize the `LReadable` and `LWritable` interface, making is possible for mods to integrate their objects with `read`/`write` logic.
* [2025-07-06](https://github.com/Anuken/Mindustry/commit/3d3507dec94b122e34b58a221f5eac8a57771453) The `control` instruction can control any block in the processor's range, not just blocks directly linked to it.
* [2025-07-03](https://github.com/Anuken/Mindustry/commit/0852a61caad509ab80e55492a64cf901dcd76220) `read` can access individual characters within a message block. A UTF-16 value of the character is returned. When the index is out of range, returns `null`. The size of the text in the message box can be sensed using `@bufferUsage`.
* [2025-07-02](https://github.com/Anuken/Mindustry/commit/835c8b4a6ce5c92260036f052b89d75b18e9f58d)
  * The text alignment in `draw print` is no longer an instruction keyword, but a variable. Supported alignments are mlog variables, such as `@bottomLeft` or `@center`.
  * New marker properties `textAlign` and `lineAlign`.
* [2025-07-02](https://github.com/Anuken/Mindustry/commit/b3050c299d6b0118ef8dfaa768c7bb759f3cc294)
  * New `select` instruction (a ternary operator).
  * Assigning a non-numeric value to `@counter` now sets the `@counter` to the numeric part of the value assigned, leading to generally undefined behavior.
* [2025-06-22](https://github.com/Anuken/Mindustry/commit/289889a68566cf70444e622f029e3468154047d8) Small fixes to the `read`/`write` canvas access: reading from invalid pixel index now returns `null` and the value to write is converted to an integer properly if it is an object. Note that the `write` will silently fail if the pixel value is out of range (0 to 7).
* [2025-06-17](https://github.com/Anuken/Mindustry/commit/0185b08ca766bfede446376f9de43bde7b98fd03) `read` and `write` can access individual canvas pixels.
* [2025-06-15](https://github.com/Anuken/Mindustry/commit/c27eac9bedea0ee883c16bfa62fe7da91084bfee) New marker property `outline`.
* [2025-06-14](https://github.com/Anuken/Mindustry/commit/981e954c61b9dc0b09da731dafef8edd9da563dc) New sensable property `@operations`. Returns the number of `drawflush` operations on a display since map reload (allows detecting the display needs to be redrawn).
* [2025-06-02](https://github.com/Anuken/Mindustry/commit/ea333a0a63e8dbca8d4c1c9d0ea89a8f5667a1d0) Two new operations: `op emod result a b` computes `a` modulo `b`, always returning a positive number; `op ushr result a b` computes an unsigned right-shift.
* [2025-05-25](https://github.com/Anuken/Mindustry/commit/e0940ee31adb0daae97fb2e3cba14cf704269c18) New operation `op logn result a b`. Computes the logarithm of `a` in base `b`.
* [2025-05-14](https://github.com/Anuken/Mindustry/commit/f99153e2efb56a15dec83c959a6820c3cd925589) New operation `op round`. Rounds the value to the nearest integer.
* [2025-05-12](https://github.com/Anuken/Mindustry/commit/9730bbd58d002a23f98cf5cc7efd7013fec686bb) New operation `op sign`. Returns `0` only when the operand is strictly equal to `0`, `-1` for negative and `1` for positive numbers.
* [2025-05-11](https://github.com/Anuken/Mindustry/commit/159813a7fdd6a45b18bd9244e83a2117284938da) New `unpackcolor` instruction.
* [2025-05-08](https://github.com/Anuken/Mindustry/commit/34151f13d6924140343150fd1e41a00c0c877668) The `@counter` is set back to numeric value at the start of the execution of each instruction. It is now impossible to assign `null` or an object value to `@counter` in any way - all such assignments (regardless of the actual assignment mechanism) are effectively ignored.

### 2025-05-01 [v8 Build 149 - Beta](https://github.com/Anuken/Mindustry/releases/tag/v149)

* [2025-04-28](https://github.com/Anuken/Mindustry/commit/0fca48b627c3776d613103c95b71dc61918bc0fc) Mlog parser now recognizes the `0xFFFFFFFF80000000` literal and the corresponding value in binary representation (i.e. `Integer.MIN_VALUE`). The only unparseable numbers left are `-9223372036854775808` (i.e. `Long.MIN_VALUE`) in any representation, values from `0x8000000000000001` to `0x800000000000000F` in hexadecimal representation and the value `0b1000000000000000000000000000000000000000000000000000000000000001` in binary representation.

### 2025-04-21 [v8 Build 148 - Beta](https://github.com/Anuken/Mindustry/releases/tag/v148)

* [2025-04-19](https://github.com/Anuken/Mindustry/commit/757188b270388c705f80bae2782aec93e81c8e74) Color literals for named colors (e.g. `%[red]`).
* [2025-04-18](https://github.com/Anuken/Mindustry/commit/c3e2bcf2e75ce0a2e21819342a6abc7989cb6498) New sensable property `@bufferUsage`. The property returns the number of commands in the graphics buffer of a display.
* [2025-04-17](https://github.com/Anuken/Mindustry/commit/264d13f827980707a7aac6743ec02058c5ff5794) New sensable properties `@displayHeight` and `@displayWidth`, returning display size in pixels. Added to support tileable displays.
* [2025-04-08](https://github.com/Anuken/Mindustry/commit/ba21959c15b7e3148deaa51eedb0139028128ee3) `sensor @size` returns the length of a string value.
* [2025-04-04](https://github.com/Anuken/Mindustry/commit/923a66863183a88b1590c8c542509c221980f421) `read` can access characters within string values. A UTF-16 value of the character is returned. When the index is out of range, returns `null`.
* [2025-04-04](https://github.com/Anuken/Mindustry/commit/6a21b12b11756fd366a6cfe62e17a01da3848cc5) New sensable property `@memoryCapacity`.
* [2025-04-04](https://github.com/Anuken/Mindustry/commit/bd0436bbffa9e64a436c5af6b37ea1383fb3685d) Fixes a bug which prevented parsing of numeric literal giving the value of `-(2^31)` in any form (decimal, float, hex, binary). This value still can't be parsed when expressed as an unsigned 64bit integer (i.e. `0xFFFFFFFF80000000` or the corresponding value in binary).
* [2025-03-04](https://github.com/Anuken/Mindustry/commit/96ca7f797fd0f1028e603a8b0d86bb46eb463a1d) Instruction scheduling change: all the accumulator capacity is used in each tick.
* [2025-02-09](https://github.com/Anuken/Mindustry/commit/b0f27c94bc18e756db3de6a4a73f5b6d82bebaa9) `read` and `write` can access existing variables by name (including `@counter`) from other processors.
* [2025-02-06](https://github.com/Anuken/Mindustry/commit/108b101669dc14edd4ac4c853a12be5678114190) New sensable properties `@totalPayload` and `@payloadCapacity`, objects and units can be sensed to see whether they hold a payload contents (similarly to sensing whether they hold items/liquids).
* [2025-02-06](https://github.com/Anuken/Mindustry/commit/9801dbdfd277009ba7553d098cb347eb65907e4f) New LogicRule `canGameOver`
* [2025-02-05](https://github.com/Anuken/Mindustry/commit/d01bc95c05ef55e56f31c9dfccdf332d606be34a) Support for `team` in the `lookup` instruction
* [2025-02-05](https://github.com/Anuken/Mindustry/commit/c4e25e312f36b1dfaa4dc48fbc080960c7a1ff56) New `printchar` instruction. Takes either a number, which is converted to an UTF-16 character and printed, or a Mindustry content, in which case the corresponding icon is printed.
* [2025-02-04](https://github.com/Anuken/Mindustry/commit/a2f196a50e0bd0692da57b4ba7d53b76ec2302c4) New LogicRule `unitMineSpeed`
* [2024-11-29](https://github.com/Anuken/Mindustry/commit/18955d6604ed7af440108e474ddd220f2477c3ed) Change in displaying numbers (affects emulators and compile-time evaluation of `print` instructions)
* [2024-09-15](https://github.com/Anuken/Mindustry/commit/aafdd35796bca850054199499d06ff4aed92b8f5) New `ulocate` building type `shield`.
* [2024-08-06](https://github.com/Anuken/Mindustry/commit/bace523de4302ac35ed81821d8661abb237a0605) New argument to the `playsound` instruction
* [2024-08-03](https://github.com/Anuken/Mindustry/commit/27f20b7a363526d5511b29387f1287c12a28494c) New parameter to the `message` instruction
* [2024-07-07](https://github.com/Anuken/Mindustry/commit/82bcf5966ebffbe6a8ba47b2928f5fe17ee2bdf0) New sensable properties `@currentAmmoType`, `@velocityX`, `@velocityY`. New LogicRule `dragMultiplier`.
* [2024-06-16](https://github.com/Anuken/Mindustry/commit/58dbc5104f17858558262c69b482e35ad5bfcb4b) New `clientdata` instruction
* [2024-06-16](https://github.com/Anuken/Mindustry/commit/56b0deb9100bcd20a2aa09894581b3f8f1876f27) Removed `@solid` variable, new sensable property `@solid`.
* [2024-04-12](https://github.com/Anuken/Mindustry/commit/780f13be57ba98f4fd8c4d9ad9c2cfbcc9c261a5) New instruction `playsound`
* [2024-03-30](https://github.com/Anuken/Mindustry/commit/a8588c38b404d9067148efa176aa792bffafb8cd) New instructions `weathersense`, `weatherset`
* [2024-03-03](https://github.com/Anuken/Mindustry/commit/f18a61d579a1bb11bff16f5261bf7e7d3ec35b07) `@shield` is a settable property (world processor)
* [2024-02-06](https://github.com/Anuken/Mindustry/commit/e3b24ac9800436893df09a008972ffaa62470415) New `draw` subcommands `translate`, `rotate`, `scale`, `reset`.
* [2024-02-02](https://github.com/Anuken/Mindustry/commit/e1a5484074be243bb4418f7f010b791c22678a98) Mods can add effects
* [2024-01-31](https://github.com/Anuken/Mindustry/commit/6a429184aafa2097d8aaa8b5f2e777752f365acd) Added new markers (`quad`) and marker properties (`posi`, `uvi`, `colori`)
* [2024-01-20](https://github.com/Anuken/Mindustry/commit/9d4f5ff87ccf977d181e2db9e9023d00e6ed2290) Fixes wait instruction inconsistency
* [2023-12-15](https://github.com/Anuken/Mindustry/commit/8ab37c5ce44ae04b8263511f709592d5310455bf) Various updates to markers (branch merge)
* [2023-12-12](https://github.com/Anuken/Mindustry/commit/68b06fdea695603b759c255759af684f6bee42c1) Allow fetching `unitCount` by type, and `buildCount` without type
* [2023-12-02](https://github.com/Anuken/Mindustry/commit/862d3153d94f620e1793177b7e6d4752a999dd24) New `format` and `localeprint` instructions, various networking logic updates
* [2023-11-23](https://github.com/Anuken/Mindustry/commit/5f06ce0bff9a9495d4ec6740914b8970cae774ba) New `draw print` variant for graphical output of the text buffer
* [2023-10-31](https://github.com/Anuken/Mindustry/commit/1d051b5c16447c60fea71664c2817b7d668fd85c) New property `@armor`, properties `@speed`, `@armor`, `@health` made settable
* [2023-10-06](https://github.com/Anuken/Mindustry/commit/84dc5550ab647bba578ee70ef111182c11ea7047) `wait` instruction yields execution, new parameter for `message` to return status
* [2023-09-28](https://github.com/Anuken/Mindustry/commit/4ddd1f7ca066ccf15c3880f00dfde275b0928bcb) New camera position properties (`@cameraX`, `@cameraY`, `@cameraWidth`, `@cameraHeight`)
* [2023-09-27](https://github.com/Anuken/Mindustry/commit/8c777e79fa28385b28c1a753bbb7a5fb5d0a440c) New `marker` instruction (later supplanted by `makemarker` and `setmarker`)
* [2023-09-21](https://github.com/Anuken/Mindustry/commit/78b4d366ccc21af04560a74ac2195e6ffdfdee26) New `explosion` parameter `effect`
* [2023-09-20](https://github.com/Anuken/Mindustry/commit/cc4efdd4281960b99c8388987f0b5ed338a18731) Prevent objects from being set to `@counter`
* [2023-09-12](https://github.com/Anuken/Mindustry/commit/be525df065b0dea93c57b0a4020eb1835fa023d9) New LogicRule `ban`, `unban`
