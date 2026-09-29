IMU (BNO055) Problems 
---

<details>
<summary><b>Datasheet BNO055</b></summary>

Click here to go to: **[Datasheet](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bno055-ds000.pdf)**

</details>



<details>
<summary><b>I'm sometimes losing data over I2C, what can I do about this? </b></summary>

Depending on your system setup, you might need to adjust the pullups on the SCL and SDA lines to be a bit stronger. The BNO055 has very tight timing requirements on the I2C bus, requiring short setup and rise times on the signals. By default the breakout board has 10K pullups, which might be too weak on some setups. You can shorten the rise times and extend the setup time on the I2C lines with 'stronger' pullups. **To do this simply add a 3.3K pullup on SCL and a 2.2K pullup on the SDA line** with a breadboard or perma-proto board, which will override to weaker 10K pullups that are populated by default. See the image below for details:

<img width="641" height="420" alt="image" src="https://github.com/user-attachments/assets/3714083f-a09e-4db6-9a04-0cf79db4f7d9" />

</details>



<details>
<summary><b>Wiring for microcontrollers</b></summary>
You can easily wire this breakout to any microcontroller, we'll be using an Arduino. For another kind of microcontroller, just make sure it has I2C capability, then port the code - it's pretty simple stuff!

1. Connect the assembled BNO055 breakout to an Arduino Uno, follow the wiring diagram.

<img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/80b7c71d-b778-402d-b3ca-4759a961c4e1" />


2. Connect Vin (red wire, positive) to the power supply, 3-5V is fine. Use the same voltage that the microcontroller logic is based off of. For most Arduinos, that is 5V
3. Connect GND (black wire, negative) to common power/data ground
4. Connect the SCL (blue wire) pin to the I2C clock SCL pin on your Arduino. 
5. Connect the SDA (yellow wire) pin to the I2C data SDA pin on your Arduino.

</details>