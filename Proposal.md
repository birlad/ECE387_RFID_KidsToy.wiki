# Overview
This toy uses RFID to build a game that will help boost memory skills in people of all ages. The basic concept is to have multiple blank S50 cards that cannot be distinguished from each other, which will be arranged into a rectangular array on a table. Each card will have some sort of value attached to it, which will change every time the game is played. Players then pick a card and tap it on the RFID scanner to "guess" if that is the correct card. If not, they place the card back into its place in the rectangular array. The next player then picks a card to guess, and the game continues until a player  guesses the card associated with the right value. Other players can increase their chances of winning by remembering which cards have already been guessed.

# Components
The Arduino Uno R3 (ATmega328P microcontroller) will be utilized to build this game, along with the following components:
* MFRC522 RFID Scanner
* MIFARE S50 Cards
* LCM1602C LCD Display

Other basic components (LEDs, Piezo, etc.) may be added as needed.

# Further Applications
To make the game more educational, further game modes can be added to be combined with the basic memory game. One such example is to decorate the cards in such a way that no two cards look similar. Two cards will then be "paired" with each other to help teach kids about certain topics, such as: states and their capitals, antonyms of words, etc. The idea is that kids will tap one of the cards and then they have to guess, for example, the "state" or "capital" associated with the card that was just tapped. The values on the cards will not change with each game play. Other such game modes may be added. 
