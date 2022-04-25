Deliverable statement: To select and implement a basic format for user input such that [this image](/keeperazra/Capstone/blob/main/Images/sample%20scales.png) can be rendered solely based on user input.

[GitHub milestone](https://github.com/keeperazra/Capstone/milestone/6) &bull; [GitHub Implementation project](/keeperazra/Capstone/projects/2)

## Objectives
* Convert Objectives to discrete tasks
* Research and layout a standard for user input.
* Design a system for parsing user input.
* Implement the user input standard into the parsing engine.
* Document parser system.
* Polish documentation.
* Investigate stretch goals.

## Meetings
Week 12 (Second week) update meeting: 

Week 13 (Third week) report meeting:

## References and Resources
**PRIMARY RESOURCES:**  
* https://docs.microsoft.com/en-us/dotnet/api/SkiaSharp
* https://w3c.github.io/smufl/latest/
* https://github.com/mattleibow/skiasharp-samples/blob/master/SharedDemo/SkiaSharp.Demos.cs

* https://lilypond.org/doc/v2.22/Documentation/learning/simple-notation

## Weekly Reflections
### Week one reflection
It seems my week one is almost always a break week (with maybe some sprint administration) followed by much more work in weeks two and three. Suffice to say, I've been busy with other obligations. I'm not worried about the implementation of the parser system, as actually, I believe I have the roots for it already existing in the ArgumentParser.

### Week two reflection
Bit late on this. Once again, my focus has been on labs and job search. I have, however, picked out the [notation style](https://lilypond.org/doc/v2.22/Documentation/learning/simple-notation) I will be implementing. I plan on creating a page on this wiki ([[Parser Documentation]]?) to explain this in full. However, for now the plan is as follows:  
The different commands will be first split by spaces (though commands may be wrapped in curly brackets `{}` -- if this would be useful).  
Each note will be broken into four pieces.
* The first is the only required part, being the name of the pitch. This is a single letter in the string `abcdefg`.
* The second part is optional and is either `is` for sharp, or `es` for flat. (This may require additional changes to the implementation of notes and/or the staff). You can include `isis` for double-sharp and `eses` for double-flat.
* The third part is an optional repeating sequence of either the apostrophe `'` or comma `,` indicating the position of the note relative to middle c. `c'` is middle c.
* The fourth part is an optional number indicating the length of the note 1, 2, 4, 8, 16, etc.
* If time permits a fifth optional part may be included being a `.` for a dotted note. If provided, the length of the note must be specified.

Another optional part I should implement is rests. This can probably be done as an extension of the notes class (it may also just work as a note with slight modifications).

### Week three reflection
I have descended into the depths of strange coding and file parsing, and I have emerged victorious.

In all seriousness, I have added additional features to the Notes class useful for accidentals and dots. This was an extra objective that I added at the last minute, but was somewhat necessary to include (otherwise I'd miss out on some basic features). Other than that, the parser system came together quite well. I had intended to make the system modular, but I couldn't think of an efficient way to do it. I'm also not sure the way I'm doing it is the most efficient, but I'm not investigating other methods. As a result building the system and implementing the input standard wound up being all but the same task (so much so that I have no real comments to differentiate the two).

I have not yet gotten around to polishing my documentation, nor for looking at any stretch goals. At this point, I'm not really sure I will implement any stretch goals (except maybe implementing rests as an option). Documentation I am comfortable waiting a short period to work on, as there is a dedicated assignment due next week for that. For now, all that is left to do is the demonstration.

I do seem to have a habit of pushing deadlines. For that I apologize. It would have been incredibly difficult (if not downright unhealthy) to make any better time on these deadlines.