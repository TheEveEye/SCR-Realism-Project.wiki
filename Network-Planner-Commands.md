Commands can be executed in the Network Planner, without using any prefix. They are used to create shifts, using timetables recorded by our group of contributors. Commands are the fundamental feature of this program.

This page documents all commands that can be executed in the Network Planner, including examples and notes to what you can, and cannot do.
### Key:
- `<argument>` - Required argument
- `[argument]` - Optional argument

# Static Commands
Static commands are commands, that can be executed without needing information from a selected shift.


### helloworld

No arguments

**Alternative Syntaxes:** None

Returns "Hello World!" in the console.  


### close

No arguments

**Alternative Syntaxes:** `exit`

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

**Arguments:** `<Route Number> <Spawning Frame> <Driver Name>`<br>
`Route Number`: The route number or the formatted route number (R0xx)<br>
`Spawning Frame`: The time the driver will spawn at a depot in Frames (ADD LINK LATER)<br>
`Driver Name`: The name of the driver. This is changable later, so don't worry about entering the name of the real driver.

Creates a new driver and adds it the the list of drivers of the active shift, then exports it. This driver instance can then be used to add legs, get the timetable of the driver, and many other things.

#### Examples

`add driver 20 4560 Rien_97` will create a new driver on R020, that will spawn on frame 4560, which is 19:00:00. The driver will have the name "Rien_97"

`new driver 60 4440 cvlai` creates a driver for the Terminals Shuttle (R060), that will spawn on frame 4440, or 18:30:00, with the name "cvlai"


### add leg

**Alternative Syntaxes:** None

**Arguments:** `<Driver ID> <Route Number> <Starting Frame> <Starting Station> <Ending Station>`<br>
`Driver ID`: The ID of the assigned driver.<br>
`Route Number`: The route number or the formatted route number (R0xx)<br>
`Starting Frame`: The time the driver will spawn at a depot in Frames<br>
`Starting Station`: The station the driver will start on.<br>
`Ending Station`: The station the driver will end on.

Creates a leg to that assigned driver and adds it to the list of legs of the active shift, then exports it.

#### Examples

`add leg 0 1 0 sc sac` will create a new leg on R001 under Driver ID 0, then will spawn on frame 0, which is +00:00:00, relative to the start time of the shift. The driver will start the leg at Stepford Central, then ends at Stepford Airport Central.

`add leg 1 24 120 sc lbts` will create a new leg on R024 under Driver ID 1, then will spawn on frame 120, which is +00:30:00 minutes after the shift has started. The driver will start the leg at Stepford Central, then ends at Llyn-by-the-Sea.