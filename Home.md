# What is this, and why did I create it?
This GitHub project provides the code, hardware list and instructions to build a set of buttons to mount on your motorcycle and control a roadbook navigation app while you're riding.

I built this to work with the app provided by [RallyMoto](https://rallymoto.co.uk/) ahead of doing their [Adventure Spec Wales 500 event](https://rallymoto.co.uk/wales-500/) in July 2023. I planned to use a tablet to display the roadbook on my 2008 BMW R1200GS. Still, I wanted a better solution to advance the instructions and adjust the trip meter than using the touchscreen, especially with the complications of wearing gloves and having rain on the screen.

While commercial solutions are available, and in some cases are better quality than this solution, they are somewhat expensive. I have no interest in making a profit from the solution I've put together, so I wanted to present it in a way anyone else can build if they want to, with as few specialist skills as possible.

It's worth noting that I've built it in line with my skills and experience - there are better and cheaper ways for certain, but this is my way.

# Hardware
* Samsung Galaxy Tab Active 2 SM-T395. I bought mine second-hand on eBay for £53.99 in April 2023. While now slightly old, it's an ideal low-cost tablet for this kind of thing because it runs the Android operating system and is waterproof (IP68).
* A USB on-the-go (OTG) charger for the tablet. Although there are pogo dock pins on the long edge of the case, they won't allow a fast enough charging rate to keep the tablet topped up while navigating on full brightness. You can't use a normal USB charger because both the charging cable and the cable to the buttons need the USB-C port on the bottom of the tablet. An on-the-go adapter, from Amazon or eBay, will allow you to connect both to the same port.
* An Pro Micro ATmega32u4 microcontroller. This is the brains of the thing, it's a cheaper clone of the popular Arduino board, but it can emulate a keyboard, which is essential for this project.
* A 1 meter Micro-USB to USB-A cable to connect the buttons to the on-the-go adapter.
* 4 x RS PRO Miniature Push Button Switches [734-6704](https://uk.rs-online.com/web/p/push-button-switches/7346704). Other buttons would work, but the 3D design is for these, they're waterproof and they are good quality.
* Some multi-core cable. I used CAT5 network cable, not for any special reason other than I have a lot of it around, and it's decent quality of a suitable gauge.

# Software
There's only one software file for this, which is [this one.](https://github.com/Aeridera/MotorcycleRallyTabletControlButtons/blob/main/RoadbookRemote.ino) There are lots of inline comments explaining what each line does. You can modify it if you like, to change button assignments or timeouts perhaps, but for the basics, there is no need to change anything at all.

# 3D design.
I have made plastic housings for my R1200GS and for my friend's Super Teneres.
* The GS version is just two buttons, to advance and return the roadbook. It fits in place of the stock foglight switch.
* The Super Tenere version uses all four buttons, to advance and return both the roadbook and trip meter. It mounts on the handlebars adjacent to the indicator switch.

In retrospect the four-button version is superior.