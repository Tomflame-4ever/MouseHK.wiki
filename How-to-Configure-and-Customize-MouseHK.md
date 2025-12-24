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
>

### Mouse Clicks

- #### LeftClick

- #### RightClick

- #### MiddleClick

### Extra Buttons

- #### Button4

- #### Button5



## BehaviorModifiers

### PrecisionMode

### ScrollMode

### ClickHolder



## Options

### SuppressKeys

### StartActive



## Hotkeys

### ToggleMouse

### ReloadScript
