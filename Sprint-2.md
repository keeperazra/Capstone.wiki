Deliverable statement: Design and implement code for character positioning and character mapping (map symbols to Unicode ids).

[GitHub milestone](https://github.com/keeperazra/Capstone/milestone/4) &bull; [GitHub Implementation project](/keeperazra/Capstone/projects/2)

## Objectives
* Convert Objectives to discrete tasks
* Design and implement character name to Unicode mapping.
  * Stretch goal: Implement fallback system for font not supporting certain characters.
* Design and implement document class.
  * Document class controls image size, margins, and staff position.
* Design and implement element class.
  * Element class provides basic wrapping for elements in the document, including the ability for the element to specify "snap" points to chain the next item.
* Design and implement class for notes.
  * Primarily should be used for drawing stems but may be useful for the stretch goal.
* Design and implement staff class.
  * Staff class draws the staff lines, and provides the snap points for multiple symbols (time signature, clef, first note snap point, and others).
  * It should also implement controls for measures.
* Stretch goal: Design and implement a system for complex multi-symbol elements (eighth notes, slurs, etc.)
* Stretch goal 2: Implement basic scale rendering from ExampleImage.cs

## Meetings
Week 6 (Second week) update meeting: 

Week 7 (Third week) report meeting:

## References and Resources
**PRIMARY RESOURCES:**  
* https://docs.microsoft.com/en-us/dotnet/api/SkiaSharp
* https://w3c.github.io/smufl/latest/
* https://github.com/mattleibow/skiasharp-samples/blob/master/SharedDemo/SkiaSharp.Demos.cs

## Weekly Reflections
### Week one reflection
Slow start, basically only had time for administration. Still did manage to prepare the sprint, though this ideally should have been done at the start of the week. This progress is rather underwhelming, but I believe I can still manage to complete this sprint's goals in the next two weeks.

### Week two reflection
**February 23rd**  
Added a few missing tasks for weekly reflections, as well as scheduled meetings. It's a bit late, but I've not been feeling that well, and I have a large number of labs due very soon.

**February 27/28**  
I got delayed due to some volunteer duties. I've so far been working on Character mapping using the official SMuFL reference. This has come together rather well, even though I've had to do a bit of figuring out to get it working. It's mostly done (at least for what I need), though it will need some touch ups later when I get to processing user input (it serves my needs now but that might change as the project develops). I'll consider this task closed for now until requirements change.

### Week three reflection
**March 02/03**  
Slow start again. However, I have made a lot of progress into implementing the Document class and Element class. This has required a bit of trickery to figure out points, positioning, and calculating element size. I think I'll be switching from using Vector2 with SkiaSharp's SKPoint class. I'll also have to do some work to improve the detection of text size elements, however that will need to be done later. For now, I am very happy with the progress made, even if overall it is slower than expected. [Commit](/keeperazra/CapstoneSource/commit/9677712c3ada40ffb7958dd9a382cf2d6804303a).

**March 6th**  
I've encountered some difficulties with the element's SnapTo function. Essentially, the DrawText function starts the bottom of the text at the supplied Y position. This means the top of the text (and actual bottom of the text element due to letters such as "y") is variable depending on the size of the text and the different letters in the text. While I can effectively make my SnapTo positions function exactly as written on the tin, this does not help me actually align text elements in any way, unless I preserve the original Y coordinate and mess around with a few other things.  
This will make drawing notes properly much more difficult, as it is recommended to draw stems using primitives (eg drawing a simple line), and these need to properly snap to the note head glyph AND to the tail glyph (if necessary). Figuring out how to do this right now is a bit mystifying, and with the amount of time left in the day and the sprint, I am unfortunately going to be forced to leave these class implementation tasks (Elements, Notes, and Staff) for the next sprint.

Therefore, the next sprint will require the completion and polishing of these elements. Further implementation tasks for Sprint 3 will also include measures and time signatures. Sprint 4 will then likely be user input parsing.