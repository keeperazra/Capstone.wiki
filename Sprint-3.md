Deliverable statement: Complete leftover tasks, then design and implement code necessary for putting notes on a staff.

[GitHub milestone](https://github.com/keeperazra/Capstone/milestone/5) &bull; [GitHub Implementation project](/keeperazra/Capstone/projects/2)

## Objectives
* Convert Objectives to discrete tasks
* Complete element class
  * Includes fixing issues with TextElements
* Complete notes class
* Complete staff class
  * May be dependent on measures and time signatures
* Design and implement class(es) for measures and time signatures
* Improve code documentation&mdash;inline and on wiki
* Consider stretch goals

## Meetings
Week 9 (Second week) update meeting: 

Week 10 (Third week) report meeting:

## References and Resources
**PRIMARY RESOURCES:**  
* https://docs.microsoft.com/en-us/dotnet/api/SkiaSharp
* https://w3c.github.io/smufl/latest/
* https://github.com/mattleibow/skiasharp-samples/blob/master/SharedDemo/SkiaSharp.Demos.cs

## Weekly Reflections
### Week one reflection
No work this week. I was perhaps a bit too eager for spring break. I perhaps need to work a bit on motivation, but I don't think I'll actually have much trouble getting going again.

**March 21:**  
Technically we are in week two now, but I've only just gotten around to (mostly) completing this sprint's "administration" work today. For this reason, I'm including this in the first week's reflections. I'm not worried about being able to complete the tasks I have laid out, even given the unexpected difficulty I had last sprint. I may be a bit slow getting back up to speed, however.

### Week two reflection
**March 24:**  
I've partially fixed the text problem by adding new snap positions for text elements that snaps to the text line. Next I need to make a modification to I can be sure I'm placing the symbols in the proper location. I am currently working on this problem.  
UPDATE: This problem does not appear to be significant for constructing notes. I should be able to create them properly without issue without need for further modifications. Also, calculating the proper offset for text means I technically do not have to modify existing code to adjust the problem (which currently only applies to plaintext).

**March 27:**  
I've begun working on creating a sample note based on a full note sample. I'm having some difficulty with the glyph positions. For whatever reason, some of the calculated positions are not appearing exactly where they need to be. The exact problem is that if I draw a bounding box around a note head, the box winds up being drawn such that it actually does not touch the symbol. This means I need to find the offset that puts my stem line inside the note head. Ultimately, this should probably only be one pixel, but I'm concerned about what would happen at larger font sizes. For now though, I'm thinking I just need to get a general offset size, because figuring out a dynamic offset size is the kind of polishing that I simply don't have the time to do. With the discoveries I've made, I should be good to complete the notes implementation tomorrow.

### Week three reflection
**March 30**  
Basic notes implementation is done. There are still a few TODOs, but those are more on the polishing end of things. What I have now will suffice to get the demo that I want done. I feel fairly comfortable moving forward with implementing the staff, time signatures, and measures. However, I will still want to go over my notes class tomorrow to see if it will be needing any improvements that I should make now. If not, I'll close the task and move forward with the others.

**April 2:**  
Created [[Code Documentation]]. This is a massive improvement to my documentation. I'll be tweaking this and updating it each time I make a change to my codebase. I also intend to improve how I handle documenting methods so that it will include descriptions of the parameters.

**April 3:**  
I've completed all the tasks for this sprint with a fair degree of satisfaction over how well I've done. I've created two example renders ([sample clef ts.png](https://github.com/keeperazra/Capstone/blob/main/Images/sample%20clef%20ts.png) and [sample scales.png](https://github.com/keeperazra/Capstone/blob/main/Images/sample%20scales.png)) to showcase what my program is currently capable of.

There is only one outstanding issue of incomplete implementation. This is to do with measures. Currently, if a time signature is specified (the 4/4 in sample clef ts.png), no notes will be rendered. This is due to the fact that it is difficult to go through the measures and determine how to fit them on each line. I would need to loop through the measures, calculate the size of the measure, compare how much space I have to work with, and possibly change the size of the measures rendering (squish or stretch the spaces between some notes) in order for each measure to properly terminate at the end of each line. This is currently beyond my ability to do, but may be something to work out in the next sprint. Possibly. I would also be completely fine with leaving it out of the project for now. I'll leave that for me to decide when setting up the next sprint.