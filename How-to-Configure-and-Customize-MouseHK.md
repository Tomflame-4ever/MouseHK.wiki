You can easily edit MouseHK's behavior and keys. Inside the MouseHK-Config configuration folder, there is a file called MouseHK.ini, which you can open in any text editor (such as Windows Notepad) or IDE (such as Visual Studio Code) and edit the values that the script works with. This guide will help you understand what all the values do and how you can change them.

# MouseHK.ini

.ini files are a special type of file used to store or modify specific values within a program that detects them. In this case, the MouseHK script. This ini file contains sections of values for specific functions in the script and function names that connect directly to the script code with the following format:

```
;Comment 1
[Section1]
;Comment 2
Key1=Value1
Key2=Value2
[Section2]
;Comment 3
Key3=Value3
Key4=Value4
```

In the case of MouseHK, if it does not detect that the .ini file is in the MouseHK-Config folder in the same path as the script, it will work with the default values with which it is configured from the start of the installation.

## Movement

All values related to cursor movement behavior use numerical values compatible with decimals using periods.

### BaseSpeed:

>The initial speed of the cursor movement before accelerating.
>
>Default value: `2`

### MaxSpeed:

>The maximum speed the cursor can reach after accelerating.
>
>Default value: `35`

### Acceleration:

>Acceleration factor of the cursor from base speed to maximum speed. A higher value means faster acceleration.
>
>Default value: `1.5`

### PrecisionSpeed:

>Constant cursor speed while holding down the Scroll Modifier
>
>Default value: `4`

## Scroll
 
All values related to the behavior of the scroll that is activated when using the movement keys together with the Scroll Modifier. Use numerical values compatible with decimals using a period.

### ScrollDelay

>Delay of the vertical and horizontal scroll function to advance. Lower values mean faster scrolling.
>
>Default value: `6`

## Controls

All values related to key assignments for controlling MouseHK functions when the script is active. Use key assignment values. You can assign multiple values to a single function separating them with spaces and a pipe character.

### Cursor Movement

>- #### Up
>
>Key assigned for moving up the cursor when script is active, also used for scrolling up when scroll modifier is held.
>
>Default value: `W | O`
>
>- #### Down
>
>Key assigned for moving down the cursor when script is active, also used for scrolling down when scroll modifier is held.
>
>Default value: `S | L`
>
>- #### Left
>
>Key assigned for moving left the cursor when script is active, also used for scrolling left when scroll modifier is held.
>
>Default value: `A | K`
>
>- #### Right
>
>Key assigned for moving right the cursor when script is active, also used for scrolling right when scroll modifier is held.
>
>Default value: `D | ; | Ñ`

### Mouse Clicks

>- #### LeftClick
>
>Key assigned for executing a normal click on cursor's position, can be held using clickholder modifier.
>
>Default value: `E | I`
>
>- #### RightClick
>
>Key assigned for executing a secondary click on cursor's position, can be held using clickholder modifier.
>
>Default value: `Q | P`
>
>- #### MiddleClick
>
>Key assigned for executing a middle click on cursor's position, can be held using clickholder modifier.
>
>Default value: `F | J`

### Extra Buttons

>- #### Button4
>
>Key assigned for executing the function of the lateral mouse button "4", normally making you go back to the previous page on browser, it will execute the function to go up to the top of the current page (Home button) when scroll modifier is held.
>
>Default value: none
>
>- #### Button5
>
>Key assigned for executing the function of the lateral mouse button "5", normally making you return to the next page on browser, it will execute the function to go down to the end of the current page (End button) when scroll modifier is held.
>
>Default value: none

## BehaviorModifiers

All values related to special keys you can hold to change the functionality of the main controls. Use key assignment values. You can assign multiple values to a single function separating them with spaces and a pipe character.

### PrecisionMode

>Modifier cabable of temporarily disabling the acceleration on the cursor movement and have a different speed than the initial speed of the normal movement when is held. interacts with functions Up, Down, Left and Right.
>
>Default value: `Shift`

### ScrollMode

>Modifier capable of temporarily changing the movement keys function from moving the cursor to controlling the vertical and horizontal scroll of the section the cursor is hovering in when is held. interacts with functions Up, Down, Left and Right.
>
>Default value: `Space`

### ClickHolder

>Modifier capable of temporarily changing the behavior of the clik keys to be toggleable, press modifier + click to activate, then press the same click or the modifier + click again to release. interacts with functions LeftClick, RightClick and MiddleClick.
>
>Default value: `Shift`

## Options

### SuppressKeys

### StartActive



## Hotkeys

### ToggleMouse

### ReloadScript
