The main program of this project tried to use three different programming languages to complete. Specifically, due to the needs of prior period of designing projects, this project tried to implement basic functions in Python and tested them. Test code for Python is [here](https://github.com/gao540166030/hello-world/blob/master/Code/main.py). After determining the project's implementation plan, the programming language is converted to [C](https://github.com/gao540166030/hello-world/blob/master/main.c) and [C++](https://github.com/gao540166030/hello-world/blob/master/main.cpp). The final version of the project programming language used C++, code link for C++ is [here](https://github.com/gao540166030/hello-world/blob/master/main.cpp). To realize the early design requirements, the final version of the code has detailed comments.In addition, in order to present the real-time results to users in a more intuitive way, this project uses QT to design a graphical user interface. Design code is [here](https://github.com/gao540166030/hello-world/tree/master/myValueControl).

# Flow Chart for main
![1](https://github.com/gao540166030/hello-world/blob/master/Images/Flow%20Chart.png)

# QT
When the external sensor detects that no one approaches and the tilt sensor is not triggered, the security monitoring system transmits this signal to the screen and the PCB at the same time. The lights on screen and PCB are green.
![2](https://github.com/gao540166030/hello-world/blob/master/Images/green.png)


When the external sensor detects that someone is approaching, the security monitoring system transmits this signal to the screen and the PCB at the same time. The yellow lights on screen and PCB are on.
![3](https://github.com/gao540166030/hello-world/blob/master/Images/yellow.png)


Once the tilt sensor is triggered, the security monitoring system transmits this signal to the screen and the PCB at the same time. The red light on the screen is red. The PCB board will emit a red light and whistle or red and yellow lights and whistle depending on whether anyone is getting close or not.
![4](https://github.com/gao540166030/hello-world/blob/master/Images/red.png)





