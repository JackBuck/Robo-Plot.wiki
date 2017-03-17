## Work Remaining

What is left on challenge two:

* [ ] Get the various functions to play nicely with each other. (MUST)
* [ ] Write functionality to recognise when the camera is not centred over the correct place and pad the limit accordingly. (MUST)
* [ ] Add in test cases for average rows to have paths the minimum distance from the current path. (MUST)
* [ ] Adapt the function to dynamically change the search area based on the white found (MUST/SHOULD) (I think we may be able to find a value that at least means we don’t fail)
    * Currently we have a fixed search width but do not think there is a value that can deal with both nearby paths (and acute angles) and long corners.
* [ ] Write a few bits of missing functionality. – Offset path for the pen, adding tests to check that stopping method works and how big a window in the centre of the path we should look for,  make sure any red found that is not in the centre is turned to white. (MUST) ….However if we always turn to white … we will just stop when we get to the end of the path and might be able to get away with not looking for red!
* [ ] Run on the pi (MUST)
* [ ]  Check that we are happy with the accuracy / time taken and how much increasing the accuracy impacts the time it takes. – Use profiler. (SHOULD)
* [ ] Run on the pi to see if the above conclusions still hold. (SHOULD)
* [ ] Improve camera picture speed (SHOULD)
* [ ] Profile code to find bottle necks and try to solve them to increase speed. (SHOULD)
* [ ] Determine whether we want to calculate all and then draw all, or do it in stages. (SHOULD)
* [ ] Determine what we want to happen in the event a problem occurs. – Draw what it had up to that point and then try again from the last point drawn? Restart completely? Move back a few photos and try again? Stop an assume the end of the path has been found? (SHOULD)



## Known Issues

1. Repeated index at the end of each path section.
1. Approximation of the line does not take into account the new point calculated only the old indices. This should not matter too much as they must be within the tolerance of the new point.
1. Acute angles/Nearby paths not currently working - search width parameter needs adjusting possibly dynamically.

