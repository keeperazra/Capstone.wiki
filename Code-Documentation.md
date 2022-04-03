This describes the layout and functionality of the code in [CapstoneSource](/keeperazra/CapstoneSource)

# Core files
## Program.cs
Main function of the program. Will eventually be used to build the text parser and then render the image, but is currently only used for generating test images.

## ArgParser.cs
Contains an implementation for command line argument interpretation. This file is designed to be modular, in that it can be dropped into another project and used to parse command line arguments there without modification.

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
## Bravura.otf and BravuraText.otf
Font files for [Bravura](https://github.com/steinbergmedia/bravura/tree/master/redist/otf)

## glyphnames.json
File mapping glyph names to utf8 codepoints. [Source](https://github.com/w3c/smufl/blob/gh-pages/metadata/glyphnames.json).