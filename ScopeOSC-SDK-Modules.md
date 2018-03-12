# Intro
Hosted at [https://github.com/bcmodular/scopeosc](https://github.com/bcmodular/scopeosc), these consist of two DLL modules for Scope SDK that provide [OSC](http://opensoundcontrol.org/introduction-osc) Send and Receive functionality for the Scope System.

# OSC Receiver
[[https://github.com/bcmodular/scopeosc/blob/master/Wiki%20Assets/OSCReceiver.png|alt=OSCReceiver]]

### Description
Listens for OSC messages with the following address format: /*Device Instance*/*Device UID*/*Parameter Group*/*Parameter Id* with an integer payload. E.g. /1/2/3/4 would be a message targeting the 4th Parameter in Parameter Group 3 of Instance 1 of Device 2.

By default the module listens on UDP port 8000, but this can be overriden by a user (see details below). Although multiple OSCReceiver modules can be loaded, they will all use the same port and in the underlying implementation it's actually just one listener.

### Module Pads

| Short name  | Long Name | In/Out | Notes |
| ------------- | ------------- | ------------- | ------------- |
| Inst  | Device Instance  | In  | Instance of a particular Device. Somewhat like a MIDI Channel. Should typically be set by a user and stored in Project. 32-bit Integer value |
| DUID  | Device UID  | In  | Identifies a specific device. Each released device should have a different DUID. ScopeSync is 0. 32-bit Integer value |
| PmGp | Parameter Group  | In  | Allows multiple modules to be loaded that can each listen to 16 parameters. 0 is reserved for ScopeSync use. 32-bit Integer value |
| List | Listening to Messages  | In  | 0 = Ignore incoming messages, 1 = Listen for incoming messages |
| O1 - O16 | Parameter Output 1 - 16  | Out  | 32-bit integer values extracted from the incoming OSC messages |

### Overriding the listener port
A user can override the listener port by changing the value in C:\Users\xxx\AppData\Roaming\ScopeOSCReceiver\ScopeOSC.settings (or equivalent for different versions of Windows). The file is created on first load of OSCReceiver module and will only be re-read at startup, so changing setting will require Scope to be restarted. Only really needs to be changed if a user has another app listening on the same UDP port, or if they have some special firewall configuration that means that 8000 can't be used.

File contents look like this:
```
<?xml version="1.0" encoding="UTF-8"?>

<PROPERTIES>
  <VALUE name="localPortNumber" val="8000"/>
</PROPERTIES>
```