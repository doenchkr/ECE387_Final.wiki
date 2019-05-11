# RFID Smart Locker
<img src="https://i.imgur.com/Yh6N9kw.jpg" data-canonical-src="https://i.imgur.com/Yh6N9kw.jpg" width="900" height="400" div style="float: left" />

## What Have I Built?
I have built a smart locker that utilizes an RFID reader to read Miami Students’ IDs to allow them to gain access to a single locker in order to  keep their personal items secured away while they complete their workout without having to remember to bring a lock. All they need is their Miami ID. By utilizing the  MFRC522 chip, and its respective vast library, as well as an LCD display and its library, and a high-torque servo motor attached to a bolt latch, I was able to successfully (and painstakingly) create this. The locker, when the user taps their ID, unlocks itself, and then the user taps again, they may either check on their stuff (maybe they need their wallet or they left something in the locker), or they may check out of the locker, in which case the locker opens up for someone else to use, as is shown in the image below. 
In my pages, you can see my Progress Updates tab, which shows (most of) the daily updates as I worked on this project.
I invite you to click [here](https://youtu.be/hO_D56wWKHw) to view the smart locker in action, as well as [here](https://youtu.be/fHU3Zq0ULms) to see how the lock works.

### Task Breakdown
Listed below is the task breakdown tree with what displays on the LCD display. It shows every possible display, and where your actions will lead you based off your choice.

<img src="https://i.imgur.com/UlDcfrH.png" data-canonical-src="https://i.imgur.com/UlDcfrH.png" width="200" height="300" div style="float: left" />

## How it Works
1. Student taps Miami ID to NFC chip, sending a signal to the servo motor to unlock the locker.
<img src="https://i.imgur.com/NGcp2sv.jpg" data-canonical-src="https://i.imgur.com/NGcp2sv.jpg" width="200" height="300" div style="float: left" />

2. Locker unlocks for 5 seconds, and then the servo motor locks it again, changing the LED from green to red.

<img src="https://i.imgur.com/ab2752l.jpg" data-canonical-src="https://i.imgur.com/ab2752l.jpg" width="200" height="300" div style="float: left" />

3. Student returns from workout, taps ID, the LED blinks red, and the student is given the option to either keep the locker or check out.

<img src="https://i.imgur.com/Qc1gd5hr.jpg" data-canonical-src="https://i.imgur.com/Qc1gd5hr.jpg" width="200" height="300" div style="float: left" />

4A. If the student keeps the locker, the locker unlocks, allows the student to put more stuff in, and then locks again, but is still checked out to them, and LED remains red.


<img src="https://i.imgur.com/k6i8MHS.jpg" data-canonical-src="https://i.imgur.com/k6i8MHS.jpg" width="200" height="300" div style="float: left" />

4B. If the student checks out, the locker unlocks, allows them to remove their items, and then locks, and is open for someone else to use, changing the LED to green.

<img src="https://i.imgur.com/Q0FZlhW.jpg" data-canonical-src="https://i.imgur.com/Q0FZlhW.jpg" width="200" height="300" div style="float: left" />

5. The locker is then free to use for someone else, returning to its original state.

## What Makes it Different?

I was warned that when I chose to do a smart locker that I would be graded under higher scrutiny, given that this would be a commonly done project. I really strived to make my project unique, and as applicable in a collegiate, particularly a Miami, gym setting as possible.  I was driving into the parking garage below Benton for a meeting when I tapped my ID to gain access to the garage. It was in this moment I wondered why the same process was not being used in the lockers in the gym. Miami is gaining a profit while also giving students the convenience of not having to carry around heavy, clunky locks, or remembering to bring one in the first place. Every Miami student carries their student ID on them, and they are required to have their ID to even access the gym, so it only makes sense to have this included in Miami’s gyms.

## Cost/Time Estimation

#### Cost Estimation

<img src="https://i.imgur.com/EPqokkU.png" data-canonical-src="https://i.imgur.com/EPqokkU.png" width="400" height="300" div style="float: left" />

#### Time Estimation

<img src="https://i.imgur.com/8zMYoyf.png" data-canonical-src="https://i.imgur.com/8zMYoyf.png" width="200" height="300" div style="float: left" />

## Personal Reflection

For this being one of the first times I have been asked to build a fully-working prototype from start to finish, I am rather happy with how my final product turned out. As an Engineering Management major, I have less “engineering” experience than some of my peers, so at times I felt like I was at a disadvantage, but I really tried my best to be as proactive as humanly possible in regard to this project, and tried to view this project as a way to combine the engineering portion of my major, with the actual “engineering” of it, with the management portion of my major, by picking a project that could be marketed to universities and other organizations with ease. This project has helped me learn valuable engineering skills, such as soldering and vast improvements in coding practices.
With all of this being said, with additional time and knowledge, I would likely improve on this design by adding a feature that allows the locker to charge you based on the time you are using the locker, similar to how the parking garages on campus charges you a flat fee for the first hour, and additional fees for each additional hour.

## References

[References](https://github.com/doenchkr/ECE387_Final/wiki/Websites-Used)

### Libraries

* <Servo.h> (Built In)
* <SPI.h> (Built In)
* <RFID.h> (Found [here](https://github.com/miguelbalboa/rfid))
* <LiquidCrystal.h> (Built In)