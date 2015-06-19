Welcome to the Airport-Baggage wiki!

### Description of project
This project consist of a step7 Siemens program, and WinCC Flexible 2008 hmi project integrated. It will be simulated using Nirtec machines simulator. It will also be designed in phases.
The scenario is as follows, there are 3 conveyors, 1 joint table, and a sorter conveyor with a mechanical arm. There are also stack lights to show status, and proximity sensors to detect cases. The system will have auto/manual modes. Safety will also be taken into consideration, jams, estops, etc.

![](http://www.enigmabits.com/wp-content/uploads/2015/06/airportBaggage.jpg)
Note that I have added those 3 stack lights. In the original machine those aren't included by default. I also modified several I/O, change speed of sorting conveyor, and modified gravity settings for cases. You might ask why did I made all those modification take a look at my initial attempt about 3 years ago.

[https://www.youtube.com/watch?v=gEzhvvtk1Ug](Airport baggage 1st attempt)

### Design phases
* Create conveyor FB and run it in manual. Done
* Add logic for joint table, and sorter conveyor. Done
* Add remaining cases to outputs for conveyor FB. Done
* Add logic for counting the cases, and stopping conv
 	when completed all cases. Need to add timer after last case
				  or else cases get stuck
*  Add logic for jam
*  Create hmi for one conveyor.
*  Add FB's for conveyor 2 and 3 and test them.
*  Create hmi for allconveyors.

Add all files needed to run project.

Add design document guidelines.

I/O List.

Video link to show conveyor 1 running in manual.