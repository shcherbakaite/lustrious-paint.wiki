### Summary

Painting with BRDFs: in traditional painting, the artist chooses colors manually based on their(artist's) experience. In BRDF painting an artist defines surface and lighting conditions and then the color is computed via the BRDF function. In this way choosing colors is much easier.

### Painter's Tools

How does the painter actually define the picture? By controlling BRDF, surface normal, and incident light. BRDF is the material definition of the surface at each point. In typical 3D rendering, the material is defined per object and blended using texture masks. In this application the material is defined per each pixel of the painting.

Incident light is the light contribution from the rest of the scene onto the surface point. This is not only the lights, but any light emitting surfaces and secondary bounces.

## User Stories
### Direct light transport

This user story demonstrates Direct Light Trasport, it's a way to solve the problem of defining surfaces through painting that is not completely solid, but made of the sparse point cloud. This would not be such a problem if we only cared to trace toward light sources but to create realistic rendering we need to account for secondary light bounces from other surfaces. Such "surfaces" would be very challenging to trace for collisions, so the artist has to control light transport directly. 

1. The artist places a plane in space.
2. The artist paints BRDF onto the plane.
3. This defines a hard "solid" surface in space with chosen material properties.(It's actually a sparse point cloud)
4. The artist moves the plane, leaving the original surface unaffected.
5. The artist paints another stroke with a different plane, the pixels store all relevant information about the surface, including its distance from the projection canvas into space.
6. The artist wants to add a secondary bounce from one plane to another, he picks the second surface and gets the light exiting in the direction towards the first surface; he then paints it as incident light coming onto the first surface.


All other parameters of the surface remained the same, except the incident light where the artist used his discretion to apply it. The 3D plane object is not part of the painting and can be moved freely, without changing the outcome of previous strokes.
Artist has direct control of the rendering equation, creating a piece-wise definition as painted layers of parameters. Ideally, each pixel is projected from one solid surface point. The artist has control of light transport, painting not just with material, but also incident light. Tools should be provided to help analyze the scene and apply light transport systematically and parametrically so that it's easy to go back and change earlier decisions(taking inspiration from CAD software).
The goal is to paint from POV of the camera, to create a realistic synthetic image and not to create a 3D scene. However, some amount of 3D visualization could be helpful for defining construction geometry. The artist should be able to look around the scene and see light sources, primitives, hemispheres, incident and refraction directions, shadow casters, etc...

### Rough Surfaces

This user story defines how an artist may create a rough surface

1. Artist defines the base plane
2. Artist places a bump stencil over the canvas
3. Artist paints the surface, projecting the stencil and alternating the base normal of the plane
4. Artist chooses BRDF and incident light conditions and paints in the parameters.

### Shadows

In traditional rendering, a shadow check is performed on secondary or primary bounces to see if the light is visible or not from the surface point. In this application, shadow check is not obvious, since there may be geometry out of view and the surfaces are represented by point clouds. While it may be possible to do a ray marching check, it may be best if the manual shadow control of each light is presented to the artist. 

1. Artists focus on the light, the program displays a ray towards the light.
2. Artist determines if the ray is intersecting geometry or not from the area he is painting.
3. If the area seems to be shadowed, he marks the light as shadowed and paints in the area.

## Base Classes
Scene - the painting
Brush
Point
Incident
