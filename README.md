# SimYA
SimYA is a project that aims to teach architectural details practically with the help of virtual reality. In architecture education, the Building Science course is one of the most challenging courses for students.
In particular, when it comes to teaching students about the construction process, components, and functions
of basic structural elements such as walls and roofs, traditional teaching methods—which rely on textbooks,
technical drawings, and slides—prove insufficient. Therefore, to improve the teaching of the Building Science course and make the topics
easier for students to grasp, a 3D simulation program has been developed that allows students to
experience and apply relevant topics hands-on in a virtual environment. The program received project funding
from TÜBİTAK under the 1002 Rapid Support program, project number 217M147. To ensure the program is
accessible to everyone, it has been licensed under the GPL (General Public License) and its source code has been made publicly available.
The program features 3D simulation content that allows users to learn about basic structural elements such as foundations, walls, and roofs through hands-on practice. From the main login screen, the user can select the simulation
they wish to run.

<img width="900" height="508" alt="image" src="https://github.com/user-attachments/assets/f547dec2-d723-4a1d-ba8d-e5c540a44102" />

A simple, user-friendly interface has been designed for the program. In the upper-left corner of the screen, there is a drop-down list from which structural elements on the scene can be selected. Users can select a structural element either by clicking directly on its 3D model or by finding its name in this list. An interactive toolbar is located at the bottom of the screen. The user can perform operations related to the selected object from here. The structural elements in the simulation are interactively coded. Accordingly, the user can select any structural element and receive audio information about it. Alternatively, by removing layers, the user can see details such as what lies beneath and the order and manner in which the structural elements are joined.


In the program’s VR-supported mode, holographic hands that mimic hand movements in the virtual environment have been added to allow students to move interactive objects with their hands just as they would in real life (Figure 3). These holographic hands are fully compatible with the most widely used VR headsets, such as the Oculus Rift and HTC Vive.

<img width="713" height="414" alt="image" src="https://github.com/user-attachments/assets/8365301b-924c-4a3f-9a64-9a98918ea6a0" />

Moving Forward, Backward, Left, and Right When the user pushes button 2 on the right joystick forward, the character moves forward in the virtual environment; when the user pulls it backward, the character moves backward. By rotating button 2 on the left joystick left and right,
the user can steer the character.

<img width="907" height="542" alt="image" src="https://github.com/user-attachments/assets/33bc3896-3d2a-4b29-a181-c473d3dcef57" />

<b>Selecting Objects </b><br/>
When the user points at the object they wish to select and presses the trigger button on the right joystick, the object is selected.
A blue line appears around the selected object indicating that it has been selected.


<b>Holding Objects</b><br/>
When the user reaches toward the object they wish to pick up and presses the grip button on the right joystick, they can hold the object in their hand. When the user releases the grip button, the object falls to the ground. To simulate the sensation of holding as realistically as possible, the program’s holding, gripping, and releasing features have been specifically coded.

The program was developed using a simple “take-apart and reassemble” logic. Students can take apart and reassemble the materials on the structure as they wish. In this way, they can learn about these materials through hands-on trial and error. For example, if a component is placed in the wrong order or not installed correctly on the structure, it falls off. The student thus realizes they have installed the component incorrectly and has the opportunity to learn through hands-on trial and error—applying the knowledge gained earlier in class—how to install it correctly by doing it themselves and experiencing the process firsthand.
