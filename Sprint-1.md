Deliverable statement: To explore the plausibility of being able to create new software that can render musical score. Ideally create or implement an existing basic rendering engine OR pivot back to LilyPond.

[GitHub milestone](https://github.com/keeperazra/Capstone/milestone/3) &bull; [GitHub Implementation project](/keeperazra/Capstone/projects/2)

## Objectives
* Convert Objectives to discrete tasks &mdash; Done (see links above)
* Schedule Update meeting for week 3 (Second week of Sprint)
* Schedule Report meeting for week 4 (Third week of Sprint)
  * Includes Demonstration
* Weekly (or more frequent) GitHub updates
* Weekly GitHub reflections
* Move references to dedicated page
* Create Sprint 1 GitHub milestone
* Choose programming language
* Identify other software
* Plan code structure
* Create new GitHub repository for new code (May need to do something to create a global project of some sort).
* Build basic rendering engine

## Meetings
Week 3 (Second week) update meeting: February 4th at 9:30-10:00am

Week 4 (Third week) report meeting: February 10th at 3:00-3:15pm

## References and Resources

https://bitbucket.org/Ajcek/manufakturalibraries/src/master/ Example of C# implementation of a Score rendering program.

https://github.com/svejdo1/niffty/tree/master/org.niffty Same as above.

http://www.unicode.org/charts/PDF/U1D100.pdf Unicode reference. It may be useful to render the required symbols from a font that implements these symbols.

https://www.hanselman.com/blog/how-do-you-use-systemdrawing-in-net-core Creating images in C#.

Extra Fonts:
* Bravura: https://github.com/steinbergmedia/bravura
* Leland: https://github.com/MuseScoreFonts/Leland
* Sebastian: https://github.com/fkretlow/sebastian

**PRIMARY RESOURCES:**  
* https://docs.microsoft.com/en-us/dotnet/api/SkiaSharp
* https://w3c.github.io/smufl/latest/
* https://github.com/mattleibow/skiasharp-samples/blob/master/SharedDemo/SkiaSharp.Demos.cs

## Weekly Reflections
### Week one reflection

In terms of completed goals, I've decided not to have a dedicated references page, as this would be an overly complicated page that I don't think would be useful for me, or anyone else using this wiki. Instead I've added sections to each sprint for references and resources. Next, I've concluded that I can create a new software, but that fully implementing a complete solution to the problem is not possible. What I mean by this is that I can create a rendering program, but that it would not meet the complexity required to be used as a replacement for the vulnerable software.

Regarding the actual implementation of this software, I have decided that it will be written in C# and for .NET core. I will be working shortly on the [plan code structure](/keeperazra/Capstone/issues/26) task so as to get a better idea of the actual things I will need to make, however, the current rough implementation plan is:
1. Create a simple PNG, see what other formats are available.
2. Create a simple PNG with some musical symbols.
3. Switch to design phase for complex elements.
4. Implement designed structure.
5. Create PNG with a simple scale. (Bonus clef, time signature, others?)

### Week two reflection

**Thursday night prior to meeting:**  
No real major progress so far this week, looking to setup basic PNG creation this weekend, and start pulling other necessary resources (e.g. font(s) for symbols and text). The code structure planning task ([#26](/keeperazra/Capstone/issues/26)) will likely need to be pushed back to the next sprint, depending on how Week 3 goes.

I have for now identified that I will be using SkiaSharp or ImageSharp if the former does not work well ([task link](/keeperazra/Capstone/issues/24)). Friday's meeting felt a bit shorter than expected, and was mildly impacted by the weather. That incident with the weather has still impacted me a bit, but that's not much of a point for here. Instead all I will say is that I've done less work this weekend than I would have otherwise desired. Still, I have created an argument parsing script and begun to lay out the structure of the code. I will be adding that to this GitHub for now until I decide on what I'm doing for [#25](/keeperazra/Capstone/issues/25). Added source to [/src](/keeperazra/Capstone/tree/76befa02c00eee31a21da71541df0036134ccb79/src).

### Week three reflection

**February 9th**

It feels like I'm closing out this week a little early and a little weak. I've created a new repository to store source code at https://github.com/keeperazra/CapstoneSource as it is easier to manage the code in its own repository. I have also cleared out the last remaining tasks from working on LilyPond, as I'm basically past the point of working on that.

~~Further update in an hour or so, as I work to complete my ExampleImage class to render some sample images.~~

I have learned what I need to in order to render the very basic image found [here](/keeperazra/Capstone/blob/main/Images/demo.png). It is very simple (see [source](/keeperazra/CapstoneSource/tree/b98210605fd7822aa88fd178b67ca15dad14577c)), but this basic groundwork will allow me to do much more complicated things very soon. I am excided for what the next few weeks hold, even if I have not been progressing very fast, or according to plan. I will see about rendering some assorted music symbols shortly, but I think this is all I can do for the night.

**February 10th**  
[Implemented example notes](/keeperazra/CapstoneSource/commit/ac3d9805a1a172b930ecad6504ffcf6e62d70f48) and am now prepared to move into the complicated part of the project. I next need to design a system to track symbols and symbol positions, and to add new ones to the appropriate position automagically. This is issue [#26](/keeperazra/Capstone/issues/26), the primary goal for Sprint 2.

**February 13th**  
I've added a page on [[Implementation Documentation]] that will contain actual documentation notes and planning. It will be much cleaner and easier to manage than these reflections or looking at individual tasks. My next step is to make sure the reflections contain all information they need, and that the demonstration is ready to go. Then record.

## Conclusion
Overall, I think this Sprint went rather well. I had divided the work down into multiple smaller tasks that were simple enough to complete. I did however, have two tasks (plan code structure and build basic rendering engine) that needed to be re-scoped.  
The meetings were scheduled and took place with little to no issue, and I very much like the setup I've created for these wiki pages.  
I've elected to use C# with a few other dependencies. These being SkiaSharp for image rendering and fonts (such as Bravura) for the musical symbols.  
Planning the code structure was pushed out to Sprint two, as it didn't work well for what I wound up doing for this sprint. It is also a rather open-ended task that needs to be broken down better. This will be essentially the "deliverable" for week one of Sprint two, along side the other clerical duties of the start of the new sprint.  
I've created a new repository for the source code at [CapstoneSource](/keeperazra/CapstoneSource). This makes managing the source much easier than it would be to contain the code in this repository. For organization purposes, all tasks will be in this repository.  
The task for a basic rendering engine was rescoped into basic image generation. This was implemented in the source code as [ExampleImage](/keeperazra/CapstoneSource/blob/ed97d59a24431606d35466a3ef59fb2728ff466e/Capstone/ImageGeneration/ExampleImage.cs). This is primarily because the rendering engine part of the task was effectively completed by the usage of the SkiaSharp library. Additionally, anything more complicated would have to wait on the design task in Sprint two.