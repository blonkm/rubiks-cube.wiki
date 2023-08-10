## What is GLube?
GLube is an animated WebGL Rubik's cube.
![GLube](https://cloud.githubusercontent.com/assets/9397116/7780132/38388128-00a9-11e5-92d8-16092250905f.PNG)

## Why was it created?
GLube was made to replace java applets, because modern browsers are phasing out java.

## Who made it?
My name is Michiel van der Blonk. I have used an initial 3D demo by Tiffany Wang and have made it into an embeddable, configurable object.

## Is it free?
Absolutely. Free as in speech and in beer.

## How do I use it?
First, download a copy of the latest version. Unzip to a local server, a directory or upload it to your favorite hosting provider. You can use PHP support (index.php), or use the plain HTML versions (example.html).

There are several parameters, namely:

### alg
An algorithm to perform after the cube is shown. 
Possible moves are R,L,B,F,U,D,M,E,S,r,l,b,f,u,d,x,y,z. 
Inverse moves are done using either ' or -, e.g. R', D-. 
Double moves are done using 2, e.g. R2, M2.

### initscript
An algorithm to be performed before showing the cube. Note that it is performed before the initial alg parameter. This way you can use it e.g. to rotate the cube using z2 without having to show it in the algorithm on screen.

### type 
Either *solver* or *generator*. Solver shows the cube before the algorithm if performed and ends in a solved cube. Generator shows a solved cube and puts the algorithm in the input box, so it can be performed. Please note that 'solver' is unable to actually solve a scrambled cube. The naming convention is taken from RubikPlayer.
Note: for Wordpress plugin: scripttype, since Type is used for the type of applet

### stickers
An configuration of 54 stickers or less, or a shortcut code for a typical configuration, like OLL, PLL or F2L.

The default order of RubikPlayer faces is F, R, D, B, L, U.
The cube is always shown with yellow on top.
The standard scheme used is: rrrrrrrrrgggggggggwwwwwwwwwooooooooobbbbbbbbbyyyyyyyyy

You can use 8 color codes on the cube:
- r: red
- o: orange
- b: blue
- g: green
- y: yellow
- w: white
- k: black
- x: grey
The grey looks better than the black, IMHO.

If you use any other character, it defaults to grey. If you use less than 54 characters, the ones remaining default to grey.

### scramble-length
The scramble-length parameter defines the default number of moves to be performed on clicking the scramble button. The html contains an input field that can also be set, but which is hidden by CSS styling. 

### playable
The playable parameter is a boolean (true or false) value that, when set to false, disables the layer rotations by the website visitor. The visitor can still drag the whole cube around to look at it. Note that the algorithm input and play button are still visible, and should be hidden from view if you wish to disable playing altogether.
 
## Configuration
There are 2 ways to configure the cube:

### 1. Using url (PHP)
Example: index.php?stickers=F2L&alg=R'&type=solver would show a cube with only the first two layers in color, and the last layer in grey.
Note that these parameters are defaults. If you have more than one cube on the page, you can override the defaults by using e.g. alg1=...&stickers1=...&alg2=...&stickers2=...
The numbers are given in the order of the cubes in html.

### 2. Using HTML
In an html page you can use data attributes.

```html
E.g. <div class="glube"><canvas data-stickers="F2L" data-alg="R">...</div>
```
Please note the canvas *needs* to be embedded in an element with class="glube". Also note scramble-length is not a data attribute. Instead it is set in the input field named scramble-length.

## Special Thanks
I would like to give homage to the following persons, on whose shoulders I stand, for their great work:
- Tiffany Wang <https://github.com/tinnywang>, creator of the original software GLube was forked off
- Werner Randelshofer, creator of [RubikPlayer](http://www.randelshofer.ch/cubetwister/doc/guide/cubeplayer/cubeplayer_applettag.html) and [CubeTwister](http://www.randelshofer.ch/cubetwister/) 
- Josef Jelinek, creator of [AnimCube](http://software.rubikscube.info/AnimCube/), the applet with more options than you can count
- Lars Petrus <https://github.com/larspetrus>, creator of RoofPig, a WebGL player with many options (and of course, the [Petrus method](http://lar5.com))
- Lucas Garron <http://github.com/lgarron>, creator of Twisty.js, alg.js and alg.garron.js
- Tadeás Miler (this guy does not belong to this list) <http://github.com/BCube2> - for being a hard working beta tester. See his site at http://hlavolam.maweb.eu/