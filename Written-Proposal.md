### Goal
To create a locker with the capability to be locked/unlocked with a smartphone using either a bluetooth chip, an RFID/NFC shield, a keypad (least ideal option), or some combination of these, as well as having the locker show that it is in use.

### Possible Features
* Send a notification to the user's phone and/or set off an alarm if someone tries to break into your locker.
* LED and/or LCD display that lets you know if a locker is in use or not.
* Dual factor authorization (combination of keypad with a code sent to your phone) would be cool.
* Not sure about the pricing feasibility of learning this, but utilizing Miami Library's 3D Printer would be cool in order to make the lock.

### What Needs to be Done
* Research best options between bluetooth, RFID/NFC and keyboard
* Purchase selected component(s) from above, as well as a locker and servo motors.
* Research how to build a more security-proof lock.
* Ensure that the whatever passcode method I choose is capable of communicating with, and unlocking, the lock.
* Decide on, and integrate a system that notifies users whether a locker is in use or not.
* Disassemble locker, add arduino-powered lock into former lock's place.
* Compile the codes of all components into one cohesive code on arduino.
### What makes this difficult?
* Utilization and communication between a smartphone and arduino/arduino shields (at least from my experience building the app).
* Sending in-app notifications based off an attempted break-in (vibrating sensor? light sensor?).
* Possibility of having to utilize multiple arduinos that are relying on relaying information from one to another.