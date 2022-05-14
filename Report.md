# Video Demo
Here is a link to the YouTube video demo for this game: [https://youtu.be/UkU-yUB7Rr0](https://youtu.be/UkU-yUB7Rr0)

# Overview
This is a simple memory game toy based on the MFRC522 RFID reader and MIFARE Classic 1K RFID cards. Each card needs to be held to the reader to start the game, which will assign a pseudo-random value between 0 and 99 to the card. The LCD display will update showing the number of cards that have been successfully scanned and written to. After the count reaches 10, each player takes turns holding a card to the RFID reader. This will show the value that the card has been assigned on the first row of the LCD display, and then the target value to guess on the bottom row. The target value will be one of the 10 assigned numbers in the game. When a player holds the card with the target value to the RFID reader, the LCD display updates to show the value on the top row and a message that says "Game won!"

# Materials and Costs

## Materials
* MIFARE Classic 1K Cards
* I2C LCD
* MFRC522 RFID Reader
* Arduino Uno
* Jumper Wires

## Costs
Below is the cost of each item I bought for this project:

![cost](https://user-images.githubusercontent.com/69487256/168403558-360e733d-0933-4470-8fe9-00568aa5cf7c.png)

I did not include the cost of other items I already had which I used for this project, including the Arduino Uno R3 ($23.00 as of now) and jumper wires.

# Design Process

## Steps
I started out with the MFRC522 RFID Library for Arduino, available at [https://github.com/miguelbalboa/rfid](https://github.com/miguelbalboa/rfid). Specifically, I looked at the [DumpInfo](https://github.com/miguelbalboa/rfid/tree/master/examples/DumpInfo) and [ReadAndWrite](https://github.com/miguelbalboa/rfid/tree/master/examples/ReadAndWrite) to learn how the MFRC522 chip writes to/reads from cards.

Next, I did my research to find [MIFARE Classic cards](https://www.amazon.com/YARONGTECH-13-56MHZ-14443A-Printable-Classic-Plastic/dp/B01FR66KWI?th=1) compliant with my chosen MFRC522 module. From here, I traced the ReadAndWrite module to see how data is read from/written to the cards and I looked at the DumpInfo example to see how the data from the card is accessed.

After getting those pieces, I created an array of numbers to store the 10 random numbers to write to the cards. From this point, I coded and tested in pieces, displaying the 10 random numbers to the Serial monitor on the Arduino IDE and selecting a target value from that at first. 
![target-and-nums-values](https://user-images.githubusercontent.com/69487256/168402667-65634739-208a-4c20-bdf1-4340b539cb98.png)
Next, I wrote a program to write each element from the array of random numbers to each card when it is held to the RFID reader, trying to do it with as little data manipulation as possible. I then created a method to read the written data from the cards. Finally, I added a way to check if the scanned value of the card during the reading process matches the target value in the code. For each of the steps in the above paragraphs, I tested and debugged using both the Serial monitor (these statements can be seen in my code, in the MemGame-1.ino file.

## Problems and Future Improvements
I ran into some problems with writing and reading data because the writing method seemed to continuously keep writing from elements 0-9 of the random number array to the same card when held to the RFID reader. I fixed this by noting the UID of each card that I was using and writing to that card only once with the help of a boolean array to track which cards have been written to already. While this approach works, one flaw with this approach is that the game can only be played with cards that have the same UIDs unless the players are able to modify the code to make it work with the cards that are available to them.

Additionally, reading data from the cards was hard because I had to detect card removals so the program wouldn't just detect null values being read from the reader when there was no card held to it (this would result in a value of "48" being read, so I made sure to exclude 48 from the array of random numbers I use in the program). I used booleans and a way to check against the old value that was read to make sure that the program would still run smoothly. While the program still reads 48 when no card is held to it, this doesn't interfere with the gameplay in any way. One possible improvement for the future would be to create a more efficient way of reading from the cards to check against the target value.

I also was not able to add the second game mode as described in my proposal, which was to make an educational game for kids to match states to their capitals, due to time constraints. This is one other item that can be added to improve the game further.

## Power Reduction Techniques
The MFRC522 library has built-in techniques to reduce power consumption - mainly, the void loop() method in the Arduino IDE exits if the MFRC522 RFID Reader does not detect any card being held to it. I had to modify this so that my game would keep running even when no card was held to it. I did utilize a technique to make sure that the RFID Reader only wrote to cards when it detected one. However, the reading part of my code runs continuously, even when a card isn't actively held to the reader. Changing this would help reduce power consumption even more and make the game run better as well.

# Resources
* Arduino RFID Library for MFRC522 - [https://github.com/miguelbalboa/rfid](https://github.com/miguelbalboa/rfid)
* Reading multiple cards using the UID of available cards - [https://www.instructables.com/RFID-RC522-Data-Reader-Multiple-Cards-With-Arduino/](https://www.instructables.com/RFID-RC522-Data-Reader-Multiple-Cards-With-Arduino/)
* Converting array of bytes to array of chars - [https://forum.arduino.cc/t/is-it-possible-to-convert-a-byte-to-char/373366/12](https://forum.arduino.cc/t/is-it-possible-to-convert-a-byte-to-char/373366/12)