# Intro
Hosted at [https://github.com/bcmodular/scopeosc](https://github.com/bcmodular/scopeosc), these consist of two DLL modules for Scope SDK that provide [OSC](http://opensoundcontrol.org/introduction-osc) Send and Receive functionality for the Scope System.

# OSC Receiver
[[https://github.com/bcmodular/scopeosc/blob/master/Wiki%20Assets/OSCReceiver.png|alt=OSCReceiver]]

Listens for OSC messages with the following address format: /<Device Instance>/<Device UID>/<Parameter Group>/<Parameter Id> with an integer payload. Module Pads defined as follows

| Short name  | Long Name | In/Out | Notes |
| ------------- | ------------- | ------------- | ------------- |
| Inst  | Device Instance  | In  | Instance of a particular Device. Somewhat like a MIDI Channel. Should typically be set by a user and stored in Project. 32-bit Integer value |
| DUID  | Device UID  | In  | Identifies a specific device. Each released device should have a different DUID. ScopeSync is 0. 32-bit Integer value |
| PmGp | Parameter Group  | In  | Allows multiple modules to be loaded that can each listen to 16 parameters. 0 is reserved for ScopeSync use. 32-bit Integer value |
| List | Listening to Messages  | In  | 0 = Ignore incoming messages, 1 = Listen for incoming messages |
| O1 - O16 | Parameter Output 1 - 16  | Out  | 32-bit integer values extracted from the incoming OSC messages |