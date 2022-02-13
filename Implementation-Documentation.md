This page is meant to track the progress of this project from Sprint 1 all the way out to the end. Other pages may be slightly outdated, and each individual Sprint page has the most up to date record of progress (not counting individual tasks).

## Background
For a full discussion of this projects background, see [[Background and History]].

The original plan was to improve the security of LilyPond using the existing technology. However, [[my analysis|Project Two Milestone]] was that it would be very difficult to substantially improve the safety of a software that was not only was not built with this level of security in mind, but also that its very components were not meant to be used in this type of context either.

Therefore, I resolved to make my best attempt at creating new software that could be reasonably used in the context of MediaWiki's Score and process untrusted user input without needing to be encapsulated in layers upon layers of security measures. It is worth noting that nothing I can produce in the timeframe of this project (by May 2022) would be able to complete with established musical engraving software. This is fine, as all this project aims to do is demo the software I just described.

## Current Progress
The code for my new program is stored in my [Capstone Source](/keeperazra/CapstoneSource) repository. It currently has the following features implemented:
* Basic main program.
* Modular command line argument parser. Can be easily reused in other projects.
* Example image generator.
  * Sample squares implemented
  * Sample note(s) implemented
  * Sample scale ***not*** implemented

I am using some existing resources, listed here:
* SkiaSharp - Open source image rendering using Google's Skia as a backend.
* SMuFL Compliant fonts:
  * Bravura: https://github.com/steinbergmedia/bravura (in use)
  * Leland: https://github.com/MuseScoreFonts/Leland (not yet added)
  * Sebastian: https://github.com/fkretlow/sebastian (not yet added)

## Planned Progress
* Design code structure ([#26](/keeperazra/Capstone/issues/26))
  * This needs to be planned out more. Goal is plan code structure design, then design code structure.
* Expand plans further.

Planned features:
* Select font for text.
* Allow users to select built in fonts. Likely need separate arguments for music font and for text font. Not all music fonts render text, and not all text fonts render musical symbols.
  * CLI argument
  * Parser option
* Text parser -- Converts text file to Document structure that can then be rendered as an image.
  * Should be based on the LilyPond format.

## Stretch Goals
Possible features:
* Allow users to specify a custom font, either loaded by their system or by loading a font file. (CLI option and parser option)
  * Fonts installed on the system may be easy, will need to check, but this is low priority.