Welcome to the Capstone wiki!

For up to date information on the status of this project, check out the Sprints section below, and the Implementation Documentation page linked below. Other pages linked from this page may contain other relevant information but are also likely outdated.

[[Abstract]] &mdash; Originally written at the beginning of the project, this page has been updated little, except to add an updated purpose based on the change in direction that occurred between Design Project 2 and Sprint 1.

[[Background and History]]

[[Code Documentation]] &mdash; Documentation for all of the code in [CapstoneSource](/keeperazra/CapstoneSource).

[[Parser Documentation]] &mdash; Documentation for the parser system, can be used as a reference for writing input files.

# Sprints
_Sprints are three week blocks during which the project is worked on._
## [[Sprint 1]] 
Explores the plausibility of being able to create new software that can render musical score. It is determined plausible, and the initial work is set down.

### Objectives
* Choose programming language
* Identify other software dependencies
* Plan code structure
* Basic rendering

### Obtained
* Chosen to work with C# as a programming language.
** Created [CapstoneSource](/keeperazra/CapstoneSource) repository.
* Selected SkiaSharp as an image processing library.
* Rendered sample images ([1](/keeperazra/Capstone/blob/main/Images/demo.png) and [2](/keeperazra/Capstone/blob/main/Images/demo%20notes.png)).

## [[Sprint 2]]
Design and implement code for character positioning and character mapping (map symbols to Unicode ids). Completion of Notes class, and work on Staff class delayed until next Sprint.

### Objectives
* Create system for mapping glyph names to Unicode symbols (eg `noteheadBlack` to `\uE0A4`).
* Design and implement classes for the following:
  * Document
  * Element
  * Note
  * Staff

### Obtained
* Created GlyphLookup class.
* Created classes for:
  * Document
  * Element (IElement)
  * TextElement (implements IElement)
  * GlyphElement (inherits TextElement)

Difficulties arose around the specifics of the positioning of text-based elements, leading to a delay on Notes and Staff.

## [[Sprint 3]]
Complete leftover tasks, then design and implement code necessary for putting notes on a staff.

### Objectives
* Fix problems with TextElement
* Design and implement classes for: 
  * Notes
  * Staff
  * Time signatures
* Improve code documentation.

### Obtained
* TextElement partially fixed, other problems turned out to be non-issues moving forward.
* Created classes for:
  * Note
  * Staff
  * TimeSignature
* Created [[Code Documentation]].
* Rendered sample images ([3](/keeperazra/Capstone/blob/main/Images/sample%20clef%20ts.png) and [4](/keeperazra/Capstone/blob/main/Images/sample%20scales.png)).

## [[Sprint 4]]
Creation of the parser system.

### Objectives
* Research and create a system for user input (a notation guide essentially).
* Design and implement a system for parsing user input.
* Documentation.

### Obtained
* Created [[Parser Documentation]].
* Updated Note class to add support for accidentals and dotted notes.
  * [Sample rendering](/keeperazra/Capstone/blob/main/Images/sample%20scales%20extra.png)
* Implemented Parser class.
* Created [test.png](/keeperazra/Capstone/blob/main/Images/test.png) using the sample input file [sample.txt](/keeperazra/Capstone/blob/main/Images/sample.txt).

# Project milestones
*This pages were for the early design process, and are not current.*

[[Project One Milestone]] - [GitHub issues milestone](https://github.com/keeperazra/Capstone/milestone/1).  
Herein I investigated the original vulnerability in Score.

[[Project Two Milestone]] - [GitHub issues milestone](https://github.com/keeperazra/Capstone/milestone/2).  
Herein I determined where the security problems originate from, and began to realize the original objectives may not have been possible.

# CORE Components
[[Concerns and Implications]]

# Outdated documentation

[[Implementation Plan]] &mdash; Written prior to Sprint 1, this document described where the project was headed at that time.

[[Implementation Documentation]] &mdash; Written during/after Sprint 1, this document was intended to be used as a live document that could show the current progress at a glance. It was never updated after the initial writing.

## Project Ideas
*These pages are outdated.*

[[Project Decomposition]]

[[Project Ideas]]
