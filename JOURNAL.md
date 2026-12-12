September 20 - Off to a good start (I hope)-
  - Researched potential Shape Memory Alloys/Polymers (SMAs/SMAPs) that could be used, nitinol might be promising
  - Understood heat training process for nitinol
  - Not sure how to train nitinol easily, might consider ways to used pre trained nitinol rather than having to train it myself.

    TOTAL TIME -- 3 Hours


September 22 - Learning CAD design-
  - Got Autodesk Fusion on personal license
  - Began learning dirt basics: sketching, extruding, filleting, etc.
  - Being experinced with Blender, using shift+mmb to orbit was annoying with just mmb being my instinct

    TOTAL TIME -- 4 Hours

September 23 - Continuing with CAD-
  - Understood parameters in Fusion
  - continued understanding materials that can be used
  - Nitinol may not be ideal but further research is needed
  - Trying to understand actual geometry of claw, looked into similar projects on compliant mechanisms
    
    TOTAL TIME -- 2.5 Hours


September 25 - Sketching the gripper-
  - Decided to forget about tutorial and just start modeling.
  - Made good progress, about halfway done with gripper itself.
  - Nitinol may not be able to sustain a fource sufficient to grip an object for extended periods of time.
  - May employ a ribbed structure to maintain open or closed shape for extended durations. Here is my best attempt at explaining it without the CAD sketch. Picture a spiral-bound book whose covers are held a fixed distance apart closer than the pages' natural flat length, so the pages are always under slight compression and have to bend into a curve rather than lie flat. This means that the dirrection of bowing is not fixed. if we push on the spine from one side and they will snap to curve the other way, then stay there with no force needed, until pushed back. Attached sloppy MS paint drawing below this (good luck understanding anything :).
    <img width="318" height="437" alt="image" src="https://github.com/user-attachments/assets/f6a7fd4d-8259-4cb9-8fbd-29459819c710" />
  - Also included two references from other creators (neither my work, nor a final idea) for reference.
    <img width="192" height="144" alt="image" src="https://github.com/user-attachments/assets/d9383f1d-8b37-4a44-ac79-8c0a4afc8d87" />
    
    Credit- Petar Crnjak on https://hackaday.io/project/174555-compliant-robotic-gripper
    <img width="1277" height="960" alt="image" src="https://github.com/user-attachments/assets/45008fe4-43e9-491d-a318-ebee9d7c6961" />
    Credit- Fabian Veile on https://www.printables.com/model/86936-bistable-compliant-robot-gripper-fractal-fingers/related



    Total time -- 4 Hours


September 29 - Test Print-
      - Finished non SMA actuated version of gripper without the bistable ribs, just to test if the rib thickness, rib spacing, overall scale off the gripper etc. were suitable.
      - Currently ribs are 1 mm thick with 5 mm spacing.
      - Sent test print to robu.in to print with their online FDM printing service.
      - Sent in PETG with a 20% infill based on google search.![Uploading 2026-10-04 17.56 (1).jpeg…]()
      - No Idea how well this will work out.
      
  Total time -- 3.5 Hours
  (I forgot to commit this one then so I did it now)

October 4 - Received First Version-
  - Received print from robu.in after nearly a week.
  - My pessimism was justified
  - 1 mm thick PETG ribs is almost completely rigid, not flexible at all.
  - It may be flexible over longer ribs but not so in ribs that range from 5 mm to 25 mm.
  - Feel bad about how badly this failed but I cant say I expected this to work.
  - Attached pictures of failed design.
<img width="1512" height="2016" alt="2026-10-04 17 55" src="https://github.com/user-attachments/assets/b3af8193-de64-432f-a088-dbfe7363b7fa" />
<img width="3024" height="4032" alt="2026-10-04 17 55 (1)" src="https://github.com/user-attachments/assets/978ea615-6cf8-4516-b8d0-b1df6b1a366c" />
<img width="3024" height="4032" alt="2026-10-04 17 54" src="https://github.com/user-attachments/assets/28ae398a-a19a-4fd4-b6db-8108742daed0" />
<img width="3024" height="4032" alt="2026-10-04 17 56" src="https://github.com/user-attachments/assets/9daabe3b-5b43-409a-b57d-10ec5233405e" />
<img width="3024" height="4032" alt="2026-10-04 17 56 (1)" src="https://github.com/user-attachments/assets/a3bc680c-70f9-4eb4-aac0-9347ceb4c881" />

**October 6 - Setting Some Rules-**
  - I finally created a README for this project to describe what my current idea is.
  - It contains things like
      - The 6 objectives for the project, to give an idea of what completion might actually look like
      - The current design I am pursuing
      - An estimated BOM
  - The main idea is that I may be able to have all non electrical parts printed in place using existing multi material capabilities that exist on the market today, electrical wiring also be as simple as possible and that there be no leakage of current that may damage other parts of the ROV or the environments where it may be deployed.
  - It also includes a brief outline of why I chose a specific design.

Total time -- 0.5 Hours

**10 December - Picked up after a long time, missed out on work due to other commitments**
  - I spent some time reading about how to actually power the nitinol and control it with a microcontroler
  - I decided I would use a barrel jack power adapter then use a barrel jack adapter so that I could use jumper wires to be able to control nitinol. The power will go through a mosfet switch so that i could control it using a microcontroller.
  - The microcontroller give me two advantages: I can control opening and closing in a more intuitive way later in the project, secondly it will limit how long current is applied, thereby ensuring that the wire is not re trained to a different shape.

    Total time -- 2.5 Hours
