# Rush Game On Cyclone V FPGA
This project implements a "Mario Bros" type platformer, that we named "RUSHHOUR", on a Cyclone V SoC FPGA programmed in Verilog.

The point of the game is to get the character safely from start till finish by jumping from platform to platform and not falling to the ground which is lava.
 
The implementation creates a background module which gives colors to pixels, a character module that generates coordinates for a red square and should have implemented its movement from left to right and inversely as well as jump, as well as platforms and whether the character is on the platform or not, that are then displayed on a VGA display with a resolution of 640x480.  

## Project Overview
This project was started quite late when looking at the time given and thus little progress was made, and a lot of modules are missing or aren't working properly. I would say that this project is a good direction to follow and see where a project such as this can go, but should mostly be taken as an example to have more hindsight and be better organized when it comes to the time constraints. 
This lack of time created a pretty poor excuse of a game as it basically can be resumed to being an implementation that only shows four different backgrounds. 

## Background
The background is entirely hard coded within the background module. it takes in coordinates (pixels) and whether they are within the visible screen and is then coded to assign to them a color depending on the state or their position. 

For example, text is shown in three of the screens, and this text is hard coded within the background as white pixels within certain coordinates which creates squares and rectangles that resemble letters. 

This module also takes in an input of whether the pixels are in the character or not when in the GAME_ON state, and then draws the little red square representing our character. 

Now as movement was not achieved, we do not know whether this module would work with a moving object, but we can only wish it does to help others. If it doesn't, it is another shortcoming of ours.

### Display Processing 
The Display processing is all done through a VGA module given to us by Dr. Jamieson, which outputs the x and y coordinates (or the pixels where we are currently) as well as a VGA clock which is a slowed down clock to help the VGA run smoother. 

It also outputs whether the pixel we are on is in the visible area or not. This is because while our active window is 640x480, there are hidden pixels that help synchronize the VGA and stabilize it. However, these pixels are only here for the smooth rendering and operating of the VGA and thus should not be shown to the user. To finish, while we see a 640x480 pixel screen, the real size of it is 800x525.

## How Rush Game Works 
The game is implemented in the "top" module. There we instantiate all the other modules and have a FSM that changes the states based on Keys pressed, as well as cheats implemented to skip the requirements and just be able to see the different screens. 

Within top, technically all instantiations are done simultaneously but they were written in this order.  the first instantiation is the VGA as it drives a lot of variables for other modules to work. Then the background is instantiated to have the backgrounds as references for when looking at "alberto", our character module. Then "alberto" was instantiated, and a "frame_tick" module was created to try and solve the movement issue after seeing it within the code of a fellow student. 
If you continue reading the module you can see a lot of comments which was previous code that was decided to be kept in case of but usually failed or was replaced with a new method/module. 

The game should work in this way: 
within the alberto module is movement lines, which should be moving the character coordinates, which are basically the character. this should then be visually represented in the background module, that uses the VGA to drive all of that. 

A collision module would've then been implemented to test the collisions with the platforms and make sure they were solid objects, as well as a collision with the lava that meant the game was over. Finally, the collision module would've also been used to detect when alberto reaches the winning area.

If you want to test out this project by yourself, here are the instructions to access the different screens and work the program.
Run it on the board. 
Switch SW[1] to high, and the Game menu should appear.
Press KEY[3] to go to the level screen.

Switch SW[3] to high to go to lose screen.
Switch SW[4] to high to go to win screen.
For either screen, switch it back to low and press KEY[3] again and it should send you back to either the level screen or the menu.

### Alberto's Rendering 
Alberto's rendering is mostly within the alberto module, as we define the character coordinates and where in the character is. It was in this module that we first decided of the dimensions of Alberto. 

These coordinates and in character signal are then used by the background to actually render it as red within those coordinates.

To resume: 
The alberto module creates coordinates for the character, then uses these coordinates to define where "in the character" is. Then in the background module, "in the character" is colored red to render it. 

### Visual Results 

1. Intro Screen

![IMG_6960](https://github.com/user-attachments/assets/1f7df493-f966-4759-b8f4-75b40299931e)

* While this picture only shows "RUSHH" completed, it was then finished to the full "RUSHHOUR" on a blue background. This is sadly the only evidence found for this screen.

2. Intro Level 
 
![IMG_8227](https://github.com/user-attachments/assets/08edaa27-906a-44bb-bd31-a3be4ba9fd13)

* Platforms Alberto must traverse, Alberto being this little red square. The lava is represented at the bottom of the screen. No winning gate is shown as it was never created as movement was never figured out. 

3. Completion Screen

![IMG_6961](https://github.com/user-attachments/assets/e9de317c-a3de-4490-a329-e41231465793)

* Appears when Alberto successfully traverses. It was then modified a little by adding more space between the two words.

3. Completion Screen Failure
![IMG_6950](https://github.com/user-attachments/assets/98d81987-2c52-4503-9e8b-296d5b2f9e14)

* This screen was modified when tweaking the background values and working on some text and the coding of alberto, to see if he would show up in all the screens or just the one where he was supposed to.

4. Failure Screen

![IMG_8215](https://github.com/user-attachments/assets/639f4c11-bbed-47ae-b50b-c57424e389b7)

* Screen shown when Alberto is unable to traverse. It is manually activated through the board, as the movement was never implemented, thus making it impossible to touch the lava and "DIE".

### Memory 

As we didn't fully understand memory and how to implement it, none was used in this project. However, after snooping around other projects, had we had more time (started earlier) the use of memory would've helped tremendously in the text department and would've made sprites importation possible.  

## Key Files
The Key files of the project are given in their .v format. The rest of the developed files are in the useless file, but are only called useless because they weren't used.
They are:
top.v
alberto.v
vga.v
background.v
(frame_tick.v is instantiated but wasn't helpful. It was also the last module created and therefore the one who had the least time to be used and implemented so its use is still a maybe)

## Key Features

* Multiple backgrounds/screens
* THE RED SQUARE (I'm really not sure we have that many key features)

### VGA Control Files 
https://github.com/knightmkarson/Elliot-C.-Karson-K.-287-Final-Project-Repository/blob/main/vga.v

Purpose: Controls VGA timing signals
Responsibilities:
Manages display synchronization
Generates horizontal and vertical sync signals
Outputs pixel coordinates

## Detailed Implantation 
 

<img width="210" height="331" alt="Screenshot 2025-12-11 at 15 45 47" src="https://github.com/user-attachments/assets/6fe2e80e-9792-4810-9eca-fa8ed31c8081" />


# Project Stages of Development
Throughout the creation of the project many vital stages occurred 

Photos from the link or photos button above. Remember description

## Challenges of Implementing 
Obstacle 1. Mapping inputs to movements 


![IMG_8213](https://github.com/user-attachments/assets/99f9c7c3-35f2-4f66-a458-f21d559edcbe)



Obstacle 2. Attempting to create platform state 


![IMG_8216](https://github.com/user-attachments/assets/6afe9de7-0278-41e5-9f06-9a6facc7ae6b)


## Solutions (eliot)

## Conclusion 
### **Future Improvements** 
In future fine tuning the creation of smoother movement and harder levels would be a stepping stone. With these being refined, the next step would be adding pixel art for Roberto & opposition. Leading to 
# Files Referenced 

<img width="241" height="364" alt="Screenshot 2025-12-11 at 14 46 02" src="https://github.com/user-attachments/assets/3a2c3bff-99b7-4369-b8e9-281b3ebe4f08" />

# Citations and References (Eliot)



