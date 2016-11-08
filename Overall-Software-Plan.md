#Challenge 1:  
* Convert SVG to a series of paths.  
Possible a List of Lists, where each list defines a continuous line divided into small line segments.  
* After each movement evaluate directions needed to move to next point based on encoder location.  
* Lower the pen at the start of each path.  
* Lift the pen at the end of each path.  
* _OPTIONAL_ Function to optimise the order the artifacts are drawn in.   


#Challenge 2:  
* Scan for start triangle
* Align to start triangle
* Compute camera determined destination.  
* Convert this to a path as in Challenge 1. (break down into smaller line segments)
* Follow as in Challenge 1.
* Note we do not want to lift the pen after each "path"
* Take new photo
* Check for end triangle - if so draw into end triangle - Finish
* Compute next camera determined destination. Repeat.


#Challenge 3: 
TBC