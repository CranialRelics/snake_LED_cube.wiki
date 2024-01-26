
I've got a lot of the major components together for the base cube. In this post, I'll show the steps I took to get here:


<div class=iframe-container> <iframe width="427" height="240" src="https://www.youtube.com/embed/ZFtqBFPd7Gs" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe> </div>

One day I saw this [https://twitter.com/zzaurak/status/949810395623186432](https://twitter.com/zzaurak/status/949810395623186432). Obviously this is super cool and I had to have one for myself. I had wanted to build an LED cube for a while, but never really started the project. Then one day I saw another LED Cube build and I knew how I could make an LED Cube that was uniquely my own. I saw this post [https://hackaday.com/2019/11/04/ambitious-led-cube-provides-endless-video-game-scrolling-plays-castlevania/](https://hackaday.com/2019/11/04/ambitious-led-cube-provides-endless-video-game-scrolling-plays-castlevania/) and figured I could make my own game on the LED cube. I have a history of making snake game projects and I knew I wanted to make a new game for the LED Cube.



### Build Process

  I started by searching the interwebs for good resources I could leverage. It's much easier to stand on the shoulders of giants. One of the best resources I found is here:

-   [https://github.com/AHappyTeddy/LED-Cube-Build-Files](https://github.com/AHappyTeddy/LED-Cube-Build-Files)



What next? I decided I needed the hardware that was described on AHappyTeddy's Github.

[[/images/IMG_20191120_220735.jpg]]
Initial test of the panels

I looked into CNC'ing some of the parts but between the really expensive quotes and the fact that I was getting nowhere fast, I decided to 3D print everything. I could always upgrade things earlier. One resource I used was the local library. They have a few 3D printers and were plenty happy to print stuff for me as a paying customer. The prices weren't too bad but I had trouble with how well the library staff could use the slicer. They were printing rafts that were likely approaching 1/3 the weight of the whole part. Not only that, but the raft was extremely difficult to detach, even with metal and plastic spatulas and putty knifes to pull things apart. I eventually got the faces apart and it looked like this.

[[/images/IMG_20191120_220729.jpg]]
First test of the 3D printed parts

[[/images/IMG_20191120_220754-2.jpg]]
Working through all the panels

 The 3D printed frame looked pretty good so onto more assembly. Next I looked at wiring up and testing the power system. I used buck converts based on LM2596. I also used a PDB XT60 Matek Power Distribution Board to interface the LiPo to the rest of the cube. LiPo is probably not the best choice here, and the original design had a 3D printed case for 61850 cells. I decided LiPo's because it was easier to get the energy density up. In hindsight this was not the best move since the geometry of the LiPo meant that I wasted space in the cube.

[[/images/IMG_20191108_213417.jpg]]
Testing the PSs

[[/images/IMG_20191109_145149.jpg]]
Drone LiPo distribution board testing

Here I'm testing powering the panels from the newly soldered power system.

[[/images/IMG_20191109_151849.jpg]]

Around this time, I noticed that there was some irregularity with the 3D printed panel frames. I believe when I was removing the rafts on the print I took off too many layers and some of the frames were physically thinner. This was all I needed to get my own 3D printer and have fun printing stuff myself.

[[/images/IMG_20191202_212038.jpg]]
First print off personal 3D printer, Black Frame

[[/images/IMG_20191202_212027.jpg]]
Mixture of library and my parts

[[/images/IMG_20191202_224016.jpg]]

[[/images/IMG_20191203_202124.jpg]]
Working through soldering up the PSs

Here I'm doing a fit check on the mounting of everything. The electrolytic capacitors I got were physically too big. I ended up dremeling some material out and rotating it 90 degrees to get things to fit nicely.

[[/images/IMG_20191203_203436.jpg]]
Fit Check

[[/images/IMG_20191203_203443.jpg]]
Dremeled piece without parts

[[/images/IMG_20191203_210637.jpg]]
Mostly together

[[/images/IMG_20191203_211022.jpg]]

[[/images/IMG_20191203_211418.jpg]]

[[/images/IMG_20191204_210439.jpg]]
Fit check with new frame and everything together

[[/images/IMG_20191204_211421.jpg]]
Assembly!

[[/images/IMG_20191204_213522.jpg]]
Picture of me tuning regulators

[[/images/IMG_20191204_213713.jpg]]
Prepping RGB Matrix Driver for Pi

[[/images/IMG_20191204_213914.jpg]]

[[/images/IMG_20191204_214014.jpg]]

At this point the Raspberry Pi is inside. I got excited here because you could really see what this would look like. I spent some time playing with the wires and how everything would fit together. As you can see from the below picture the cube is now running off the LiPo.

[[/images/IMG_20191204_224222.jpg]]

[[/images/IMG_20191204_224225.jpg]]

[[/images/IMG_20191204_224254.jpg]]
First test with self-sufficient cube

[[/images/IMG_20191205_091509.jpg]]
Assembling the lid hinge

It's kind of a spaghetti mess in here at this point, but this allows me to take everything apart and remain connected. Each panel has at least 7-8 inches of power line to wrap up in there. There's also not a lot of room for my hands to work inside the cube while it's mostly assembled so I found myself reassembling the cube a few times as things came together.

[[/images/IMG_20191205_091513.jpg]]

I was essentially done assembling the cube when I noticed one of the panels malfunctioning. There were ~8 rows of pixels on the panels that would erratically work. I assumed I had knocked a cap off or had scratched a trace. After taking the panel out I did notices that the part wasn't a perfect fit for this panel. As you can see from the below picture, the plastic is resting on some of the resistors/capacitors. I thought this was the issue so I tried taking it off and rotating the panel to try and get an orientation where this wasn't happening. This ended up not really being possible. Every orientation had some component underfoot.

[[/images/IMG_20191208_121750.jpg]]
[[/images/IMG_20191208_121753.jpg]]
Malfunctioning Panel

After taking off the frame to try different orientations, I noticed an issue. I had screwed one of the screws too tight and had broken through the solder mask. I tried a few things to fix this, but this was mostly broken, so I ordered a new panel.

[[/images/IMG_20191208_123032.jpg]]

[[/images/IMG_20191208_125322.jpg]]

Here is me adding in an A2D converter that would allow me to be able to monitor the LiPo Battery Voltage from the Pi. I could then initiate a shutdown if the battery fell below a certain threshold. This is important because these converters are ignorant of their power supply. They don't care that LiPo's need to stop discharging below a certain voltage. 

I liked this page for brushing up on LiPo requirements: 
[https://rogershobbycenter.com/lipoguide](https://rogershobbycenter.com/lipoguide)

[[/images/IMG_20191208_141025.jpg]]
[[/images/IMG_20191208_143013.jpg]]
[[/images/IMG_20191208_143021.jpg]]
[[/images/IMG_20191208_200945.jpg]]

In the next blog post, I'll show the fully assembled cube, what additional components I added, and adding new software to the cube.