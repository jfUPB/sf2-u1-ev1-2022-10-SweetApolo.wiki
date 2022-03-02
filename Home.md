# ASCII & BINARY PROTOCOL INTERFACE PRACTICE
### For this exercise, we're implementing an interface where we can read the states of some sensors and actuators using an ASCII and a Binary protocol through Arduino.

![image](https://user-images.githubusercontent.com/46961682/156397260-26bf552e-e7fc-4ef4-afe5-a7bfb8c4609b.png)
![image](https://user-images.githubusercontent.com/46961682/156397297-883ac9a7-4a16-4f83-9b56-fb615d2ef0b7.png)



Let's first review the ASCII protocol implemented on the Arduino for this challenge.

If the Serial is available, we're gonna read the data sent by the user which will indicate which action the program should perform: read the state of all sensors, read the state of all actuators, or choose to change the state of an specific actuator (which is a LED turning on/off in this case). For this, the user should either the word "sensores" or "actuadores", or a pair of numbers in the format "number of LED ,_ 1 or 0 (on/off)_".

![image](https://user-images.githubusercontent.com/46961682/156398198-396b9cff-113c-4dcf-9d22-41975f5efbe3.png)

The words "sensores" and "actuadores" are sent when two buttons in the interface are pressed, and the pair of numbers must be written by the user on the corresponding input field that is also shown on the interface.

When the action is chosen, it is written and sent through a Serial thread onto our Unity code. This essentially means we're exchanging data between our Arduino and Unity, by reading and writting depending on each method called.



Now let's take a look to the Binary protocol in our Arduino.

We start off very similarly to the ASCII protocol, just defining our sensors and actuators accordingly.

We create a DataFrame with a lenght of 3. This basically allows us to create a sort of array where we will store 3 bytes. We will compare the first byte to define which action will be held (read sensors, read actuators, or change state). If the first byte indicates that the action is to change the state of a sensor, then we enter another "if" where we will compare the second element of the DataFrame to decide which sensor will be changed, and then compare the third element of the DataFrame to decide what will the new state of that chosen sensor be.

As you can notice, in 2 of these 3 possible actions, we only needed one byte to determine an action, whilst on the "change state" we do need 3 bytes in order to complete the state change. Since it is impossible for the system to know how many bytes does it need to read, we decided to always make the system read 3 bytes and depend on the first one to decide the actions.

![image](https://user-images.githubusercontent.com/46961682/156398398-cd94ed71-e367-43f8-ad0f-4faa5ab59084.png)


As for the Unity interaction with our Binary protocol, it is essencially the same as the ASCII one: with two buttons, we send the corresponding first byte to our DataFrame, in order to read sensors or actuators depending on the value of that byte (note that since we need to fill the DataFrame array of 3 bytes, we send the first one and fill the other two slots with the value 0, which we will disregard in this case). And with an input field, we send the array of 3 bytes: [change state, sensor, new state].

![image](https://user-images.githubusercontent.com/46961682/156398521-63260f26-f0ee-43a0-8b81-1a1524ecc257.png)


