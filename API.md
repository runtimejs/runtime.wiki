The `isolate` and `kernel` are global objects every program can access.

Args between `[]` means they're optional.

## isolate

### isolate.data
Data provided by parent isolate.

### isolate.env
Environment provided by parent isolate (usually inherited).

### isolate.system
Environment provided by kernel (system services).

### isolate.exit([value])
Exit isolate and return `value` or `undefined`.

### isolate.log([data], [...])
Write into isolate log. Note, `console.log` writes to `stdout` by default.

## kernel

### kernel.version()
Get kernel version.

***
Note: the following was added by <a href="https://github.com/ArielAbreu">@ArielAbreu</a> (NOT the author of runtime.js) and is only partially documented.
***

# require('runtimejs')
These are things accessible through requiring 'runtimejs':
***
## runtime.tty
Terminal interface object

### runtime.tty.color {}
Collection of colors for the terminal interface.

### runtime.tty.print(text, [repeat], [fg], [bg])
Prints `text` to the terminal. Reprinted `repeat` time(s). `fg` for text color, `bg` for background text color.

### runtime.tty.moveOffset(offset)
Moves screen position by adding the `offset`.

### runtime.tty.moveTo(x, y)
Moves screen to specified `x` and `y` coordinates. Unlike `moveOffset()`, it is not relevant to the current screen position.
***
## runtime.keyboard
Keyboard functions provided

### runtime.keyboard.onKeydown EventController
Event controller for key down events.
By default has one listener (the terminal input controller).

### runtime.keyboard.onKeyup EventController
Event controller for key up events.
***
## runtime.pci
PCI controller for runtime.js, also enables device drivers.

### runtime.pci.addDriver(vendorId, deviceId, opts)
Finds device using `vendorId` and `deviceId` and, if found, sets `opts` as device driver.
***
## runtime.ps2
PS2 controller for runtime.js

### runtime.ps2.setKeyboardDriver(driver)
Sets `driver` as driver for keyboard.
***
## runtime.allocator
??

### runtime.allocator.allocDMA(??)
allocDMA function in runtime.allocator... usage: unknown
***
## runtime.net
Network access in runtime.js

### runtime.net.interfaceAdd(intf)
Adds `intf` to the interfaces available to runtime.js
Useful for network adapters.

### runtime.net.TCPSocket class
runtime.js TCPSocket interface class, provides access to a TCPSocket.
See the runtime.net.TCPSocket page. (yet to be created)

### runtime.net.TCPServerSocket class
runtime.js TCPServerSocket interface class, provides access to a TCPSocket server.
See the runtime.net.TCPSocket page. (yet to be created)

### runtime.net.UDPSocket class
runtime.js UDPSocket interface class, provides access to a UDPSocket.
See the runtime.net.UDPSocket page. (yet to be created)

### runtime.net.IP4Address(a, b, c, d)
Creates an IP4Address object from `a`, `b`, `c`, and `d`, without the dots.

### runtime.net.MACAddress(a, b, c, d, e, f)
Creates a MACAddress object from `a`, `b`, `c`, `d`, `e`, and `f`, without the colons.

### runtime.net.Interface(macAddr)
Creates an Interface object from the given `macAddr`, which must be an instance of runtime.net.MACAddress.

### runtime.net.route {}
Collection of IP route functions

#### runtime.net.route.addSubnet(ip, mask, gateway, intf)
Adds a new subnet route

#### runtime.net.route.addDefault(gateway, intf)
Adds the specifed `gateway` and `intf` as the default.

#### runtime.net.route.lookup(destIP, intf)
??

### runtime.net.onInterfaceAdded EventController
Controller triggered when an interface is added.

### runtime.net.onInterfaceRemoved EventController
Controller triggered when an interface is removed.
***
## runtime.bufferAdress(??)
Gets buffer address.
***
## runtime.debug bool
In debug mode? `true` or `false`, default `false`.
***
## runtime.machine
Native functions

### runtime.machine.shutdown()
Shuts down the computer.

### runtime.machine.reboot()
Reboots the computer.
***
## runtime.shell
Shell access for isolates.

### runtime.shell.setCommand(name, cb)
Creates a new shell command accessible to the user via typing the `name` in the shell and calls `cb` when activated.
***
## runtime.dns
DNS interface for isolates.
TODO: document DNS