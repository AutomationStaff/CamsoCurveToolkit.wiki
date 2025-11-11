**BézierLine.**  
The most basic curve built in 2 clicks - start and end. It can be used for connecting other curves.

**BézierCurve.**  
Customized standard way to build a curve in Blender with a pen tool. But it does not need the curve to be already in the scene and does not use pen tool. First click creates an empty curve, the second adds a control point. Then drag and drop handle moving is activated and when released the tool is waiting for the next click to add a new control point, etc. The opposite handle is taking the direction of edited one, but not the length. This way of curve construction is good for tracing blueprints.

**PolyBézierCurve Min.**   
Constructed after 4 clicks as a cubic Bézier curve passing through points of the preview polyline. If only 3 points added and Enter pressed - visually the result will be a quadratic curve often looking more parabolic than the cubic one. The resulting curve should be smooth if angles between polyline points are not sharp. Ideally can be used for describing smooth 'slow moving' curvature.  

**PolyBézierCurve Max.**  
Continuous way of building a new Bézier curve. Each click becomes a new control point with AUTO handlers. The most universal curve, can be used for everything but the result is usually wobbly and needs a lot of editing after construction.

**Polyline.**  
Continuous, similar to BézierCurve, but end-result is a polyline.

**Polyline Circle.**   
Builds a circle made of a polyline in 2 clicks - center and the radius. Its resolution is set by a parameter shared with Bézier curves in _Build Curve -> Preferences -> Resolution_. Not cyclic or closed - start and end points meet in the same position.  

**Polyline Rectangle.**   
Builds a rectangle made of a polyline in 2 clicks- start and end points of a diagonal. Not cyclic or closed - start and end points meet in the same position.

**Preferences.**  
_Resolution_ is a common property used by Bézier curve builders and Polyline Circle. Any new curve that has resolution will get it from there.  
_Color_ property will be applied to any new curve, but it can only be visible when Blender is set to _Viewport Shading-> Wireframe Color-> Object_

