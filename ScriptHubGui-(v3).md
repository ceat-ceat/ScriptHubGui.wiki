# ScriptGui
![ScriptGui named "Example"](https://cdn.discordapp.com/attachments/865987051107123201/1087902598260084796/image.png)

The main container of your Gui, all Categories and Elements go under this

In Order to show the Gui, a ScriptGui will automatically create a new Category that matches the name of the ScriptGui and cannot be changed

#### Properties
| type | name | description |
| ---- | ---- | ----------- |
| `{Category}` | <b>Categories</b> | List of Categories in that are displayed under this ScriptGui |
| `number` | <b>LayoutOrder</b> | The order the ScriptGui is displayed in, if its parent's SortOrder is LayoutOrder |
| `Category` | <b>MainCategory</b> | A Category that matches the name of the ScriptGui and cannot be changed |
| `string` | <b>Name</b> | The text displayed on the left side of the Element |
| `ScriptGui, Category, ListElement` | <b>Parent</b> | The ScriptGui, Category, or ListElement the Element will be displayed under |
| `SortOrder` | <b>SortOrder</b> | Determines how the Category will sort its Categories |

#### Methods
| return type | name | description |
| ---- | ---- | ----------- |
| `void` | <b>Destroy</b> | Removes the ScriptGui and calls Destroy on all Categories under it |

# Category
![Category under a ScriptGui named "Example"](https://cdn.discordapp.com/attachments/865987051107123201/1087902724974186627/image.png)

The container of your Elements

#### Properties
| type | name | description |
| ---- | ---- | ----------- |
| `{Element}` | <b>Elements</b> | List of Elements that are displayed under the Category |
| `number` | <b>LayoutOrder</b> | The order the Category is displayed in, if its parent ScriptGui's SortOrder is LayoutOrder |
| `string` | <b>Name</b> | The text displayed on the left side of the Element |
| `ScriptGui` | <b>Parent</b> | The ScriptGui the Category will be displayed under |
| `SortOrder` | <b>SortOrder</b> | Determines how the Category will sort its Elements |

#### Methods
| return type | name | description |
| ---- | ---- | ----------- |
| `void` | <b>Destroy</b> | Removes the Category and calls Destroy on all Elements under it |

# Element

The base Element class. Elements can be parented under ScriptGuis (will be parented to its MainCategory), Categories, and ListElements as they all have an ElementContainer

#### Properties
| type | name | description |
| ---- | ---- | ----------- |
| `number` | <b>LayoutOrder</b> | The order the Element is displayed in, if its parent's SortOrder is LayoutOrder |
| `ScriptGui, Category, ListElement` | <b>Parent</b> | The ScriptGui, Category, or ListElement the Element will be displayed under |
| `string` | <b>Name</b> | The text displayed on the left side of the Element |

#### Methods
| return type | name | description |
| ---- | ---- | ----------- |
| `void` | <b>Destroy</b> | Removes the Element |


# Types of Elements


## BooleanElement
![Two BooleanElements, one set to true and the other set to false](https://cdn.discordapp.com/attachments/865987051107123201/1087893055044071495/image.png)

An Element that the user can click on to switch between true and false.

#### Properties
| type | name | description |
| ---- | ---- | ----------- |
| `boolean` | <b>Value</b> | current value of the BooleanElement |

#### Methods
| return value | name | description |
| ---- | ---- | ----------- |
| `void` | <b>Destroy</b> | Removes the BooleanElement from its parent |

#### Events
| fire value type | name | description |
| ---- | ---- | ----------- |
| `boolean` | <b>ValueChanged</b> | fires when the Value changes, passing the new value |


## StringElement
![StringElement with PlaceholderText](https://cdn.discordapp.com/attachments/865987051107123201/1087898427930710076/image.png)

An element that lets the user type in the TextBox

#### Properties
| type | name | description |
| ---- | ---- | ----------- |
| `string` | <b>Value</b> | current value of the StringElement |
| `string` | <b>PlaceholderText</b> | Text to display when the TextBox is empty |

#### Methods
| return value | name | description |
| ---- | ---- | ----------- |
| `void` | <b>Destroy</b> | Removes the StringElement from its parent |

#### Events
| fire value type | name | description |
| ---- | ---- | ----------- |
| `boolean` | <b>ValueChanged</b> | fires when the FocusLost fires on the TextBox, changing the value |


## NumberElement
![NumberElement with PlaceholderText of "0"](https://cdn.discordapp.com/attachments/865987051107123201/1087899382151643146/image.png)

Similarly to StringElement, this lets the user type in a TextBox, but only allows for numbers to be inputed

#### Properties
| type | name | description |
| ---- | ---- | ----------- |
| `number` | <b>Value</b> | current value of the NumberElement |
| `string` | <b>PlaceholderText</b> | Text to display when the TextBox is empty |

#### Methods
| return value | name | description |
| ---- | ---- | ----------- |
| `void` | <b>Destroy</b> | Removes the NumberElement from its parent |

#### Events
| fire value type | name | description |
| ---- | ---- | ----------- |
| `number` | <b>ValueChanged</b> | fires when the FocusLost fires on the TextBox, checking if the value is a number and changing it |


## KeybindElement
![KeybindElement with a value of Enum.KeyCode.E](https://cdn.discordapp.com/attachments/865987051107123201/1087899724369117224/image.png)

When clicked, the user is prompted to press any key on their keyboard. Once the user does, the interaction ends and displays the key the user set

#### Properties
| type | name | description |
| ---- | ---- | ----------- |
| `KeyCode` | <b>Value</b> | current value of the KeybindElement |

#### Methods
| return value | name | description |
| ---- | ---- | ----------- |
| `void` | <b>Destroy</b> | Removes the KeybindElement from its parent |

#### Events
| fire value type | name | description |
| ---- | ---- | ----------- |
| `void` | <b>SelectionEnded</b> | fires when the user clicks the button, beginning key selection |
| `void` | <b>SelectionStarted</b> | fires when the user presses a key on their keyboard after clicking the button to select a key |
| `KeyCode` | <b>ValueChanged</b> | fires when the interaction finishes, passing the new value |


## ButtonElement
![two ButtonElements, one with text and the other without](https://cdn.discordapp.com/attachments/865987051107123201/1087900500411817994/image.png)

It's just a button. It can display text if specified.

#### Properties
| type | name | description |
| ---- | ---- | ----------- |
| `string` | <b>Text</b> | Text to be displayed on the ButtonElement |

#### Methods
| return value | name | description |
| ---- | ---- | ----------- |
| `void` | <b>Destroy</b> | Removes the ButtonElement from its parent |

#### Events
| fire value type | name | description |
| ---- | ---- | ----------- |
| `void` | <b>OnClick</b> | fires when the user clicks the button |


## ListElement
![Closed ListElement](https://cdn.discordapp.com/attachments/865987051107123201/1087901410101833808/image.png)
![Opened ListElement with no Elements](https://cdn.discordapp.com/attachments/865987051107123201/1087901433300533308/image.png)
![Opned ListElement with Elements, including another ListElement](https://cdn.discordapp.com/attachments/865987051107123201/1087901473880428553/image.png)

A special Element does not not hold a Value but instead contains other Elements. A ListElement can also contain another ListElement

#### Properties
| type | name | description |
| ---- | ---- | ----------- |
| `{Element}` | <b>Elements</b> | Elements that are displayed under the ListElement |
| `SortOrder` | <b>SortOrder</b> | Determines how the ListElement will sort its Elements |

#### Methods
| return value | name | description |
| ---- | ---- | ----------- |
| `void` | <b>Destroy</b> | Removes the ListElement from its parent and calls Destroy on all Elements under it |

#### Events
| fire value type | name | description |
| ---- | ---- | ----------- |