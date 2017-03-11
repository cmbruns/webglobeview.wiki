###  circa 1980 - Apple II version
I first became fascinated with computational cartography when I read in article in BYTE magazine as a teenager. Back in those days, computer articles in magazines would often include a printout of the full source code. I manually typed in the code to generate maps of the earth, but never succeeded in fully debugging it. The code was in BASIC, and used the "high resolution" graphics screen of the Apple.

### 1984 - PDP 11/785 version
In college I succeeded in writing my first truly functional cartography application as part of the laboratory portion of my introductory physics course. The code was in PASCAL, and the output display device was a green-screen Tektronix vector display. In those days these screens had a much higher effective resolution than any raster device. I believe that its resolution rivals that of contemporary (1997) high resolution monitors. The display could be printed onto thermal paper, using a printer that was particularly designed for the display.

I generated map data by tracing maps from atlases onto acetate sheets. I then pasted the sheet onto my computer screen, and used the (rare in those days) movable pointer to enter the data. The final result was nice perspective views of the earth's surface. The perspective projection permits views from varying heights above the earth's surface to be generated. (The UNIX globeview only permits orthographic projection at this time). The PDP 11/785 version required about 5 minutes to render a single image.

At that time I had had no substantial training in matrix algebra, so I did not use any matrix operations to simplify the transformations necessary to draw the maps. Essentially I used the algebra, geometry, and trigonometry I had learned in high school, generating explicit expressions for each of the spatial coordinate calculations. A fellow student who was working on a similar project was impressed with my results and asked for my help with some of his computations. He had his work written out in standard matrix notation, but I was unable to help him because I could not understand matrix algebra at that time.

<a href="https://camo.githubusercontent.com/8b46f058de61d0c495b4a468678a1b383b6e0db9/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f7064706776312e6a7067">
<img src="https://camo.githubusercontent.com/8b46f058de61d0c495b4a468678a1b383b6e0db9/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f7064706776312e6a7067" alt="pdpgv1" height="100px">
<a href="https://camo.githubusercontent.com/ba034c2098f3ae7034b9fb79c21d2bfaa08ae106/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f7064706776322e6a7067">
<img src="https://camo.githubusercontent.com/ba034c2098f3ae7034b9fb79c21d2bfaa08ae106/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f7064706776322e6a7067" alt="pdpgv2" height="100px">
<a href="https://camo.githubusercontent.com/4852c7e93113e9d030a9621ce2d807edc4389f81/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f7064706776332e6a7067">
<img src="https://camo.githubusercontent.com/4852c7e93113e9d030a9621ce2d807edc4389f81/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f7064706776332e6a7067" alt="pdpgv3" height="100px">
<a href="https://camo.githubusercontent.com/f3721a140decad6f3c15011ae828ebdffc518e9f/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f7064706776342e6a7067">
<img src="https://camo.githubusercontent.com/f3721a140decad6f3c15011ae828ebdffc518e9f/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f7064706776342e6a7067" alt="pdpgv4" height="100px">
<a href="https://camo.githubusercontent.com/c96c35fe67bd5a289005259e3a13557eb09a89fe/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f7064706776352e6a7067">
<img src="https://camo.githubusercontent.com/c96c35fe67bd5a289005259e3a13557eb09a89fe/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f7064706776352e6a7067" alt="pdpgv5" height="100px">
<a href="https://camo.githubusercontent.com/e33021214556c2e8cf7d2055845bbd5157959c4f/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f7064706776362e6a7067">
<img src="https://camo.githubusercontent.com/e33021214556c2e8cf7d2055845bbd5157959c4f/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f7064706776362e6a7067" alt="pdpgv6" height="100px">
<a href="https://camo.githubusercontent.com/85b5d5cc8298eb3307623c81187391ac791aaa57/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f7064706776372e6a7067">
<img src="https://camo.githubusercontent.com/85b5d5cc8298eb3307623c81187391ac791aaa57/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f7064706776372e6a7067" alt="pdpgv7" height="100px">
<a href="https://camo.githubusercontent.com/5ca1523cd286d16b56087a8793cbc652e3b6bf64/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f7064706776382e6a7067">
<img src="https://camo.githubusercontent.com/5ca1523cd286d16b56087a8793cbc652e3b6bf64/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f7064706776382e6a7067" alt="pdpgv8" height="100px">

These images are scanned from old, yellowed thermal prints.

### 1987 - Amiga version
In 1987 I collaborated with Paul Ostrowski in writing a series of computer graphics applications. Among these was yet another cartography program. Paul and I greatly reinforced one another's programming skills, and we spent weeks picking over the code, making minor improvements. That's the way programming was done back in those days. The raster display of the Amiga was of high enough resolution to make nice images of the earth's surface. We even made a stereoscopic version, which would display 3D images of the earth using anaglyph (red/blue) stereo glasses. The program was written in AmigaBasic. An image of the earth's surface was rendered in about 15 seconds.

### 1997 - UNIX/X11 version
In order to teach myself the Motif windowing interface, I wrote another cartography program for UNIX/X11. I took a formal course in computer graphics in graduate school, and have had substantial exposure to matrix algebra in the meantime. Therefore I had a much easier time with the mathematical parts of the programming than I had had before. The result is GLOBEVIEW, which is written in C, and runs on many platforms including Solaris, IRIX, and Linux. Modern computers are now fast enough that the images be manipulated in real time. Simple images of the earth can be rendered in about 250 milliseconds on my PC, and in about 100 milliseconds on a fast SGI workstation. A simplified animation mode is available which works fast enough (<< 200 ms) on every platform that I have tried.

Start by setting the GLOBEDATA environment variable to the location of the "ciamaps" directory containing the geographical information. Then invoke the program by typing "globeview".

Use the main (left) mouse button to rotate the earth. Use the menu (right) button to zoom in and out. Use the middle button to rotate about the Z-axis (unless the "North Always up" option is selected). Open new geographical data files using the File/Open menu option. Select which data are being displayed by selecting the View/Map Files menu option.

<a href="https://camo.githubusercontent.com/c8d3d6b1661dfa7c9639ddc5afe8eb56d7a34d90/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f6776312e676966">
<img src="https://camo.githubusercontent.com/c8d3d6b1661dfa7c9639ddc5afe8eb56d7a34d90/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f6776312e676966" alt="gv1" height="100px">
<a href="https://camo.githubusercontent.com/aaa8764383a010588f87b450e5a2563439271f6e/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f6776322e676966">
<img src="https://camo.githubusercontent.com/aaa8764383a010588f87b450e5a2563439271f6e/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f6776322e676966" alt="gv2" height="100px">
<a href="https://camo.githubusercontent.com/89b28538b192373f21d5d3356706f4f23a0d5f4c/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f6776355f3530302e676966">
<img src="https://camo.githubusercontent.com/89b28538b192373f21d5d3356706f4f23a0d5f4c/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f6776355f3530302e676966" alt="gv5_500" height="100px">
<a href="https://camo.githubusercontent.com/246462b338843adf51baaee85dc803599f6505de/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f6776332e676966">
<img src="https://camo.githubusercontent.com/246462b338843adf51baaee85dc803599f6505de/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f6776332e676966" alt="gv3" height="100px">

### 2000 - Java version
<img src="https://camo.githubusercontent.com/917fa92fade1c7f368a11cd739fd04317b005915/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f6f7274686f67726170686963312e6a7067" alt="Java" height="100px">
