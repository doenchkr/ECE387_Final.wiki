This page will be updated every day that I work on the project, and include the updates I make along the way.

### March 7, 2019
With the written proposal due in one week (March 15), I have begun to brainstorm different ideas for my project. Right now, the idea that is at the forefront of my mind is a customized locker, with a bluetooth chip to communicate between the arduino and an android phone. Additionally, I think it would be cool to utilize the library's 3D printing station in order to print my lock out (if it is reasonably priced and the wait time is not too long).

### March 13, 2019
I just came up with an idea (based of Tim and Michael's midterm project) to maybe look into using an RFID/NFC shield in order to unlock the locker using an android smartphone, however I see that the limitations of this could include only being able to use android, as iPhone's RFID/NFC capability is limited only to apple pay.

### April 3, 2019
In lab today I experimented with the RFID shield and the library it comes with. I also purchased a "Barrel Bolt Latch Spring Loaded Security Gate Door Lock" and plan to attach it to my locker when it arrives.

### April 13, 2019

Today I successfully figured out how to make the source code connecting the RFID to the servo motor work. A link to the video can be found [here](https://youtu.be/1CKcl3nOYS8). I purchased a soldering kit, as well as a high powered, high torque servo motor. I have decided to change the scope of my project as well. My plan is to utilize the RFID card that comes with my servo as a "mock-up" Miami ID, which will allow my RFID card to work, and charge a user for using the locker in the same way that the parking garage charges by the hour. If I can successfully get this to work, then I will look into the possibility of smartphone compatibility, however this has its limitations given the iPhone limiting NFC to just apple pay.

### May 2, 2019
Attached below is an image of my circuit at its current state. My locker is built, and the lock is attached. I am currently running into an issue where the RFID shield was not being recognized, after working for weeks. Because of the cheap price, I ordered a second one, which should be here by Saturday.

<img src="https://i.imgur.com/CnBGrkE.jpg" data-canonical-src="https://i.imgur.com/CnBGrkE.jpg" width="200" height="300" />

### May 6, 2019
Today was a major work day on my project. My biggest struggle was the power output required for all my components. I planned to have an LCD display as apart of my project, but the backlight proved to draw way too much current, and so for the time being I have decided to go with LEDs in order for commands to be given. A link to a video of the project can be seen [here](https://youtu.be/0-m_Qz95y7I). Currently I am working on the code for buttons that will allow the user to decide, when they return to the locker, if they'd like to check on their items/put something in/take something out or if they're ready to leave.

### May 7, 2019
I completed the buttons from yesterday. When the LED is lit green, it means the locker is vacant. When you scan your ID, the light will change from green to red. When you go to scan again, the red LED will flash, and then you will have a choice to press one button to take your stuff out of the locker, or press another to just check on your stuff or maybe put something else in.

### May 10, 2019
Today I completed my locker. I gave the LED a second shot, and ended up successfully implementing it after limiting the current going into it, as to not deplete the power going to the servo motor and RFID chip, as shown [here](https://youtu.be/xoz3yNdbUhA). I then began to disassemble it in order to reassemble it as apart of the locker, where I ran into the issue of (yet again) having the LCD display stop working. After laboring on it for about 3 hours, I finally managed to disassemble and reassemble it enough times until it began to work again.

<img src="https://media.giphy.com/media/Ig4NEgbQ47gkqO7h9G/giphy.gif" data-canonical-src="https://media.giphy.com/media/Ig4NEgbQ47gkqO7h9G/giphy.gif" width="200" height="300" />