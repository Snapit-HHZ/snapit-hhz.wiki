On the basis of the MVP that was defined using User Story Mapping in the Exploration phase, the next step is to create a prototype in a Living Lab. 

**Living Lab Setup**
The experimentation phase is conducted in a Living Lab environment. The specific environment for SnapIt is that of a business / office environment, because this is the context of use that is intended for the MVP. 
We would like to test the prototype first of all in the hallway of the Schwarz Group. Since it is a MVP, it can be assumed that vandalism or theft can be neglected for this first experimentation. Particularly as the buyer identifies himself beforehand, the inhibition threshold for fraud should be very high. 

**Test Phase**
We assume that a test phase of 8 weeks is a good time frame for testing our prototype: It will take some time until everybody in the office knows about the new product and how to use it. Besides it is important to observe the ongoing use: If people do not only want to test it, because it is new, but if they use it in their everyday life, because they like it. Before the test phase the prototype needs to be developed and after the conduction, the collected data needs to be analysed. So the whole experimentation phase takes longer than the test phase.


**Data Collection**
We propose to formulate hypotheses in order to identify the data that needs to be collected.
- The first hypothesis is about the usage of SnapIt. Does our target group accept the new fridge as a new way for buying drinks at work? So the first hypothesis says: _Employees use SnapIt to buy their drinks at work._
To test this we need to collect data about the number of bottles that were bought with the new machine and compare it to historical data that was collected by the former vending machine. If more bottles are sold using the new fridge system than bottles that were bought with the old machine over a same period of time, the hypothesis can be validated. Of course employees need an intro to the new machine first.

- The second hypothesis is that _users like to use the SnapIt vending machine._
This is tested by conducting interviews with employees that have just used it and ask how they liked it. So we collect qualitative data.

- The third hypothesis relates to our business model: _SnapIt is profitable and rises revenue_
Here the cost must be contrasted with the revenue that is generated. Also the scaling potential needs to be calculated in order to evaluate SnapIt's profitability. The revenue of SnapIt needs to be compared with the revenue of the old vending machine.

The prototype is developed such that it can validate or falsify our hypotheses. In our case we create a display placed on a fridge that is connected to paypal so that it can authorize the employee and subtract the prize of the drink from his or her account. We also need to equip the drinks with bar codes and the fridge with a scanner. We propose to implement the frontend that displays the user interfaces as well as the back end system with paypal. To integrate a stock system of the drinks in the backend is out of scope for the first MVP.

To summarize the MVP needs to implement the following functions:
- Scanning of a NFC tag of a credit card, iPhone, Applewatch... to recognize the user
- User authorization with the Snap It Application
- payment via paypal connection
- Feedback to the user using a display on the frigde to inform the user when he or she is authorized and what he or she has bought
