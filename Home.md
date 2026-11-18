# LOCAL MOTIONTRAIL WIKI

Welcome to the wiki!

## Basics
Local MotionTrail is a side tool for animators to generate motions trails traced from the point of view of a defined camera.\
It is based on locators only to stay visible while hiding curve controllers.

\______________________

Each motion trail is parented under it's camera and can be fully cleaned from the scene by deleting it system's root transform or using different levels of cleaning in the UI.

The motions trails don't need any script to work, only to create and recalculate them at any point, they however aren't updating automatically but are fast to calculate and include options like pooling and recycling of existing locators to increase the efficency and readability.

## Interface

<img width="812" height="455" alt="Expanded Default UI" src="https://github.com/user-attachments/assets/562f3234-4f3e-4bf6-b488-059f30e500c7" />
<img width="262" height="312" alt="Contracted Default UI" src="https://github.com/user-attachments/assets/905e60ae-9720-4584-808f-29c98d62b53d" />

_Default expanded and compacted interfaces_

### <u>Setup</u>
**System** and **Camera** fields are required.
\
\
● <u>**System:**</u>\
Set a new system name or set the name/pick **a system** or it's **camera/target locator**.
\
\
\
● <u>**Camera:**</u>\
Set or pick a camera.\
_Middle mouse on pick button allows to get active viewport's camera_
\
\
\
● <u>**Range:**</u>\
Set the frame ranges in which to calculate the system's motion trail.

-Slider: Range from the slider under the timeline\
-Anim: Range from the timeline's start and end included\
-Custom: Custom start and end range
\
\
\
● <u>**Step:**</u>\
Set the frame(s) step between each motion trail cross. Can have decimals and be negative.
\
\
\
● <u>**Pool:**</u>\
Set the maximum number of crosses and trails to create. If reached, oldest elements will be reused.\
_Value 0 disables the pool feature_
\
\
\
● <u>**Dist:**</u>\
Set crosses and trails' distance from camera.
\
\
The bottom button changes depending on if the system exists or not.\
<img width="413" height="40" alt="Bottom button UIs" src="https://github.com/user-attachments/assets/14b5c73a-b18d-4114-a6c5-c5eb06e16dfd" />\
_Left: Build system button  -  Right: Calculate button_

_

### <u>Calculate</u>
You can launch the calculate of multiple instances in a row by pressing their button even while a calcul is ongoing or use extra key combinaisons:\
-**Ctrl + Middle mouse**: Calculate all instances\
-**Ctrl + Shift + Middle mouse**: Calculate all instances starting by current window's index
\
\
**<u>Performance tip:</u>**\
**Locking elements rebuild**
<img width="28" height="28" alt="Elements rebuild enabled UI" src="https://github.com/user-attachments/assets/4cf47524-2415-4546-82a9-39569df78fd3" />
to
<img width="28" height="28" alt="Elements rebuild lock UI" src="https://github.com/user-attachments/assets/2b92aeae-66d3-4b8f-ab25-f0074f3d8f68" /> to prevent rebuilding existing elements and **setting a pool value** can help to speed up calculate time.

_

## Public commands
Python commands usable with Local_MotionTrail module.
\
\
**Load()**\
Load/Create Local_MotionTrail instance.\
`Load( multi_windows=True, keep_win_pref=False, expanded=True )`

**<u>Parameters:</u>**\
**'multi_windows' (bool):** Create a new window instance of the tool.

**'keep_win_pref' (bool):** Keep window preferences as position or size.\
_→ Note: If multiple windows, each one will have it's own window preferences saved following their incremented name._

**'expanded' (bool):** Build expanded or contracted window by default.

___

**Build_Window**\
Build instance window.\
`Build_Window( self, self_idx:int, expanded:bool, init=False, partial_empty=None )`

**<u>Parameters:</u>**\
**'self' (None/Local_MotionTrail_Window):** class object. If None, autofilled with the help of 'self_idx'.

**'self_idx' (int):** class object index in global_win_instances.

**'expanded' (bool):** If True, rebuild as expanded. If False, rebduild as contracted.

**'init' (bool):** If false, recover window's position.

**'partial_empty' (bool):** _(To ignore) Extra 'False' argument from partial() when function call includes argument(s)._

___

**Build_System**\
Build system assuming self.ui_data values are correct.\
`Build_System( self, self_idx:int, partial_empty=None )`

**<u>Parameters:</u>**\
**'self' (None/Local_MotionTrail_Window):** class object. If None, autofilled with the help of 'self_idx'.

**'self_idx' (int):** class object index in global_win_instances.

**'partial_empty' (bool):** _(To ignore) Extra 'False' argument from partial() when function call includes argument(s)._

___

**Calculate**\
Calculate motion trail.\
`Calculate( self, self_idx:int, partial_empty=None )`

**<u>Parameters:</u>**\
**'self' (None/Local_MotionTrail_Window):** class object. If None, autofilled with the help of 'self_idx'.

**'self_idx' (int):** class object index in global_win_instances.

**'partial_empty' (bool):** _(To ignore) Extra 'False' argument from partial() when function call includes argument(s)._

___

**Calculate_All**\
Call Calculate() for multiple instances.\
`Calculate_All( idx_range=None )`

**<u>Parameters:</u>**\
**'idx_range' (None/int/list/tuple):** Instance index(es) to calculate.\
_→ -None: Calculate all instances._\
_→ -Int: Calculate specific instance index._\
_→ -List/Tuple:_\
_If one value, start from this index on the instances list [value0 :]_\
_Else start by index first value and end at index second value included [value0 : value1[_

___

**Clear_Element**\
Clear duplicates of an element.\
`Clear_Element( self, self_idx:int, element_idx:int, skip_warning=False, partial_empty=None )`

**<u>Parameters:</u>**\
**'self' (None/Local_MotionTrail_Window):** class object. If None, autofilled with the help of 'self_idx'.

**'self_idx' (int):** class object index in global_win_instances.

**'element_idx' (int):** Element index ( 1:cross, 2:trail ).

**'skip_warning' (bool):** Used by calculate, skip already cleared element warning.

**'partial_empty' (bool):** _(To ignore) Extra 'False' argument from partial() when function call includes argument(s)._

___

**Delete_System**\
Delete system.\
`Delete_System( self, self_idx:int, partial_empty=None )`

**<u>Parameters:</u>**\
**'self' (None/Local_MotionTrail_Window):** class object. If None, autofilled with the help of 'self_idx'.

**'self_idx' (int):** class object index in global_win_instances.

**'partial_empty' (bool):** _(To ignore) Extra 'False' argument from partial() when function call includes argument(s)._

___

**Close**\
Close a specific instance and it's window.\
`Close( self_idx:int )`

**<u>Parameters:</u>**\
**'self_idx' (int):** class object index in global_win_instances.

___

**Close_All**\
Close all instances and their window.\
`Close_All()`

___

**Print_Global**\
Print global window instances.\
`Print_Global()`

___

**Print_Data**\
Print data from each global window instances.\
`Print_Data( self_idx=None )`

**<u>Parameters:</u>**\
**'self_idx' (None/int):** If None, print for every instances else the instance at called index.

___

**InView (Experimental)**\
Set in view only value for system.\
`InView( self_idx:int, state:bool )`

**<u>Parameters:</u>**\
**'self_idx' (int):** class object index in global_win_instances.

**'state' (bool):** Attribute value.

___

Thank you for reading the wiki, feedback and issue report are greatly welcomed. Hopefully this tool can be useful to you