# COS452 Capstone

## Proposal
This project is a simple octahedron shape intended to appear as a semi-opaque crystal that the user can further manipulate by color, shininess, opacity, and other options. The primary technique I used from the course is implementing uniforms to facilitate the on-demand changes to the graphic. The lighting is Blinn-Phong specular to allow a shiny reflection. To implment lighting, face normals are calculated per triangle. The transparency effect is implemented using alpha blending, and transparent objects are rendered back-to-front using back-face culling to control draw order. Finally, some basic CSS from outside the course was used to make the control panel.

## Controls
* Click and drag sliders to adjust the object's properties
* Toggle auto-spin checkbox to halt or resume rotation.
* Click and drag on the canvas to rotate the object.
* Refresh the page to reset to the default "crystal" setting.

## Improvements
The main improvement I would implement would be more robust mouse controls for moving the object. I feel the current controls are simple but somewhat awkward, and don't feel like really manipulating the object in a realistic way. 
Another improvement would be to implement more control over the lighting, mainly the direction of the lighting. As it is currently, the direction is fixed. This allows for easy testing of changes, but more user control would match the project better.
Finally, the control panel formatting is a very basic CSS flexbox, and I would make it much prettier if I had the time. 

### Sources
* [Calculating Surface Normals](https://wikis.khronos.org/opengl/Calculating_a_Surface_Normal)
* [Back-to-front sorting](https://opengl.org/archives/resources/code/samples/sig99/advanced99/notes/node204.html)
* [Sliders](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/input/range)
* [Flexbox/CSS](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)



