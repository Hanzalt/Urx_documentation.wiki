# Tutorial in points
1. Download Arduino software
2. Download URXos and URXos library
3. Import URXos library
4. Download Arduino nano every board config
5. Plug in URX to your computer
6. Upload code
# Tutorial in pictures
1. Download Arduino
> 1. Click on this link: https://www.arduino.cc/en/software and download Arduino software for your os (I prefer Arduino 1.8.9 over 2.0) 
> 2. If you have windows download: Windows Win 7 and newer not Windows app
> 3. Download and install arduino

![1_Arduino_stahovani](https://user-images.githubusercontent.com/63101085/203099674-40ab29de-6cd6-431e-86cc-acb59109b4ad.jpg)

2. Download URXos and URXos library
> 1. Click on this link: https://github.com/Hanzalt/Urx_documentation
> 2. Click Code in green box
> 3. Download zip
> 4. After downloading zip file, extract all the files

![2_Github_stahovani](https://user-images.githubusercontent.com/63101085/203100015-bd54bc46-7e72-4513-980f-05561a7d3209.jpg)

3. Import URXos library
> 1. URXos and URXos library is in folder Firmware
> 2. Open URXos in Arduino IDE (just double click file URXos)
> 3. Add library: Click Sketch -> Include Library -> Add .ZIP Library...
> 4. Then find URXos library: Firmware -> Urxos_library -> URXos_library_X-Y-Z.zip

![3_Knihovna_importovani](https://user-images.githubusercontent.com/63101085/203101504-8239c8ec-2c53-4675-bac3-63b1862db263.jpg)
Your Arduino IDE probably looks different, because I have downloaded One Dark theme from this link: https://github.com/konrad91/OneDarkArduino

4. Download Arduino nano every board config
> 1. Open board manager: Click Tools -> Board: "Something" -> Boards Manager...
> 2. Then type: arduino nano every and install Arduino megaAVR Boards

![4_Deska_arduino_nano_every](https://user-images.githubusercontent.com/63101085/203105167-d34004c5-9d90-4d04-a795-9a3be75149a2.jpg)
![5_Board_manager](https://user-images.githubusercontent.com/63101085/203105179-d95950ea-50b0-4345-8c0a-00c786be716c.jpg)

5. Plug in URX to your computer
> 1. First connect cable to URX (micro usb on the right)
> 2. Set board information: In Tools bar set
> * Board -> Arduino megaAVR Boards -> Arduino Nano every
> * Registers emulation -> None (ATMEGA4809)
> * Port -> Port where you have arduino connected

![6_Tools_board](https://user-images.githubusercontent.com/63101085/203106494-2a56514f-103c-45eb-ab3c-8054ed758c6c.jpg)
![6a_Tools_registers_emulation](https://user-images.githubusercontent.com/63101085/203106395-864b9b41-0b20-4bc1-9b8e-148412dcb6cb.jpg)
![6b_Tools_port](https://user-images.githubusercontent.com/63101085/203106638-3c62cac4-c6cf-4220-87e0-e5af30c80b4c.jpg)

6. Upload code
> 1. Click on -> Upload (Arrow to the right)
> 2. If you see this ERROR: avrdude: jtagmkII_initialize(): Cannot locate "flash" and "boot" memories in description, don't worry it's an internal error

![7_Upload](https://user-images.githubusercontent.com/63101085/203107209-25ec5815-34bf-477e-8d67-6ea37114e893.jpg)
**HURRAH!! If you have followed all the steps you should have the new firmware in your URX, but if you have any problems just go to our discord and ask community what to do.**
