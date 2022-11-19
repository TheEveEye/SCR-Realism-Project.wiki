Commands can be executed in the Network Planner, without using any prefix. They are used to create shifts, using timetables recorded by our group of contributors. Commands are the fundamental feature of this program.

This page documents all commands that can be executed in the Network Planner, including examples and notes to what you can, and cannot do.
### Key:
- `<argument>` - Requiered argument
- `[argument]` - Optional argument

# Static Commands
Static commands are commands, that can be executed without needing information of a selected shift.<br>bruh </br>


### helloworld

No arguments

**Alternative Syntaxes:** None

Returns "Hello World!" in the console.  


### close

No arguments

**Alternative Syntaxes:** None

Closes the program.  


### help

**Arguments:** `[commandname]`

**Alternative Syntaxes:** `commands`

Sends a link to the specific command wiki page.

#### Examples

`help add leg` would lead to the [add leg](https://github.com/TheEveEye/SCR-Realism-Project/wiki/Network-Planner-Commands#add-leg) command page

# Shift Commands
Shift commands use one string of parameters to interact with the active shift.


### add

**Alternative Syntaxes:** `new`, `create`

Adds a new instance of an object to the currently selected shift.

### add driver

**Alternative Syntaxes:** None

**Arguments:** `<Route Number> <Spawning Frame> <Driver Name>`
Route Number: The route number or the formatted route number (R0xx)
Spawning Frame: The time the driver will spawn at a depot in Frames (ADD LINK LATER)
Driver Name: The name of the driver. This is changable later, so don't worry about entering the name of the real driver.

Creates a new driver and adds it the the list of drivers of the active shift, then exports it. This driver instance can then be used to add legs, get the timetable of the driver, and many other things.

#### Examples

`add driver 20 4560 Rien_97` will create a new driver on R020, that will spawn on frame 4560, which is 19:00:00. The driver will have the name "Rien_97"

`new driver 60 4440 cvlai` creates a driver for the Terminals Shuttle (R060), that will spawn on frame 4440, or 18:30:00, with the name "cvlai"


### add leg

**Arguments:** `<Driver ID> <Route Number> <Starting Frame> <Starting Station> <Ending Station>` (NOT DONE)