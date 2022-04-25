This describes the layout and functionality of the code in [CapstoneSource](/keeperazra/CapstoneSource).

Note: Sections titled "Possible Improvements" detail changes I generally consider to be "stretch goals." This is to say that it would be nice to have them implemented by the end of the project, but there is no requirement to do so. In fact, most of them will likely not be implemented at all unless they wind up blocking some other required task.

# Core files
## Program.cs
Main function of the program. Will eventually be used to build the text parser and then render the image, but is currently only used for generating test images.

[Current file in CapstoneSource](https://github.com/keeperazra/CapstoneSource/blob/master/Capstone/Program.cs)

## ArgParser.cs
Contains an implementation for command line argument interpretation. This file is designed to be modular, in that it can be dropped into another project and used to parse command line arguments there without modification.

[Current file in CapstoneSource](https://github.com/keeperazra/CapstoneSource/blob/master/Capstone/ArgParser.cs)

<details>
<summary>Full class breakdown and examples</summary>

### ArgumentParser class
This class handles the argument parsing. It utilizes a help argument by default (where the command line argument `-h` or `--help` will print an automatically generated help message), but this option can be disabled.

One drawback of the current default help argument is that it is still left to the application to read the parsed arguments and call ArgumentParser.PrintHelp().

#### Properties and Fields
| Name | Description |
| ---- | ----------- |
| Arguments | ArrayList containing all Argument objects known to this parser. It is recommended to use the AddArgument or AddField methods instead of directly adding to this class, as the argMap field needs to be updated whenever an Argument is added. |
| argMap | Dictionary of argument names (such as `-h` and `--help`) mapping these strings to the Argument object that handles them. |
| defaults | Boolean value set to true if the ArgumentParser class was constructed to use defaults. Currently not used internally, but may be useful(?) for other programmers |

#### Functions
| Name | Description |
| ---- | ----------- |
| ArgumentParser | Constructor. Takes an optional boolean argument (defaults to true) to enable or disable the default help argument. |
| UpdateArgMap | Loops through each of entry of the Arguments array and adds them to a new argMap. This method does not need to be called except when modifying Arguments directly, or if the AddArgument or AddField methods have been called with the update flag set to false. |
| AddArgument | Either takes an Argument object and adds it to the Arguments property of the object, or takes all the information needed to construct an Argument, creates it, and adds it to the list. Has an optional update argument that defaults to true. When update is true, the function will call UpdateArgMap automatically. |
| AddFlag | Alternate version of AddArgument. Takes the same arguments as the constructor of the Arguments class, except that `flag` is forced as true. |
| Parse | Takes an array of strings as input. Each of these strings is checked to see if it matches a string from argMap (which would make it an argument), and a value for that argument is extracted from the args array. Returns a dictionary with the layout of `[ "ArgumentKey" => "ArgumentValue" ]` |
| PrintHelp | Loops though the known Arguments and prints each object's help string. |

### Argument
Represents a command line argument.

#### Properties and Fields
| Name | Description |
| ---- | ---- |
| longName | string, long name of the argument. For example use `"help"` if the expected argument is `--help`. |
| shortName | string, short name of the argument. For example use `"h"` if the expected argument is `-h`. |
| key | string, key representing the argument in the dictionary returned by the Parse method. |
| flag | bool, default `false`, tells the parser that this Argument is a flag, and therefore does not take a value from the rest of the input. If true, defaultValue must not be empty |
| defaultValue | string, default `""`, tells the parser what the default value of this Argument should be in the dictionary returned by the Parse method. Currently only used when flag is true. |

#### Methods
| Name | Description |
| -- | -- |
| Argument | Constructor |

### Possible Improvements
* The Arugments property of ArgumentParser can be removed entirely in favor of use of argMap.
* The handling of argMap in ArgumentParser needs to report if an existing argument gets overridden by a new one.
* The Argument class should have a callback property that takes a function which gets called for every match of the Argument.
* The Argument class should change the longName/shortName implementation to be based on a list of triggers.

### Examples
```cs
ArgumentParser parser = new();
parser.AddArgument("test", "t", "testing", help: "Test argument");
parser.AddFlag("flag", "f", "flagSet", "true", help: "Example flag");

Dictionary<string, string> kwargs;
try
{
    kwargs = parser.Parse(args);
}
catch (ArgumentException ex)
{
    Console.Error.WriteLine(ex.Message);
    parser.PrintHelp();
    return;
}

if (kwargs.ContainsKey("help"))
{
    parser.PrintHelp();
    return;
}
if (kwargs.ContainsKey("testing"))
{
    Console.WriteLine("Detected argument \"-t\" or \"--test\" which set value " + kwargs["testing"]);
}
if (kwargs.ContainsKey("flagSet"))
{
    Console.WriteLine("Flag \"-f\" or \"--flag\" was set");
}
```
</details>

# Resources
Non-code resources packaged into the program for utilization. [Current contents in CapstoneSource](https://github.com/keeperazra/CapstoneSource/tree/master/Capstone/Resources)
## Bravura.otf and BravuraText.otf
Font files for [Bravura](https://github.com/steinbergmedia/bravura/tree/master/redist/otf)

## glyphnames.json
File mapping glyph names to utf8 codepoints. [Source](https://github.com/w3c/smufl/blob/gh-pages/metadata/glyphnames.json).

# ImageGeneration
Files related to image generation and rendering. These are listed here in a somewhat arbitrary order. [Current contents in CapstoneSource](https://github.com/keeperazra/CapstoneSource/tree/master/Capstone/ImageGeneration)

## SymbolMapping
Code wrapper to perform lookups from [glyphnames.json](#glyphnamesjson).

[Current file in CapstoneSource](https://github.com/keeperazra/CapstoneSource/blob/master/Capstone/ImageGeneration/SymbolMapping.cs)

<details>
<summary> Full breakdown of classes </summary>

### GlyphLookup class
Loads [glyphnames.json](#glyphnamesjson) into a C# readable format. Performs a lookup to convert a glyph's name to a string containing its UTF-8 character.

#### Property
| Name | Description |
| -- | -- |
| GlyphNames | [GlyphNames](#glyphnames-class) object mapping a string glyph name to a [GlyphData](#glyphdata-class) object containing the codepoint and other information about the glyph. |

#### Methods
| Name | Description |
| -- | -- |
| GlyphLookup | Constructor, calls LoadGlyphMap |
| LoadGlyphMap | Reads the glyphnames.json file and performs JSON deserialization to a [GlyphNames](#glyphnames-class) object stored in the GlyphNames property. |
| GetCharacter | Takes the name of a glyph as a string, looks it up in GlyphNames, pulls the UTF-8 codepoint, and builds a string containing that UTF-8 character. Returns a string, not a char. |

### GlyphNames class
Dictionary representing the glyphnames.json file as a C# object. Maps the glyph name as a string with the [GlyphData](#glyphdata-class) representing the information on that glyph.

### GlyphData class
Represents the data known about a glyph. Contains three properties.

#### Properties
| Name | Description |
| -- | -- |
| Codepoint | string, UTF-8 codepoint. In the format of `U+1234`, which would represent the character `\u1234` |
| Description | string, description of the glyph. Unused by us, required for deserialization. |
| AlternateCodepoint | string, UTF-8 codepoint for alternate version of glyph. Unused by us, but could be utilized as a fallback. |

### Possible improvements
* LoadGlyphMap can be removed and its functionality shifted to the GlyphNames constructor

</details>

## ExampleImage.cs
Used for building example images. Rather awkward in implementation, so much so that Program.cs is currently being used for this purpose. Needs significant overhaul if it is to remain in the project.

[Current version in CapstoneSource](https://github.com/keeperazra/CapstoneSource/blob/master/Capstone/ImageGeneration/ExampleImage.cs)

## Document.cs
Representation of the "document" or image that will be generated. Includes file handling.

[Current version in CapstoneSource](https://github.com/keeperazra/CapstoneSource/blob/master/Capstone/ImageGeneration/Document.cs)

<details>
<summary> Full code breakdown </summary>

### Document class
Used to control a file for the image as well as other image properties.

#### Properties and Fields
| Name | Description |
| -- | -- |
| Dimensions | SKPointI (integer coordinates), integer coordinate representing the size of the document/image. |
| Margins | SKPoing (floating point coordinates), floating point coordinate representing the size of the margins. |
| MusicFont | SKTypeface, font for use in rendering musical glyphs. |
| MusicPaint | SKPaint, paint object used for painting musical glyphs. |
| TextFont | SKTypeface, font used for rendering text. |
| TextPaint | SKPaint, paint object used for rendering text. |
| Surface | SKSurface, surface representing the whole of the image. |
| Canvas | SKCanvas, canvas whose draw methods are used to modify the Surface. |
| filePath | string, path to the file which this Document represents (this file will be overwritten!). |

#### Methods
| Name | Description |
| -- | -- |
| Document | Constructor. Generates a document object. filePath and Dimensions are required arguments. Margins is optional and defaults to 50x50px. |
| LoadFontDefaults | Private function. Loads in Bravura as the MusicFont and SkiaSharp's default as the TextFont. Also sets the MusicPaint and TextPaint properties which also include these fonts. |
| LoadCanvas | Private function. Creates the Surface and Canvas. Loads the canvas with a white background. |
| SaveFile | Encodes the pixels drawn on the Surface to a PNG and writes it to the file at the filePath. |

### Possible improvements
* Font sizes should be more easily configured. Changing them currently requires reassigning the *Paint properties.
* SaveFile should check for an existing file and have differing behavior if the file exists.

</details>

## Element.cs
Contains classes representing different elements that can be added to a [Document](#document-class).

[Current version in CapstoneSource](https://github.com/keeperazra/CapstoneSource/blob/master/Capstone/ImageGeneration/Element.cs)

<details>
<summary> Full breakdown of classes </summary>

### IElement class
Abstract class that defines common behavior of elements.

#### Properties and Fields
| Name | Description |
| -- | -- |
| ElementType | Represents the type of element this is. |
| Position | SKPoint, coordinates where this element will be drawn. |
| Size | SKPoint, coordinates representing the size of the element. |
| Document | [Document](#document-class) containing this element. |
| FontSize | float, font size. |
| Paint | SKPaint used for drawing this element. |

#### Methods
| Name | Description |
| -- | -- |
| Draw | Abstract method that must be implemented by the element class. Used to draw the element on the Document's Canvas. |
| SnapTo | Method used to find various coordinates on the border of the object. By default calculates by adding a part of the Size to the Position. Takes an options offset that gets added to the result. |

### PrimitiveElement class
Not implemented. Likely unnecessary, but may be utilized at a later point as a wrapper for simple lines and curves.

### TextElement class
Implements [IElement](#ielement-class). Represents text drawn onto the Document. Inherits all properties, fields, and methods from IElement. As such, only new and overridden properties will be listed here.

#### Properties and Fields
| Name | Description |
| --- | --- |
| Text | string, the text that is to be rendered. |
| TextBounds | SKRect, rectangle object representing the boundaries of the text. |

#### Methods
| Name | Description |
| --- | --- |
| TextElement | Constructor. pos is the Postion, and size is the fontSize. size is optional and defaults to 16. Loads Paint as TextPaint from the Document and updates the fontSize. TextBounds is calculated using this information. Size is assigned, but is inaccurate. |
| GetPaintAndTextSize | Internal method used for loading in Paint and calculating TextBounds. |
| Draw | Draws the text to the canvas. |
| SnapTo | Overrides the default SnapTo to allow for three additional snap positions based on text. Using `SnapPosition.TextRight` will allow you to draw more text level with the current text. Non-text snap positions may not be level with the text.

### GlyphElement class
Extends [TextElement](#textelement-class). Inherits the properties, fields, and methods of both TextElement and (by extension) [IElement](#ielement-class).  The only customizations are as follows:
* The default for the font size is bumped to 24.
* The GlyphElement constructor contains an optional boolean (false by defaults). If this parameter is true, the text passed to the GlyphElement is treated as the glyph name, and the constructor will use [GlyphLookup](#glyphlookup-class) to convert this name into the glyph.
* GetPaintAndTextSize is overridden to use the MusicPaint as the default paint.

</details>

## Notes.cs
Contains class(es) used to represent and build notes.

[Current version in CapstoneSource](https://github.com/keeperazra/CapstoneSource/blob/master/Capstone/ImageGeneration/Notes.cs)

<details>
<summary> Full class breakdown </summary>

### Note class
Implements [IElement](#ielement-class). Complex element representing a note. A note is built from a note head, an optional stem, and an optional tail.

#### Properties and Fields
| Name | Description | 
| -- | -- |
| Head | [GlyphElement](#glyphelement-class) representing the head of the note. |
| Tail | GlyphElement representing the tail/flag of the note. |
| Stem | SKPath, a line connecting the Tail and the Head. |
| Direction | Identifies whether this note is oriented up or down. |
| staffOffset | float, identifies the vertical offset of the note on the staff. 0 is the middle line. Positive integers are the lines above the middle line, and negative integers are the lines below. |
| Duration | int, duration of the note. 1 is whole, 2 is half, 4 is quarter, etc. Larger number means shorter note. Duration must be even or 1. |

#### Methods
| Name | Description |
| -- | -- |
| Note | Constructor. The note is built entirely based on its duration and position on the staff. The Head, Tail, and Stem are not generated until drawn, as otherwise it becomes impossible to update their positions easily. |
| Draw | Draws the note. Sets the Head based on a headType string (which **must** be the name of a notehead glyph). If the tailType is provided (it must also be the name of a glyph), it is also configured. Stem is only created if the Tail is included. |

### Possible improvements
* SnapTo is not implemented and will break.
* Head, Tail, and Stem can all be drawn with three different paints.
* The positioning of the Stem and Tail depends on hard coded offsets from the Head position. These offsets will not work if the font size is much larger or smaller than default.
* Duration must actually be a power of two, not just even.

</details>

## Staff.cs
Implements and controls the staff. Also implements distributing notes among measures based on the time signature.

[Current version in CapstoneSource](https://github.com/keeperazra/CapstoneSource/blob/master/Capstone/ImageGeneration/Staff.cs)

<details>
<summary> Full code breakdown </summary>

### Staff class
Renders staff and stores notes, clef, and time signature.

#### Properties and Fields
| Name | Description |
| -- | -- |
| TimeSignature | [TimeSignature](#timesignature-class) glyph (optional). |
| notes | ArrayList of [Note](#note-class)s to be drawn on the staff. |
| measuredNotes | ArrayList of arrays of notes that have been divided into measures based on the TimeSignature. |
| Clef | [GlyphElement](#glyphelement-class) for the clef symbol (optional). |
| Document | [Document](#document-class) where the staff will be drawn onto. |
| lineSep | int, Constant hard-coded separation distance for each staff line. |

#### Methods
| Name | Description |
| -- | -- |
| Staff | Constructor. All arguments except the Document are optional. Calls MeasureNotes. |
| Draw | Draws the staff, Clef (if defined), TimeSignature (if defined), and all the notes it knows. Currently, defining a TimeSignature prevents any notes from being rendered due to [this comment](https://github.com/keeperazra/Capstone/issues/36#issuecomment-1087159887) |
| MeasureNotes | This function performs the act of dividing notes into measures. This operation uses the values inside notes, in combination with TimeSignature to populate measuredNotes. If notes or TimeSignature is null (i.e. not provided), no action is taken). |

</details>

## TimeControl.cs
Perhaps improperly named, this currently only is for the drawing of an element that represents the time signature.

[Current version in CapstoneSource](https://github.com/keeperazra/CapstoneSource/blob/master/Capstone/ImageGeneration/TimeControl.cs)

<details>
<summary> Full code breakdown </summary>

### TimeSignature class
Implements [IElement](#ielement-class). Used for rendering the time signature glyph(s).

#### Properties and Fields
| Name | Description |
| -- | -- |
| SigPrefix | All time signature glyph names have the prefix `timeSig`, which is stored in this constant. |
| Upper | int, the upper numeral of the time signature. This number must be between 1 and 99 (inclusive). |
| Lower | int, the lower numeral of the time signature. This number must be between 1 and 99 (inclusive). |
| glyphOverride | string, glyph name of a singular overriding glyph to be rendered in the place of the standard numerals. This should either be `timeSigCommon` or `timeSigCutCommon`, but no check is made to verify this. |

#### Methods
| Name | Description |
| -- | -- |
| TimeSignature | Constructor. glyphOverride is optional and defaults to an empty string. |
| Draw | If glyphOverride is not an empty string, draws the glyph at the element position. Otherwise, constructs a standard time signature with upper and lower numerals. |

</details>

# TextParsing
Methods and classes used for parsing text input.

## Parser.cs
Implements a FileParser that can read an input text file and returns note objects one at a time.

<details>
<summary>Full code breakdown</summary>

### FileParser class
Parses text file. Reads out configuration, and then can be used to read out the next note in the file.

#### Properties and Fields
| Name | Description |
| -- | -- |
| _stream | private, StreamReader object containing the stream of the file. Read only |
| filePath | string, contains the path to the file this parser is parsing. Read only |
| clef | string, name of the clef glyph |
| clefName | string, name of the clef itself ("alto", "bass", etc.) |
| timeUpper | int, upper numeral of time signature as parsed from file. |
| timeLower | int, lower numeral of time signature as parsed from file. |
| mode | NoteMode (enum), specifying the mode in which we handle unspecified octaves |
| settings | Dictionary containing useful information between passes of the ReadNote method. |
| oldModes | ArrayList containing the previous modes in order. Used to "pop" out into the previous mode. |

#### Methods
| Name | Description |
| -- | -- |
| FileParser | Constructor, takes the filePath of the file we are parsing and reads for the initial configuration. |
| LoadGlobals | Private function used in the constructor to read the file in order to initialize some settings. |
| ReadNote | Attempts to parse the file for the next note object. Returns a [Note](#note-class) object if there is one, null otherwise. |
| ReadIfChar | Private function used to abstract some code I used frequently. This method is used to read the file stream, but only advance our position in the file stream if the next character matches the one specified. |
| CleffToGlyphName | Converts the name of the clef to the name of the clef glyph. |
| NoteStringToNoteObj | Performs the actual parsing of an extracted string to get a Note object. Returns Note object if valid, null if no valid note. |
| AccidentalToGlyphName | Converts the accidental specification to the name of the relevant glyph. |
| ClefOffset | Returns a float value determining the exact position of middle c as determined by the clef. |
| CalculateOffsetAbsolute | Calculates the staff offset position of a note in Absolute mode (expects an octave to be specified for every note). |
| CalculateOffsetRelative | Calculates the staff offset position of a note relative to the previous note (unless an octave is specified). |
| CalculateOffsetFixed | Calculates the staff offset position relative to a fixed octave. |

</details>