# Planning
## Notation style
### Control sequences
`\clef "name"`  
Accepted entries for `"name"` (quotes required):
* `"treble"` or `"gClef"` (offset -1)
* `"alto"` or `"cClef"` (offset ?, centered on 0)
* `"tenor"` (raised instance of cClef) (offset ?, centered on +1)
* `"bass"` or `"fClef"` (offset ?, centered on +1)

----

`\relative` -- Sets note mode to relative (absolute by default)  
No arguments.  
Controls behavior inside of the following block. (Can it function as a block optionally?)

----

`\fixed <note>` -- Sets note mode to fixed at the octave of the specified note  
`<note>` must be a valid note that specifies an octave.  
Controls behavior inside of the following block. (Can it function as a block optionally?)

----

`\time <a>/<b>` -- Sets time signature to `<a>` over `<b>`.  
Both parameters required.  

### Note specification
Notes utilize five possible options. The pitch is absolutely always required, but the other parts may or may not be required. (By this I mean a part may be **inherited** meaning that the option is required for the first note, but all following notes inherit the value from that first note).

* Pitch: one of `a`, `b`, `c`, `d`, `e`, `f`, or `g`.
  * Required
* Sharp/Flat. `is` for sharp, `es` for flat.
  * Optional
  * Count: 0, 1, or 2.
    * If two are specified, both must be the same.
* Octave. `'` indicates higher. `,` indicates lower. `c'` is middle c.
  * Optional (behavior when omitted is specified by note mode (absolute, relative, or fixed))
  * Multiple allowed (maximum?)
* Duration. Accepts powers of two.
  * Inherited
* Dot. If `.` is included, the note is a dotted note.
  * Optional
  * If provided, duration becomes required.

## Code implementation
Including sharps and dotted notes may require alterations to the implementation of existing notes. For this reason, full implementation of these things may be omitted. We'll see how it goes.

Implementing a rest as an option may be a good idea for completion's sake.