# Basics
_Most of this section is taken from the Inkscape website's tutorial page_ [https://inkscape.org/doc/tutorials/basic/tutorial-basic.html](https://inkscape.org/doc/tutorials/basic/tutorial-basic.html)
_I'm putting it all here so everything is in one place_
***
### Panning canvas
* [ctrl]+[arrow]-->pan using keyboard
* use mouse-wheel to pan vertically & hold [shift] to pan horizontally
* scroll-bars (use [ctrl]+[b] to hide/show)  
### Zooming in/out
* [-] or [+] key
* [ctrl]+ mouse wheel
### Creating & managing docs
* [ctrl]+[n]:new doc
* [ctrl]+[alt]+[n]:new from template (may be useful to create our own template in future)
* [ctrl]+[o]:open
* [ctrl]+[s]:save
* [ctrl]+[tab]:switch docs
> Inkscape uses the SVG (Scalable Vector Graphics) format for its files. SVG is an open standard widely supported by graphic software. SVG files are based on XML and can be edited with any text or XML editor (apart from Inkscape, that is). Besides SVG, Inkscape can import and export several other formats (EPS, PNG).
### Creating shapes
* There is a toolbar on the left that allows for selection of shapes to click-&-drag on canvas
* Many of the shapes cave keyboard shortcuts ([f4] for square)
* [ctrl]+[z]:undo
* [shift]+[ctrl]+[z}:redo
### Move/scale/rotate
* [f1] or [space]: switch to selector mode
* click object to select, will see 8 arrows shaped handles that can be used to manipulate object
* Move the object by dragging it. (Press [ctrl to restrict movement to horizontal and vertical.)
* Scale the object by dragging any handle. (Press [ctrl] to preserve the original height/width ratio.)
* Clicking object again will change the handles and allow you to:
* Rotate the object by dragging corner handles. (Press [ctrl] to restrict rotation to 15 degree steps. Drag the cross mark to position the center of rotation.)
* Skew (shear) the object by dragging non-corner handles. (Press [ctrl] to restrict skewing to 15 degree steps.)
* While in Selector, you can also use the numeric entry fields in the Controls bar (above the canvas) to set exact values for coordinates (X and Y) and size (W and H) of the selection.
### Transforming by key
> You can use the keyboard to move ([arrow] keys), scale ([<] and [>] keys), and rotate ([ and ] keys) objects. Default moves and scales are by 2 px; with [shift], you move by 10 times that.[ctrl] + [>] and [ctrl] + [<] scale up or down to 200% or 50% of the original, respectively. Default rotates are by 15 degrees; with [ctrl], you rotate by 90 degrees.

> However, perhaps the most useful are pixel-size transformations, invoked by using [alt]
with the transform keys. For example, [alt] + [arrows] will move the selection by 1 pixel at the current zoom (i.e. by 1 screen pixel, not to be confused with the px unit which is an SVG length unit independent of zoom). This means that if you zoom in, one [alt] + [arrow] will result in a smaller absolute movement which will still look like one-pixel nudge on your screen. It is thus possible to position objects with arbitrary precision simply by zooming in or out as needed.

> Similarly, [alt] + [>] and [alt] + [<] scale selection so that its visible size changes by one screen pixel, and [alt] + [ and [alt] + ] rotate it so that its farthest-from-center point moves by one screen pixel.

Rather than continue to copy all of this information, I'm going to post links to the various tutorial pages on the website, they explain things much better than I can and they're pretty easy to work through. If you guys want me to put all the information in one place I'm happy to do so.
[https://inkscape.org/learn/](https://inkscape.org/learn/)
The first three tutorials in particular are a great introduction to the software, while the one on bitmaps will be important for the project. 
***
# Important for project!
***
If you select an object and hit [shift]+[ctrl]+[o] you will bring up object properties. In there it is possible to give items unique id's and labels. I believe this is how we will be able interact with objects in the game.

[shift]+[alt]+[B] opens a bitmap menu that lets you upload pictures and create bitmaps based on those images.

It is possible to create layers in inkscape. It is likely that in the future this feature will be sufficient for creating things like bridges, tunnels, etc. 

I will show you guys these features in class, will have to figure out how to integrate with rest of project. 