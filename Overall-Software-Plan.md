#Challenge 1:  
* Convert SVG to a series of paths.  
    * A List of Lists, where each list defines a continuous line divided into small line segments.
* Follow the path.
    * This function should move to the start of a path with the pen up. Lower the pen and follow the path before finally raising the pen.
* Lower the pen.
    * This function needs to lower the pen.  (or keep it lowered if pen is down)
* Lift the pen.  
    * This function needs to raise the pen. (or keep it raised if pen is up)
* _OPTIONAL_ Function to optimise the order the artifacts are drawn in.   


### FollowPath(path).  
This function takes a list of tuples representing X Y co-ordinates of positions of the paper and moves in a straight line between them.
 
* MoveTo((x,y))
    * This function takes a tuple co-ordinate and moves the origin of the pen/camera to that location. 
IMPORTANT - we need to decide whether the pen or the centre of the camera is used as the point of reference for the movement. They should have a known displacement between them so it should be easy to compute the required displacement to get the other one to the exact location.

#Challenge 2:  
* Move to origin -This is a safeguard and ideally we would be here already.
    * This function should check whether we are already at the origin and if not move there.
* Scan for start triangle
    * This function should scan round the edges of the paper looking for the green triangle.
    * This function stops as soon as any green is found in the photo and returns the XY position in the middle of the green taken in the photo.
* Align to start triangle
    * This function takes the XY position found above and uses it as a starting point to take the next photo. This photo should then contain the whole green triangle and an accurate centre found. This should be added as the first point in the path.
* Find the path.
    * This function uses the camera to take photos and map out the path. It should add the path points to the path.
* Offset the path.
    * This function offsets so it can be followed by the pen. This is needed because the pen is offset to the camera.
* Follow the path.
    * This function should be the one used in challenge 1.

### FindPath(): 
This function takes photos of the path and computes points through which the pen must travel. It then moves to the final one of these points ready to take the next photo.

#Challenge 3: 
TBC