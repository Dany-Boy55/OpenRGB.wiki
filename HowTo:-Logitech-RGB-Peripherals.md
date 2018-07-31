In order to control the LED lights on logitech devices, you need to place the apropriate DLL library on the same folder of your executable. I'm no layer but the license says something about no redistribution, so I'm not including the file in this repo. Follow these steps in order to enable Logitech light control:

### If you are building the solution yourself
* Be sure to have the latest LGS (Logitech gaming software) installed on your PC
* Enable "Allow games to control illumination" under Options --> General
* Get the SDK from [here](http://gaming.logitech.com/sdk/LED_8.98.zip)
* Extract and locate LogitechLedEnginesWrapper.dll under Lib/LogitechLedEnginesWrapper/X _Your CPU architecture here_ /
* Copy and paste said file into /OpenRGB/lib

### If you just want to use the app (you got it from releases)
* Be sure to have the latest LGS (Logitech gaming software) installed on your PC
* Enable "Allow games to control illumination" under Options --> General
* Get the SDK from [here](http://gaming.logitech.com/sdk/LED_8.98.zip)
* Extract and locate LogitechLedEnginesWrapper.dll under Lib/LogitechLedEnginesWrapper/X _Your CPU architecture here_ /
* Copy and paste said file into the folder where your executable file is located. Typically C:/Users/Program Files(X86)/OpenRGB