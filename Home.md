**ECE387 Final Individual Project - Kid's Toy**
**Dhruv Birla**

# Overview
This is a simple memory game toy based on the MFRC522 RFID reader and MIFARE Classic 1K RFID cards. Each card needs to be held to the reader to start the game, which will assign a pseudo-random value between 0 and 99 to the card. The LCD display will update showing the number of cards that have been successfully scanned and written to. After the count reaches 10, each player takes turns holding a card to the RFID reader. This will show the value that the card has been assigned on the first row of the LCD display, and then the target value to guess on the bottom row. The target value will be one of the 10 assigned numbers in the game. When a player holds the card with the target value to the RFID reader, the LCD display updates to show the value on the top row and a message that says "Game won!"

# Video Demo
Here is a link to the YouTube video demo for this game: [https://youtu.be/UkU-yUB7Rr0](https://youtu.be/UkU-yUB7Rr0)