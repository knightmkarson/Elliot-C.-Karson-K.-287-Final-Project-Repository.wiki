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

### Alberto's Rendering 
Alberto's rendering is mostly within the alberto module, as we define the character coordinates and where in the character is. It was in this module that we first decided of the dimensions of Alberto. 

These coordinates and in character signal are then used by the background to actually render it as red within those coordinates.

To resume: 
The alberto module creates coordinates for the character, then uses these coordinates to define where in the character is. Then in the background module, in the character is colored red to render it. 

### Visual Results 

1. Intro Screen

![IMG_6960](https://github.com/user-attachments/assets/1f7df493-f966-4759-b8f4-75b40299931e)

* Completed and states "Rushhour"

2. Intro Level 
 
![IMG_8227](https://github.com/user-attachments/assets/08edaa27-906a-44bb-bd31-a3be4ba9fd13)

* Platforms Alberto must traverse 

3. Completion Screen

![IMG_6961](https://github.com/user-attachments/assets/e9de317c-a3de-4490-a329-e41231465793)

* Appears when Alberto successfully traverses.

4. Failure Screen

![IMG_8215](https://github.com/user-attachments/assets/639f4c11-bbed-47ae-b50b-c57424e389b7)

* Screen shown when Alberto is unable to traverse.

### Memory (Eliot)

## Key Files (Eliot)

## Key Features (Eliot)


### VGA Control Files (eliot)
test 

### Generation Process (Eliot)
"Overview on how messages are made. IE This happens causing that to happen like Next states"

## Detailed Implantation (Eliot)
*Game process? 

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



