### About
exploit gui lib
![script panel v2 with 4 scripts active in become fumo](https://cdn.discordapp.com/attachments/865987051107123201/865987059008798730/unknown.png)
### Setup


![panel demonstration](https://cdn.discordapp.com/attachments/865987051107123201/865988603678294026/unknown.png)

in order to get the panel, you first have to run
```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/ceat-ceat/stuff/main/scriptpanelv2"))()
```
in any script to load up the panel. this assigns a metatable to _G.ScriptPanelv2 that contains a function for you to add your interface.
to add a script panel, you run `_G.ScriptPanelv2:AddScript(string Name,)` where `Name` is the text you want to display at the top of the column and returns a [`Script Interface Object`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#script-interface-object). this will create the base of the entire interface for your script

![the beginning of an interface](https://cdn.discordapp.com/attachments/865987051107123201/865990614646915092/unknown.png)
# _**_G.ScriptPanelv2**_
## Functions
### [`Script Interface Object`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#script-interface-object) AddScript(`string` Name,`Color3` Color,[`EnumItem`](https://developer.roblox.com/api-reference/datatype/EnumItem) [Item SortOrder](https://developer.roblox.com/api-reference/enum/SortOrder),[`EnumItem`](https://developer.roblox.com/api-reference/datatype/EnumItem) [Category SortOrder](https://developer.roblox.com/api-reference/enum/SortOrder))

Creates the base of the [`Script Interface Object`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#script-interface-object)'s ui and returns a [`Script Interface Object`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#script-interface-object)

Item SortOrder determines how the interface should order its [`Items`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#item) while Category SortOrder determines how the interface should order its [`Categories`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#category). Both accept [`Enum.SortOrder.Name`](https://developer.roblox.com/api-reference/enum/SortOrder), [`Enum.SortOrder.LayoutOrder`](https://developer.roblox.com/api-reference/enum/SortOrder), or nil, in which case it will default to [`Enum.SortOrder.Name`](https://developer.roblox.com/api-reference/enum/SortOrder)

### [`Script Interface Object`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#script-interface-object) GetScript(`string` Name)

returns a [`Script Interface Object`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#script-interface-object) with the same name as specified, if any

# _**Script Interface Object**_
## Functions
### [`Item`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#item) AddItem(`string` ItemType name, `table` Config table)
adds an interactable item to the script interface and returns and [`Item`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#item)

### [`Item`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#item) GetItem(`string` Name)
returns an [`Item`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#item) in the [`Script Interface Object`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#script-interface-object) with the same name as specified, if any

### [`Category`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#category) AddCategory(`string` Name,[`EnumItem`](https://developer.roblox.com/api-reference/datatype/EnumItem) [SortOrder](https://developer.roblox.com/api-reference/enum/SortOrder),`double` LayoutOrder)
adds a new list under the main script list with the specified name and the same color as the main script list and returns a [`Category`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#category)

SortOrder determines how the [`Category`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#category) will order its [`Items`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#item). It Accepts [`Enum.SortOrder.Name`](https://developer.roblox.com/api-reference/enum/SortOrder), [`Enum.SortOrder.LayoutOrder`](https://developer.roblox.com/api-reference/enum/SortOrder), or nil, in which case it will default to [`Enum.SortOrder.Name`](https://developer.roblox.com/api-reference/enum/SortOrder)

LayoutOrder determines what order the category should be displayed with other categories if the [`Script Interface Object`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#script-interface-object)'s SortOrder is [`Enum.SortOrder.LayoutOrder`](https://developer.roblox.com/api-reference/enum/SortOrder)

### [`Category`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#category) GetCategory(`string` Name)
returns a [`Category`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#category) in the [`Script Interface Object`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#script-interface-object) with the same name as specified, if any

### `void` Remove()
removes the [`Script Interface Object`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#script-interface-object) and everything in it from the main interface, should be used in a kill script function

# _**Category**_
![Category](https://cdn.discordapp.com/attachments/865987051107123201/866001612622790676/unknown.png)

## Functions
### [`Item`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#item) AddItem(`string` ItemType name, `table` Config table)
adds an interactable item to the [`Category`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#category) ui and returns and [`Item`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#item)

### [`Item`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#item) GetItem(`string` Name)
returns an [`Item`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#item) in the [`Category`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#category) with the same name as specified, if any

### `void` Remove()
removes the [`Category`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#category) and everything in it from the script interface

# _**Item**_
## Functions
### `void` Remove()
removes the [`Item`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#item) from the [`Script Interface Object`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#script-interface-object)/[`Category`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#category) interface

## ItemTypes
## String

Gives the user a textbox to type in


![String ItemType](https://cdn.discordapp.com/attachments/865987051107123201/865999896603525150/unknown.png)

### Config table
| type    | Name    | Required? | Default | Desc |
| ------- | --------| --------- | ------- | ---- |
|`string` | Name    | required  | `nil`   | the text to be displayed on the left side of the new item |
|`string` | Default | optional  | `""`    | the value the item will default to if the text in the textbox is empty |
|`double` | LayoutOrder | optional  | `0`   | determines how the item will be displayed with other items if the Script's [`SortOrder`](https://developer.roblox.com/api-reference/enum/SortOrder) is [`Enum.SortOrder.LayoutOrder`](https://developer.roblox.com/api-reference/enum/SortOrder) |

### Events
#### [`RBXScriptSignal`](https://developer.roblox.com/api-reference/datatype/RBXScriptSignal) Changed (`string` Value)
Fires when the user stops focusing on the textbox created by AddItem() and passes the string typed in the textbox, if the textbox is empty, it will pass the default value instead

## Number

Gives the user a textbox to type numbers in


![Number ItemType](https://cdn.discordapp.com/attachments/865987051107123201/866000116888502272/unknown.png)

### Config table
| type    | Name    | Required? | Default | Desc |
| ------- | --------| --------- | ------- | ---- |
|`string` | Name    | required  | `nil`   | the text to be displayed on the left side of the new item |
|`double` | Default | optional  | `0`     | the value the item will default to if the text in the textbox cannot be convert to a number or is empty |
|`double` | LayoutOrder | optional | `0` | determines how the item will be displayed with other items if the Script's [`SortOrder`](https://developer.roblox.com/api-reference/enum/SortOrder) is [`Enum.SortOrder.LayoutOrder`](https://developer.roblox.com/api-reference/enum/SortOrder)

### Events
#### [`RBXScriptSignal`](https://developer.roblox.com/api-reference/datatype/RBXScriptSignal) Changed (`double` Value)
Fires when the user stops focusing on the textbox created by AddItem() and passes the number typed in the textbox, if tonumber() cannot convert the text into a number or if the textbox is empty, it will pass the default value instead

## Boolean

Gives the user a bar to click that alternates between true and false. When the value is true, the bar fades to the color of the script. When it's false, the bar fades to white.


![Boolean ItemType in false state](https://cdn.discordapp.com/attachments/865987051107123201/866000305854087188/unknown.png)
![Boolean ItemType in true state](https://cdn.discordapp.com/attachments/865987051107123201/866000376926437396/unknown.png)

### Config table

| type    | Name    | Required? | Default | Desc |
| ------- | --------| --------- | ------- | ---- |
|`string` | Name    | required  | `nil`   | the text to be displayed on the left side of the new item |
|`boolean` | Default | optional | `false` | the starting value of the boolean item |
|`double` | LayoutOrder | optional | `0` | determines how the item will be displayed with other items if the Script's [`SortOrder`](https://developer.roblox.com/api-reference/enum/SortOrder) is [`Enum.SortOrder.LayoutOrder`](https://developer.roblox.com/api-reference/enum/SortOrder) |

### Events
#### [`RBXScriptSignal`](https://developer.roblox.com/api-reference/datatype/RBXScriptSignal) Changed (`boolean` Value)
Fires when the user clicks the row created by AddItem(), the passed boolean alternates each time

## Button

Gives the user a button to click


![Button ItemType without text](https://cdn.discordapp.com/attachments/865987051107123201/866000569453772810/unknown.png)
![Button ItemType with text](https://cdn.discordapp.com/attachments/865987051107123201/866000708900618270/unknown.png)

### Config table
| type    | Name    | Required? | Default | Desc |
| ------- | --------| --------- | ------- | ---- |
|`string` | Name    | required  | `nil`   | the text to be displayed on the left side of the new item |
|`string` | Text | optional | `nil` | the text to be displayed in the button |
|`double` | LayoutOrder | optional | `0` | determines how the item will be displayed with other items if the Script's [`SortOrder`](https://developer.roblox.com/api-reference/enum/SortOrder) is [`Enum.SortOrder.LayoutOrder`](https://developer.roblox.com/api-reference/enum/SortOrder) |

### Events
#### [`RBXScriptSignal`](https://developer.roblox.com/api-reference/datatype/RBXScriptSignal) Click ()
Fires when the user clicks the button created by AddItem()

## Keybind

Gives the user a button that upon being clicked, will prompt the user with a "Press a key". The next time the user presses a key, the value will be changed to that KeyCode


![Keybind ItemType](https://cdn.discordapp.com/attachments/865987051107123201/866000881198563338/unknown.png)
![Keybind ItemType in the 'Press a key' state](https://cdn.discordapp.com/attachments/865987051107123201/866000938786226186/unknown.png)

### Config table
| type    | Name    | Required? | Default | Desc |
| ------- | --------| --------- | ------- | ---- |
|`string` | Name    | required  | `nil`   | the text to be displayed on the left side of the new item |
|[`EnumItem`](https://developer.roblox.com/api-reference/datatype/EnumItem) | [KeyCode](https://developer.roblox.com/api-reference/enum/KeyCode) | optional | [`Enum.KeyCode.E`](https://developer.roblox.com/api-reference/enum/KeyCode) | the starting value of the KeyCode item |
|`double` | LayoutOrder | optional | `0` | determines how the item will be displayed with other items if the Script's [`SortOrder`](https://developer.roblox.com/api-reference/enum/SortOrder) is [`Enum.SortOrder.LayoutOrder`](https://developer.roblox.com/api-reference/enum/SortOrder) |

### Events
#### [`RBXScriptSignal`](https://developer.roblox.com/api-reference/datatype/RBXScriptSignal) Changed ([`EnumItem`](https://developer.roblox.com/api-reference/datatype/EnumItem) [KeyCode](https://developer.roblox.com/api-reference/enum/KeyCode))
Fires when the user is finished inputting a new KeyCode into the item and passes a KeyCode

## Dropdown

Gives the user a dropdown menu when clicked that gives one or more options defined by a script


![Closed dropdown](https://cdn.discordapp.com/attachments/865987051107123201/871111218042142810/unknown.png)
![Open dropdown](https://cdn.discordapp.com/attachments/865987051107123201/871111289672458240/unknown.png)

### Config table
| type    | Name    | Required? | Default | Desc |
| ------- | --------| --------- | ------- | ---- |
|`string` | Name    | required  | `nil`   | the text to be displayed on the left side of the new item |
|`string` | Default | optional  | `nil`   | the starting value of the dropdown item, should be a string that corresponds with an index in the Values table, otherwise defaults to `nil` |
|`double` | LayoutOrder | optional | `0` | determines how the item will be displayed with other items if the Script's [`SortOrder`](https://developer.roblox.com/api-reference/enum/SortOrder) is [`Enum.SortOrder.LayoutOrder`](https://developer.roblox.com/api-reference/enum/SortOrder) |
|`array` | Values | required | `nil` | the values to be used in the dropdown menu where the index is the display text and the value is the value to set the item to when it is clicked, the value can be anything but `nil` because then it wont show on the menu |

### A value in the Values array
| Index | Value |
| ---------------------- | ----- |
| `string` Value name | something |

### Events
#### [`RBXScriptSignal`](https://developer.roblox.com/api-reference/datatype/RBXScriptSignal) Changed ([`EnumItem`](https://developer.roblox.com/api-reference/datatype/EnumItem) [KeyCode](https://developer.roblox.com/api-reference/enum/KeyCode))
Fires when the user is finished inputting a new KeyCode into the item and passes a KeyCode

## ListDropdown

Gives the user a dropdown menu that houses other items. It's like a subcategory. I'm pretty sure you can house ListDropdowns in ListDropdowns in ListDropdowns but the clipping is probably gonna be a problem until i do another way to do the opening animation


![Closed listdropdown](https://cdn.discordapp.com/attachments/865987051107123201/871370490856501258/unknown.png)
![Open listdropdown with other items in it](https://cdn.discordapp.com/attachments/865987051107123201/871370574302175303/unknown.png)

### Config table
| type    | Name    | Required? | Default | Desc |
| ------- | --------| --------- | ------- | ---- |
|`string` | Name    | required  | `nil`   | the text to be displayed on the left side of the new item |
|`double` | LayoutOrder | optional | `0` | determines how the item will be displayed with other items if the Script's [`SortOrder`](https://developer.roblox.com/api-reference/enum/SortOrder) is [`Enum.SortOrder.LayoutOrder`](https://developer.roblox.com/api-reference/enum/SortOrder) |

### Functions

#### [`Item`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#item) AddItem(`string` ItemType name, `table` Config table)
adds an interactable item to the `ListDropdown` and returns and [`Item`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#item)

#### [`Item`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#item) GetItem(`string` Name)
returns an [`Item`](https://github.com/ceat-ceat/stuff/wiki/Script-Panel-v2#item) in the `ListDropdown` with the same name as specified, if any