# COS452 Capstone

[Capstone](https://ethcphillips.github.io/cos452-ethanphillips/capstone/capstone.html)

[Video walkthrough](https://youtu.be/V1W-cN3F1hE?si=jb01IHvKIuWCEu0t)

## Proposal
This project is a simple octahedron designed to appear as a semi-opaque "crystal" that the user can further manipulate by color, shininess, opacity, and other settings. The primary technique I used from the course is uniforms to allow the user to change the object's appearance in real time. The lighting is Blinn-Phong specular shading to allow a shiny reflection. To implment lighting, face normals are calculated for each triangle. The transparency effect is achieveed using alpha blending, and triabgles are rendered back-to-front using back-face culling to control draw order. Finally, some basic CSS from outside the course was used to make the control panel.

## Controls
* Click and drag the sliders to adjust the object's properties.
* Toggle the auto-spin checkbox to pause or resume rotation.
* Click and drag on the canvas to manually rotate the object.
* Refresh the page to reset the object to the default "crystal" setting.

## Potential Improvements
* More complex geometry.
* Object textures and the option to toggle textures off and on.
* More robust mouse movement for rotating the object.
* User control of lighting direction, attenuation, and other lighting properties.
* Improvements to control panel style and organization, such as separate subsections for light, color, etc.

### Sources
* [Calculating Surface Normals](https://wikis.khronos.org/opengl/Calculating_a_Surface_Normal)
* [Back-to-front sorting](https://opengl.org/archives/resources/code/samples/sig99/advanced99/notes/node204.html)
* [Sliders](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/input/range)
* [CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)
* [Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)

