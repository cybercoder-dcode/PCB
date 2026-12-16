# Modules 

> this doc is simply to record all ideas and enlist the various features I desire in each module, It will be timelogged so as to keep track of changes.

## Motor Module
> One of the easier modules to design cause it doesnt take that much time to develop a motor board and rest of boards can have pinouts designed to this one
### Details:
- Target Motors - N20 12v Motors with encoders (A bit overused but are cheap, good torque and most importantly have encoders which are essential in anything precision)          
![image](https://cdn.hackclub.com/01a1e8b4-54a7-7bf2-b893-7d1ea1e3e444/paste-1794905492968.png)

- Target Motor Driver - TB6612FNG, Easy to use, small form factor and again cheap. ![image](https://cdn.hackclub.com/01a1e8b6-84af-71d4-a111-eefd54b9e43d/paste-1794905635066.png)

Now either I can Use this board as is or have the option to completely design my motor board whout a breakout board.
A custom board although will be harder to design and iterate will be much smaller and more customizable. Like this generic HW -188 variant ig does not have all features I need. First of all the pins are way too small like it wont be able to handle much current as is. Like is just on the brink. Can draw 1.2 A continuous and 3.2A peak and motor stall current is 0.3 Amps actually who am I kidding this is well within the range. 
Check different commonly used motors - Oh N20 motors on 6V have 1A stall current so this will also work !
- Probably will design both board ideas and will test both out. 
- ![](https://cdn.hackclub.com/01a1e8bf-89c9-7a2a-bc41-676c05c8a58b/paste-1794906224931.png)
- Good inspiration board, contains a decoupling cap, P channel mofset and a zener diode for reverse current protection and VMOT goes via mofset and then through a set of caps to become usable directly via ic and motors
![Hello??
](https://cdn.hackclub.com/01a1e8c6-f1e8-706f-a114-da7e6f0b7c9b/paste-1794906713000.png)
- Cant understand why the source and drain gates are opposite I think?? My bad I had switched the input side up 😭  

- Directly connected wires for encoders routed internally through pcb. Each N20 Motor has 6 wires 2 for M+ M- and 4 for encoders 2 of which can be combined so effectively ve reduce wiring from 12 to 10 ! 😊
- Probably XT 60 connectors for using lipo batteries which will also have have a chonky connector. Like not a simple screw terminal but one much bigger.
- COnnecter for UBEC cause the wires never fit your normal terminal. UBEC -> MCU -> Motor board Voltage. 
- Remove standby pin never have I ever needed to disable it.
- Ok so 100% need debugging buttons and leds which manually run motors, Used this feature in this board and fell in love with it
![](https://cdn.hackclub.com/01a1e8d3-3e97-7fd8-841c-3934867a96af/paste-1794907518836.png)
![](https://cdn.hackclub.com/01a1e8d3-9352-731f-9830-b6d3ea9651e9/paste-1794907540817.png)
- As you can see has 2 sets of buttons and leds which can help me to run and debug motors without ever needing to use a mcu!! ⭐ 
- 1 more debug led to indicare reverse polarity actually wont be a big concern but still needed
- Test probes, Power Led (Enough leds), 
- Capacitors almost forgot these!!
- Maybe a fuse which when getting hot like breaks the circuit saw a great scott video on these, Leaning towards using a cheap breakout board for reusability and my carrier pcb will have more complex things. Simply so that I can use it in other cases as well! 
- Add 5v to 3.3v on Pico Board Not on motor Board!

Day 3:
Designed 70-80 % of schematic, gonna recheck the tb6612fbg pinout
and finish it today
Fixed!
![image](https://cdn.hackclub.com/01a1f27e-346b-7fc5-b18f-3e4efac255b2/paste-1795069719915.png)


FOOTPRINTS:-
- Solder pads tht for motors (can also then be replaced by those headers)
- cant do tantalum capacitors
- https://robu.in/product/47-uf-25v-surface-mount-electrolytic-capacitor-pack-of-20/
- Trying to learn how to draw footprints and get the dimensions right
- The board i will use is legit a square ! 810mils x 810mils
- Centre to centre gap is 601.6mils
- 100mils pin to pin so 2.54mm as expected
- Board doesnt feel square actually
- ![image](https://cdn.hackclub.com/01a1f2b8-7a25-7a41-ae89-c63c2755960a/paste-1795073539388.png)
- ts aint a square
- General consensus around 18mm
- Bye for now

![image](https://cdn.hackclub.com/01a1f2eb-eae3-74b4-a5ae-78fa804cedec/paste-1795076909680.png)

![image](https://cdn.hackclub.com/01a1f2ee-9f21-7da9-af5b-41c7cf3c15eb/paste-1795077087830.png)


#### DAY 3
- https://robu.in/product/2-54mm-1x40-pin-male-single-row-straight-short-header-strip-pack-of-3/
- https://robu.in/product/kf301-2-pin-5-08mm-pitch-plug-in-screw-terminal-block-connector-pack-of-5/
- encoder output will be 3.3v so no need for logic level shifting
- ![
](https://cdn.hackclub.com/01a1f80c-a955-7c97-92ad-d0cc1d9cccce/paste-1795162943121.png)
- https://robu.in/product-category/film-resistors/?filters=%7B%22case-package%22%3A%5B66341%5D%2C%22resistance-ohm%22%3A%5B127096%2C127097%2C127092%5D%7D&page=1
- https://robu.in/product/5mm-red-surface-mount-led-pack-of-50/ RED LED POLARITY
- https://robu.in/product/680-ohm-1-4w-1206-surface-mount-chip-resistor-pack-of-100/
- https://robu.in/product/362-5mm-tactile-push-button-switch-20pcs/
- https://robu.in/product/b3u-1000p-omron-2-5mm-1-6mm-round-button-50ma-vertical-welding-3mm-spst-1-53n-12v-smd2-5x3mm-tactile-switches-rohs/
- ![image](https://cdn.hackclub.com/01a1f82a-5646-7af1-a6f7-07eef068b2c0/paste-1795164887928.png)


#### Day 5
> skipped Day 4
- ![](https://cdn.hackclub.com/01a202dd-6a69-710f-af59-914478c0f3ff/paste-1795344393998.png)
- https://robu.in/product/irf5305strlpbf-infineon-55v-31a-60m%cf%8910v16a-4v-1-p-channel-to-263-2-mosfets-rohs/
- https://dfimg.dfrobot.com/wiki/17474/DRI0044_tb6612-dual-dc-motor-driver-module_schematics_v1.0.pdf

#### Day 6
- Gonna get into a flow today
- changing to an IC system
- https://robu.in/product/sn74lvc2g14dbvrg4-texas-instruments-logic-ic-inverter-dual-1-inputs-6-pins-sot-23/
- [x] PWM check  
- https://robu.in/product/0805-surface-mount-led-green-50-pcs/
- https://robu.in/product/yageo-2-2k-ohm-1-4w-0805-surface-mount-resistor-pack-of-50/
- https://www.lcsc.com/product-detail/C7500481.html?s_z=n_q_resettable%2520PTC%2520fuse%25201206%25203A%252024V

- ![](https://cdn.hackclub.com/01a209ae-04e2-7e78-b0f9-4ba3521fdf0e/paste-1795458729469.png)
- https://robu.in/product/1n4007-1w-diode-pack-of-30/



### PCB MAKING FOR THIS
- Discovered that the little U box marks the cathode (-ve) in Kicad !
![image](https://cdn.hackclub.com/01a216fa-136c-7c0b-a700-64426b56413d/paste-1795681817883.png)
- Really wanted to delay adding the buttons (ik i am legit too lazy but will start it 
Actually was afraid cause this was a major appeal of this driver but no can do
)
- Added mounting holes!
- Rounded the corners!
- Its routing time
- Quick status check
- ![image](https://cdn.hackclub.com/01a21c68-0eca-7b1d-9ebe-374a466b5e0d/paste-1795772912515.png)
- ![image](https://cdn.hackclub.com/01a21c68-795e-7485-adf5-2dcb43a1216e/paste-1795772939836.png)
- On Google's advice starting with the important caps, is actually logical cause their paths need to be direct
- ![image](https://cdn.hackclub.com/01a21e0e-713c-74e2-ad57-774289c39bdc/paste-1795800593442.png)
- https://onlyscrews.in/products/m2-5-x-20mm-phillips-pan-head-ss-304-screw-dia-2-5mm-length-16mm
- May need spacers is actually a good solution
- A copper pour may not actually work for VCC as will need vias so better to not use
- Routed VCC with no errors!!
- ROUTING DONE!!!
- ![image](https://cdn.hackclub.com/01a23729-d3c7-717e-bff8-18fa603f3503/paste-1796221817893.png)
- ![image](https://cdn.hackclub.com/01a2372a-8316-74b9-a959-72b141569d24/paste-1796221864392.png)
- ![image](https://cdn.hackclub.com/01a2372c-0694-757e-95f3-7f60925e2d72/paste-1796221963677.png)
- ![image](https://cdn.hackclub.com/01a2372d-6998-7b34-bd79-3313a960d2bb/paste-1796222054697.png)
- Need to add test points + Artwork
- getting pcb around 10-15 dollars


#### Final day (I hope)
- ![image](https://cdn.hackclub.com/01a2408f-9ec4-7333-bb4f-72e168c7d0df/paste-1796379486119.png)
- Added Test Points!
- Now Time for some B Silk and art!
- Kicad is crashing a lot a lot
- ![image](https://cdn.hackclub.com/01a2419d-5822-728b-afcc-85e00eee2dea/paste-1796397163223.png)
- These random lines appearing out of nowhere
- I'll try restoring backup
- Worked !!
- ![image](https://cdn.hackclub.com/01a241df-775c-795b-bd5e-5c2f1a90cb65/paste-1796401496170.png)
- ![image](https://cdn.hackclub.com/01a241df-c1fd-7722-b97c-b2060fda5def/paste-1796401516251.png)


## MCU Module!! 
> This is the most anticipated board!! I intend to add a lot of nifty features, QOL things and make it actually usable. Upon seeing this page/ file it looks a little scattered but works for me and I'll keep it as is moving ahead. (Maybe format a little Better)

### Details / Planned Features:
 - The Main Core will be the RP2040 which will handle the main logic including GPIO, motor movements encoders etc.
 - Will either use a castellated esp32 xiao board or attach with headers, Its already very small and there's no need to reinvent the wheel over here 
 
 ![image](https://cdn.hackclub.com/01a24c1d-a37c-7cf2-9d36-a5ca29eca673/paste-1796573338828.png)
 - This board will allow for much needed wifi and bluetooth (BLE). Will use an esp32 C3 cause dont need much processing power
 - The Pico board which I'll design probably wont make 2 board like a carrier board and a seperate castellated board cause that'll limit the design severely 
 - Pico Board will have Usb C
 - Will take heavy inspiration from https://github.com/hackclub/orpheus-pico (Orpheus Pico)
 - Yeah A reset button, boot select as well
 - PicoProbe?
 - Some Leds (theres not much you can do with an already great board)
 - More Flash Memory
 - Dedicated extra headers pins for adding compatibility to more components + not yet thought of 
 - Will add dedicated power lines
 - Inbuilt I2C and voltage regulators (Some components work at 5v and the pico works at 3.3v so cross compatibilty)
 - Gyroscope via headers
 - I2C and SPI Connectors Extra!
 - Ability to switch to battery to USB in an instant!
 - Decoupling Caps Duh
 - Compatibilty to Motor Board extremely easily
 - Plan to make board quite small but packed!
 - USB C Switch like instead of me fumbling with ultiple cables can switch between pico and xiao with a simple slide switch
 - Maybe an Inbuilt OLED Screen (Tiny) Maybe with headers so as to reduce space needed
 - Set of additional buttons easily available and usable if needed in future
 - Future changes will be done once I have started the PCB design!


#### BIG!!! Update
- So I do robotics competitions as well (and this was why I had to take a break from pcb designing and it was why I even wanted to make a pcb)
- So had a better result this time (came 3rd)
- But the important thing is that 1st position holders had a really good car and had a custom pcb!! which they made on their own!
- They ordered pcb from pcbpower
- Used drop in tb6612fng 
- did not use encoders to simplify complexity
- directly used esp32 devboard with headers
- Like is a good idea as it simplified wiring a lot
- Is slightly basic cause no other features
- But can take review help and inspo
- Can also become a drop in micro module
- Like my earlier module was slightly bigger, and had unnecessary features
- This can be all in one pcb board with everything routed!
- or a non encoder based n20 module for 4 motors
- the current board design is only for 2 motors and designing for 4 motors will cause so many routing headaches
- So the best plan is in such a module to directly make connect the ain, pwm etc wires togethor.
- And the I2c Multiplexer doesnt work reliably like the ones on the market are very unreliable and was confirmed with other teams

### Back on the PCB
- will decide layer count and assembly later right now its pcb time! (starting with schem and a bit resource research)
- Resources:
  - https://github.com/KaiPereira/build-a-devboard
  - https://github.com/hackclub/orpheus-pico
  - https://pip-assets.raspberrypi.com/categories/814-rp2040/documents/RP-008279-DS-2-hardware-design-with-rp2040.pdf
- OKAY AN IDEA-> instead of a 2040 use a 2350 (I want more pain & and a 2040 is very common but 2350 is still unique)
- Price is also very similar!
- If I find resources I will jump?
- Yes Most of them can be used as IS!!
- **⭐https://pip-assets.raspberrypi.com/categories/1214-rp2350/documents/RP-008280-DS-2-hardware-design-with-rp2350.pdf**
- Most Important RESOURCE!!!!
- Getting started on schem and docs
- VERY Less info on this board
- Implementation guide is very vague 😭(maybe skill issue from my end??)
- I will log all the pins and functions of each!!
- Am I better off with 2040?
- SO:
  - Will use External Flash
  - IOVDD is 3.3v
  - DVDD is 1.1v
  - ![image](https://cdn.hackclub.com/01a2705c-a99a-7f26-be08-5f8a25e6042f/paste-1797181451544.png)
  - Structure for inductor based voltage step down
  - Kicad has made many subcomponentes passive like hidden from main view
  - For routing use Raspberry Pi's official design to save headache
  - added decoupling caps
  - only 7 caps needed not 8!
  - Usb C as expected - Use 5.1k resistors on cc
  - ![image](https://cdn.hackclub.com/01a278c2-a7cd-74d1-a387-83f0cde5478f/paste-1797322353190.png)
  - This is a more efficient USB C circuit
  - Directly taken from Pico 2 it uses a more efficient buck boost converter rather than an ldo
  - we pull enable to high and ps (power saving mode to low)
  - ![image](https://cdn.hackclub.com/01a278c3-db79-79f5-9c7b-b30eedc8ebc3/paste-1797322432595.png)
  - From Pi foundation
  - We can use more powerful caps if needed but right now using 10u
  - So the crystall Oscillator need ~10pf to work as per datasheet, we use 2 15pf caps which add up to 7.5pf in series (for caps it works oppposite as that to resistors) and we take about 3 pf for parasitic capacitance
  - Pull Up resistor as sometimes during boot it can unreliably not pull flash to high
  - Am I dumb??? I asked ai for help in a schem and noticed later I just had to replicated the implementation guide 
  - NOW ON NO AI!!
  - ![image](https://cdn.hackclub.com/01a278fe-a9ed-7ce7-b60d-9133f92710e9/paste-1797326284917.png)
  - added psram, Run Button and debug connector!