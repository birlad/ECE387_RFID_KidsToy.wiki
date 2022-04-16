# Overview
This toy implements RFID technology to build a game that will help boost memory skills in people of all ages. Players will have multiple blank cards that cannot be visibly distinguished from each other, which will be scattered on a table. Each card will have an integer value attached to it, which will change every time the game is played - each card will need to be tapped on the RFID reader every time a new game starts. A pseudo-random target integer will be generated in the game code. Players have to pick up a card and tap it on the RFID scanner to "guess" if that is the correct number. The number associated with that card will be displayed on an LCD screen, along with whether that was the right number or not. If not, they place the card back on the table (not necessarily in its original position). The next player then picks up and taps a card to guess, and the game continues until a player taps the card associated with the target value. The target value in the code will change every time an incorrect guess is made. The new target value will be displayed on the LCD. Players can then remember if a card with the new target value has been scanned already and try to guess it correctly, which will help them build memory skills.

# Components
The Arduino Uno R3 (ATmega328P microcontroller) will be utilized to build this game, along with the following components:
* MFRC522 RFID Scanner
* MIFARE Classic 1K Cards
* HD44780 I2C LCD Display
* AC/DC Power Adapter

Other components may be added as needed.

# Further Applications
To make the game more educational, further game modes can be added to be combined with the basic memory game. One such example is to decorate the cards in such a way that no two cards look similar. Two cards will then be "paired" with each other to help teach kids about certain topics, such as: states and their capitals, antonyms of words, etc. The idea is that kids will tap one of the cards and then they have to guess, for example, the "state" or "capital" associated with the card that was just tapped. The values on the cards will not change with each game play. This game mode and others may be added as further applications to provide the ability to play multiple games using the same game components.
