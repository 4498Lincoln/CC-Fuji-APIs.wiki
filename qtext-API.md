The qtext API provides various functions centered around the term API. It's name means "quick text," as it is used to reduce programming time, with the possible cost of less fine tuning.

## Text functions

### Emulating print() on monitors

`qtext.emPrint()` allows you to mimic the `print()` function by going to the next line and automatically scrolling if necessary.

`qtext.emPrint()` accepts:
1. string: Text to write
2. _table_: Functions provided by a monitor you want to use. These can be retrieved using `peripheral.wrap()`. If nothing is provided, then the computer's screen is used.

Italics means optional.
```lua
-- Example usage which "prints" the variable i from a for loop to a monitor on top of the computer, demonstrating the newline functionality
local myMonitor = peripheral.wrap("top")
for i=1,35 do
    qtext.emPrint(i, myMonitor)
    qtext.emPrint(i, myMonitor)
end
```

### Background and text color functions

`qtext.blit()` is used to write text to the screen using a specified background color, along with the option to make a newline on the screen like how `print()` does. `qtext.blit()` uses the current text color, and then reverts back to the old background color after the string has been written to the display. It has the option to be used on a monitor instead of a computer.

`qtext.blit()` accepts:
1. string: Text to write
2. number: Background color
3. _boolean_: Adds a newline automatically if true. By default, this is false.
4. _table_: Functions provided by a monitor you want to use. These can be retrieved using `peripheral.wrap()`. If nothing is provided, then the computer's screen is used.

Italics means optional.

There is another function called `qtext.tlit()` which is almost identical to `qtext.blit()`, except it controls the text color and not the background color.
```lua
-- Example usage which writes the text "Hello world!" to the screen with a green background
qtext.blit("Hello world!", colors.green)

-- Example usage which writes the text "Tomatoes" to the screen with a red text color with an automatic newline
qtext.tlit("Tomatoes", colors.red, true)

-- Example usage which writes the text "Oranges" to a monitor on top of the computer with an orange text color
local myMonitor = peripheral.wrap("top")
qtext.tlit("Oranges", colors.orange, false, myMonitor)
```

## Cursor functions

### Offsetting the cursor

`qtext.cursorOffset()` is used to change the position of the cursor relative to where it was.

`qtext.cursorOffset()` accepts:
1. number: Columns (x) to offset
2. number: Rows (y) to offset
2. _table_: Functions provided by a monitor you want to use. These can be retrieved using `peripheral.wrap()`. If nothing is provided, then the computer's screen is used.

Italics means optional.
```lua
-- Print "Parent A" to 1, 1, and then several other strings on different lines
term.clear()
term.setCursorPos(1, 1)

print("Parent A")
qtext.cursorOffset(2, 0)
print("Child A1")
qtext.cursorOffset(2, 0)
print("Child A2")
qtext.cursorOffset(2, 0)
print("Child A3")

--[[ This should output:
Parent A
  Child A
  Child B
  Child C
]]--

-- Print "Parent B" to 1, 1 on a monitor on top of the computer, and then several other strings on different lines
local myMonitor = peripheral.wrap("top")
myMonitor.clear()
myMonitor.setCursorPos(1, 1)

print("Parent B")
qtext.cursorOffset(2, 0)
print("Child B1")
qtext.cursorOffset(2, 0)
print("Child B2")
qtext.cursorOffset(2, 0)
print("Child B3")

--[[ This should output:
Parent B
  Child B1
  Child B2
  Child B3
]]--
```

### Setting columns (x) and rows (y) independently

`qtext.setCursorX()` and `qtext.setCursorY()` allow you to set the x and y positions of the cursor independent of each other.

They both accept:
1. number: x/y position to set independently (for example, setting the x of the cursor while leaving the y of the cursor unchanged)
2. _table_: Functions provided by a monitor you want to use. These can be retrieved using `peripheral.wrap()`. If nothing is provided, then the computer's screen is used.

```lua
-- Example usage of qtext.setCursorX()
local defaultGateValues = {
 ["orange"] = false
 ["blue"] = true
}

term.write("Orange gate")
qtext.setCursorX(20)
term.write("Default: " .. tostring(defaultGateValues["orange"]))

term.write("Blue gate")
qtext.setCursorX(20)
term.write("Default: " .. tostring(defaultGateValues["blue"]))

--[[ This should output:
Orange gate        Default: false
Blue gate          Default: false
--]]
```