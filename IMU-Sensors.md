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
<summary><b>Title3</b></summary>

fill here
</details>