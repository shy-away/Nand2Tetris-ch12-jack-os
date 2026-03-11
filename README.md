# Nand2Tetris Jack OS

This repo contains my implementations of each of the OS classes used in Jack programs. This project was created for chapter 12 of the [Nand2Tetris curriculum](https://www.nand2tetris.org/).

## Explanation

These OS files are used in Jack programs, so it would make sense to include a Jack program to demo them. However, these OS files make any Jack program too large for the [Nand2Tetris online IDE's VM translator](https://nand2tetris.github.io/web-ide/vm) to execute.

Instead, I believe the easiest way for others to demo each of my OS classes is to use the tests offered by the Nand2Tetris software package.

So, this repo is simply a collection of all the tests, bundled with my implementations of each corresponding OS class. Each folder contains a `Main.jack` test file, alongside my implementation of the corresponding OS class, e.g. `OutputTest/Output.jack`.

For clarity, when a Jack program uploaded to the online IDE doesn't contain an OS file that is nevertheless used, e.g. creating an `Array` without including an `Array.jack` in the program, the online VM emulator uses a built-in version that doesn't count towards the number of VM commands; whereas explicitly including OS classes does increase the number of VM commands, evidently beyond what the online IDE can handle. This "built-in by default" behavior also allows unit-testing OS files, since if, for example, my `Output.jack` uses something from the `String` library, the online IDE will simply use its built-in `String` implementation, letting me focus on building my `Output.jack`.

## Usage

Generally, to run any test:
* Download this repo
* Upload the folder you'd like to demo to the [online Jack compiler](https://nand2tetris.github.io/web-ide/compiler)
  * Click the folder icon in the top left, navigate to the folder, e.g. the whole `ArrayTest/` folder, and upload the entire folder.
* Click `Compile` and then `Run`, which will redirect you to the VM translator, which will now contain the compiled code.
* Set the speed slider to an appropriate speed (usually the maximum, `Fast`), and click the Run icon `>>`.

**Note**: Some tests use graphical output; other tests output values to specific RAM addresses. To navigate to any RAM address, type the address in one of the RAM panels of the VM translator (there are two; either works) and hit Enter or click the blue arrow button next to the RAM address text input (a tooltip will say `Scroll to address`).

To see exactly what each test is doing, I recommend looking directly at the test files. They're mostly self-explanatory, and Jack is a simple language. Additionally, the curriculum authors have included many comments to explain the tests.

**Test-specific instructions/notes**:

* [ArrayTest](#arraytest)
* [KeyboardTest](#keyboardtest)
* [MathTest](#mathtest)
* [MemoryTest and MemoryDiag](#memorytest-and-memorydiag)
* [OutputTest](#outputtest)
* [ScreenTest](#screentest)
* [StringTest](#stringtest)
* [SysTest](#systest)

### ArrayTest

Outputs values to RAM addresses `8000` to `8003`. In order, they should be `222`, `122`, `100`, and `10`.

### KeyboardTest

Uses graphical output, and requires keyboard input. Click the `Enable Keyboard` button beneath the screen to let the VM emulator capture keyboard input. Follow the prompts to demo my Keyboard class.

### MathTest

Outputs values to RAM addresses `8000` to `8013`, sequentially testing integer multiplication, integer division, square roots, and basic min/max/abs functions. See [`MathTest/Main.jack`](MathTest/Main.jack) for details.

**Note**: In Jack, every multiplication or division operation is *compiled* to a `Math.multiply` or `Math.divide` call respectively. So, while `MathTest/Main.jack` may use the expression `2 * 3`, the compiled VM code is actually `push 2`, `push 3`, and then `call Math.multiply 2`. This occurs on lines 8-10 in the compiled VM code. This also means `2 * 3` produces exactly the same compiled output as `Math.multiply(2, 3)`.

### MemoryTest and MemoryDiag

The main tests are in `MemoryTest/`, and `MemoryDiag/` is meant for more in-depth probing (and troubleshooting; `Diag` is short for "diagnosis"). I've included identical copies of my `Memory.jack` implementation in each folder.

**MemoryTest** outputs values to RAM addresses `8000` to `8005` as follows:

| RAM | Value |
| :- | -: |
| 8000 | 333 |
| 8001 | 334 |
| 8002 | 222 |
| 8003 | 122 |
| 8004 | 100 |
| 8005 | 10 |

See [`MemoryTest/Main.jack`](MemoryTest/Main.jack) for more details.

**MemoryDiag** is more intricate. RAM address `17000` is used as a tracking address, to verify what step of the program is currently executing. RAM addresses `17001` to `17008` are used for displaying allocated object addresses. You can run this test at the default speed (middle of the slider) and observe the number at address `17000` tick up. See [`MemoryDiag/Main.jack`](MemoryDiag/Main.jack) for more details.

**Note**: `Memory.jack` and a few other of my classes contain a Jack workaround to directly manipulate RAM addresses. Using a variable of type `Array` allows access to bracket syntax *before instantiating that variable as an array*. Additionally, Jack array access works by adding the base address of the array object and the integer in the brackets, and then accessing that word in memory directly. This allows the following trick:

```
var Array arr;

let arr = 3000;   // not broken...

let arr[3] = 29;  // directly sets RAM[3000 + 3] to 29
```

The clearest examples are in my implementations of the `Memory.peek()` and `Memory.poke()` functions, but I've used this trick in many places.

### OutputTest

Outputs text to the screen; no input required. See [OutputTest/Output.jack](OutputTest/Output.jack) for more details.

### ScreenTest

Draws a simple picture to the screen. The picture demos the functions `Screen.drawLine()`, `Screen.drawRectangle()`, `Screen.drawCircle()`, and `Screen.setColor()` to invert the colors of the house's window and door.

### StringTest

Outputs text to the screen; no input required. See [StringTest/String.jack](StringTest/String.jack) for more details.

### SysTest

Uses graphical output, and requires keyboard input. Click the `Enable Keyboard` button beneath the screen to let the VM emulator capture keyboard input. Follow the prompts to demo my implementation of the function `Sys.wait()`. The second message should appear after *roughly* two seconds, but the timing is far from exact.

**Note**: `Sys.error()` is not explicitly tested, though it is relatively simple. However, `Sys.init()` and `Sys.halt()`, though also not explicitly called in the test file, *are* in fact tested. By convention, all compiled Jack programs begin with a call to `Sys.init()`, which in turn (1) initializes all OS classes, then (2) calls `Main.main()`, and finally (3) halts the program using `Sys.halt()`. You can verify this by setting the VM emulator to minimum speed (`Slow`), resetting it (using the rewind button `|<<`), and then observing the emulator move through `function Sys.init 0` as its first action. Eventually, the function uses the VM command `call Main.main 0`, kicking off the test itself. Then, pause the VM emulator, adjust the speed back up to the maximum `Fast`, and resume the emulator to execute the test (without forgetting to enable the keyboard). Once the test is over and the final message appears, the execution of `Sys.halt()` can be observed by pausing the VM emulator, adjusting the speed back down to `Slow`, and then resuming the emulator, observing the infinite loop in `function Sys.halt 0`.