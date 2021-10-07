### drawFunction
The drawFunction is the code that tells genartlayers how to draw your art. Code in genartlayers is written in javascript, but there are many simplifications and included functions provided to you in genartlayers which are discussed below.

Poke around in the examples a bit to see how things get drawn. There's a lot of code in there, but everything comes down to drawing simple shapes including rectangles, circles, and paths. 

Generally speaking, you should declare local variables using var as follows. This will keep these variables exclusive to the layer they are on.

```javascript
var hue = 50;
var height = 0.3;
var dog = 1;
```
You can declare global variables as well and use those across layers, but things can get potentially confusing if you declare global variables unintentionally.
```javascript
hue = 50;
height = 0.3;
dog = 1;
```
Some cool stuff can be done with global declarations, but if you're not trying to do something special, use local declaration. Otherwise, values for variables intended for a specific layer like "hue" or "length" can take on global values. That gets really confusing, trust me...

## Basic shape functions:
Below are the current set of basic shape functions in genartlayers. 

~*Note that the units for location  (x,y) and dimensions  (width, height, radius) are normalized to the artBoard dimensions. For example, x=0.5, y=0.5 will place a shape in the middle of the artBoard.*

~*fillMode is a value 0 (for fill) or 1 (for stroke)*

~*Ranges for color values are as follows...*

*__Hue__: 0-359*

*__Saturation__: 0-100*

*__Lightness__: 0-100*

*__Alpha__: 0-255*

### Rectangle
```javascript
drawRect(x, y, width, height, lineWidth, hue, saturation, lightness, alpha, fillMode)
```
### Circle
```javascript
drawCircle(x, y, radius, lineWidth, hue, saturation, lightness, alpha, fillMode)
```
### Ellipse
```javascript
drawEllipse(x, y, radX, radY, rotation, lineWidth, hue, sat, lit, alpha, fillMode)
```
rotation is in radians.
### Path
```javascript
drawPath(path, lineWidth, hue, saturation, lightness, alpha, fillMode, close)
```
close is a 0 or 1 value, 1 being close and 0 being do not close.

path is of the form [ [x1,y1], [x2,y2], ... , [xN,yN] ]
### Arc
```javascript
drawArc(x, y, radX, radY, rotation, startAngle, endAngle, lineWidth, hue, sat, lit, alpha, fillMode) 
```
startAngle and endAngle are in radians.
### Text
```javascript
drawText(text, x, y, fontSize, hue, sat, lit)
```
fontSize is in normalized units.
```javascript
drawTextPix(text, x, y, fontSizePix, hue, sat, lit)
```
fontSize is in pixels (px).

