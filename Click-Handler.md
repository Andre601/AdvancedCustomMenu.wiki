The click-handler lets you add different actions/commands to a item.

Example:
```yaml
Click-Handler:
  <UNIQUEID>:
    Click-Type: 'left, right, middle'
    Shift: false
    Commands:
    - 'message: &7You clicked me!'
    Close: true
```
## Summary


## \<UNIQUEID>
| Required? | Type   | Supports Placeholders? |
| --------- | ------ | ---------------------- |
| Yes       | String | No                     |

Same like [\<UNIQUEID>](Items#uniqueid) in the Items-page.  
Make sure to use `' '` if you only use numbers.

---
## Click-Type
| Required? | Type   | Supports Placeholders? |
| --------- | ------ | ---------------------- |
| No        | String | No                     |

Choose a click-type, that the player must click on a item, to perform the action.  
If this option isn't set, then the plugin will accept all click-types

You can use:
* **Left**: Player must left click
* **Right**: Player must right click
* **Middle**: Player must middle click (mouse wheel)

---
## Banner-Pattern
| Required? | Type    | Supports Placeholders? |
| --------- | ------- | ---------------------- |
| No        | Boolean | No                     |

Specifies whenever the handler needs a shift click, to perform the action.

---
## Commands
| Required? | Type       | Supports Placeholders? |
| --------- | ---------- | ---------------------- |
| Yes       | Stringlist | Yes                    |

List of commands, that will be performed once a click-handler passed successfully.  
You can use placeholders inside the commands.

The entered text will be run as a player-command by default.  
You can use the following formats, to perform different actions:
* **'menu: <Menu name without .yml>'** Opens another menu without using `/acm open <menu>`
* **'server: <servername>'** Sends a player to another server on the BungeeCord
* **'player: <command>'** Runs a command as a player (*Default*)
* **'console: <command>'** Runs a command as a console
* **'chat: <message>** Makes the player send a chat message
* **'broadcast: <message>'** Broadcast a message on the server
* **'give: <item>'** Gives a item to the player
* **'op: <command>'** Lets the player execute a command as an operator
* **'tellraw: <json message>'** Sends a json-message
* **'tellallraw: <json message>'** Sends a json-message to all online players
* **'banner: <Banner-pattern>'** Give a banner with the specified [Banner-pattern](Frames#banner-pattern)

---
## Close
| Required? | Type    | Supports Placeholders? |
| --------- | ------- | ---------------------- |
| No        | Boolean | No                     |

Choose, if the menu should be closed after clicking on the item.

---
## Price
| Required? | Type    | Supports Placeholders? | Needs                    |
| --------- | ------- | ---------------------- | ------------------------ |
| No        | Integer | Yes                    | [Vault](https://www.spigotmc.org/resources/vault.41918/) + a Economy-plugin |

Set a price that the player needs to pay, to perform the action(s).

---
## Price-Message
| Required? | Type   | Supports Placeholders? | Needs       | Default                  |
| --------- | ------ | ---------------------- | ----------- | ------------------------ |
| No        | String | Yes                    | A price set | [Config-message](Config) |

Sends a message, if the player doesn't have enouth money.  
`%price%` will display the price to pay.

---
## Points
| Required? | Type    | Supports Placeholders? | Needs                    |
| --------- | ------- | ---------------------- | ------------------------ |
| No        | Integer | Yes                    | [PlayerPoints](https://dev.bukkit.org/projects/playerpoints) |

Set a amount of points that the player needs to pay, to perform the action(s).

---
## Points-Message
| Required? | Type   | Supports Placeholders? | Needs       | Default                  |
| --------- | ------ | ---------------------- | ----------- | ------------------------ |
| No        | String | Yes                    | A price set | [Config-message](Config) |

Sends a message, if the player doesn't have enouth points.  
`%points%` will display the points to pay.

---
## Experience
| Required? | Type  | Supports Placeholders? |
| --------- | ----- | ---------------------- |
| No        | Float | No                     |

Set a amount of experience that the player needs to pay, to perform the action(s)!  
You can use normal numbers for experience or add a *L* (example: `10L`) for levels.

---
## Experience-Message
| Required? | Type   | Supports Placeholders? | Default                  |
| --------- | ------ | ---------------------- | ------------------------ |
| No        | String | Yes                    | [Config-message](Config) |

Sends a message, if the player doesn't have enouth experience.  
`%experience%` will display the experience to pay.

---
## Permission
| Required? | Type   | Supports Placeholders? |
| --------- | ------ | ---------------------- |
| No        | String | No                     |

Set a permission, that the player need to have, to perform the action(s).  
Use a `-` in fron of the permission to NOT require it. (Example: `-some.permission`)

---
## Permission-Message
| Required? | Type   | Supports Placeholders? | Default                         |
| --------- | ------ | ---------------------- | ------------------------------- |
| No        | String | Yes                    | Default "No Permission" message |

Sends a message, if the player doesn't have the required permission.

---