# What is this, and why did I create it?
This GitHub project provides the code, hardware list and instructions to build a set of buttons to mount on your motorcycle and control a roadbook navigation app while you're riding.

I built this to work with the app provided by [RallyMoto](https://rallymoto.co.uk/) ahead of doing their [Adventure Spec Wales 500 event](https://rallymoto.co.uk/wales-500/) in July 2023. I planned to use a tablet to display the roadbook on my 2008 BMW R1200GS, but I wanted a better solution to advance the instructions and adjust the trip meter than using the touchscreen, especially with the complications of wearing gloves and having rain on the screen.

While commercial solutions are available, and in some cases are better quality than this solution, they are somewhat expensive. I have no interest in making a profit from the solution I've put together and sadly I don't have time to build them for everyone, so I wanted to present it in a way anyone else can build if they want to, with as few specialist skills as possible.

It's worth noting that I've built it in line with my skills and experience - there are better and cheaper ways for certain, but this is my way.

All the files are [here.](https://github.com/Aeridera/MotorcycleRallyTabletControlButtons/tree/main)

# Hardware
* Samsung Galaxy Tab Active 2 SM-T395. I bought mine second-hand on eBay for £53.99 in April 2023. While now slightly old, it's an ideal low-cost tablet for this kind of thing because it runs the Android operating system and is waterproof (IP68).
* A USB on-the-go (OTG) charger for the tablet. Although there are pogo dock pins on the long edge of the case, they won't allow a fast enough charging rate to keep the tablet topped up while navigating on full brightness. You can't use a normal USB charger because both the charging cable and the cable to the buttons need the USB-C port on the bottom of the tablet. An on-the-go adapter, from Amazon or eBay, will allow you to connect both to the same port.
* A [Pro Micro](https://thepihut.com/products/pro-micro-5v-16mhz) ATmega32u4 microcontroller. This is the brains of the thing, it's a cheaper clone of the popular Arduino board, but it can emulate a keyboard, which is essential for this project. They're usually cheapest on eBay.
* A 1 meter Micro-USB to USB-A cable to connect the buttons to the on-the-go adapter.
* 4 x RS PRO Miniature Push Button Switches [734-6704](https://uk.rs-online.com/web/p/push-button-switches/7346704). Other buttons would work, but the 3D design is for these, they're waterproof and they are good quality.
* Some multi-core cable. I used CAT5 network cable, not for any special reason other than I have a lot of it around, and it's decent quality of a suitable gauge.

# Software
There's only one software file for this, which is [this one.](https://github.com/Aeridera/MotorcycleRallyTabletControlButtons/blob/5deb3e61a708831cfadbf4d9adf035d723528dca/Software/RoadbookRemote.ino) There are lots of inline comments explaining what each line does. You can modify it if you like, to change button assignments or timeouts perhaps, but for the basics, there is no need to change anything at all.

# 3D design.
I have made plastic housings for my R1200GS, for my friend's Super Teneres, and a generic mirror stalk version.
![](https://github.com/Aeridera/MotorcycleRallyTabletControlButtons/blob/main/Pictures/Housings.png)
* The GS and mirror stalk versions are just two buttons, to advance and return the roadbook. It fits in place of the stock foglight switch.
* The Super Tenere version uses all four buttons, to advance and return both the roadbook and trip meter. It mounts on the handlebars adjacent to the indicator switch.

In retrospect the four-button version is superior. For reference, f3d files are 3D CAD models you can edit, stl files are GCode files that you wouldn't normally edit, but you can send directly to a 3D printer.

I designed the files using [Autodesk Fusion 360](https://www.autodesk.co.uk/products/fusion-360/overview) CAD software, which is free for personal use. I 3D printed the parts, using my [Prusa i3s](https://www.prusa3d.com/category/3d-printers/) and the PrusaSlicer software, and PETG filament.

I've published both the CAD files, in case you want to modify the design, and the sliced STL files, in case you just want to print the designs as they are, or send them to a printing service like [this one](https://i.materialise.com/en/3dprint) - I have no affiliation and give no endorsement, I haven't used their services.

# Assembly
1. Install the latest version of the RallyMoto [app](https://rallymoto.co.uk/the-latest-rallymoto-digital-roadbook-app-is-live/) on your tablet. Load up the example roadbook and get a feel for how it works just using the touchscreen.
2. Load the .ino software onto the microcontroller. Don't worry, it's not hard - you'll need the [Arduino IDE](https://www.arduino.cc/en/software) installed on your PC or laptop, and to connect the microcontroller to your PC or laptop using a USB cable. There's a full guide on how to do it [here](https://docs.arduino.cc/learn/starting-guide/the-arduino-software-ide), so follow that, but essentially, open the ino file in the IDE software, select your board type from the menu, and then upload it - finished.
3. 3D print, or have printed by a service, the plastic housing parts.
3. Start doing the soldering. The wiring colours I used are these:
* GND   Orange & White
* 2     Orange
* 3     Green
* 4     Blue & White
* 5     Green & White
* 6     Brown & White
* GND   Blue
* VCC   Brown

All you're doing for each button is shorting the respective pin to the ground so that the microcontroller knows that a button has been pressed.

![](https://github.com/Aeridera/MotorcycleRallyTabletControlButtons/blob/main/Pictures/Wiring.jpeg)

When I was assembling the four button ones I did a ground wire onto one pin of each button, feeding the wires from inside to out through the holes in the housing. Then I did the same with one wire to each remaining pin of the buttons to the respective pin of the microcontroller, and when I was all done, pushed the buttons into the housing. They're more press-fit than screw-in. Note that it's the microcontroller pin that determines what each button does, so if you want to change them, either swap wires, or swap it in the ino code and update the microcontroller!

# Waterproofing
When I used this in the event I just put the controller inside two plastic bags and zip-tied it inside my fairing. I wanted to do that thinking I might modify it further, but if you're doing it, I'd recommend [potting](https://en.wikipedia.org/wiki/Potting_(electronics)) the whole controller in epoxy instead, just to be sure.

# Use
Plug the microcontroller into the tablet via the on-the-go adapter, launch the RallyMoto app and open a roadbook. When you use the buttons the roadbook and trip will both adjust.

That's it! Here are some photographs of how it should look, I hope all of this is useful to someone!

![](https://github.com/Aeridera/MotorcycleRallyTabletControlButtons/blob/main/Pictures/Assembled%20and%20partial%20assembled.jpeg)
![](https://github.com/Aeridera/MotorcycleRallyTabletControlButtons/blob/main/Pictures/Super%20Tenere%20version.jpeg)
![](https://github.com/Aeridera/MotorcycleRallyTabletControlButtons/blob/main/Pictures/Two%20R1200GS%20alternatives.jpeg)
![](https://github.com/Aeridera/MotorcycleRallyTabletControlButtons/blob/main/Pictures/Super%20Tenere.jpeg)