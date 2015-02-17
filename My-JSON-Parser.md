Why?
---
The first question you should be asking is "Why would you write another JSON parser?", here's why:

0. It's Fast

   2 to 5 times faster then std.json and stdx.data.json
0. It's small

   json.obj is around 150 KB when compiled with dmd on windows

   Size of json.obj | Compiler Options
   -----------------|--------------------
   132 KB | Windows(dmd json.d -c)
   147 KB | Windows(dmd json.d -c -O -release -inline -boundscheck=off)
   127 KB | Windows(dmd json.d -c -version=OneParseJsonAtATime)
   141 KB | Windows(dmd json.d -c -version=OneParseJsonAtATime -O -release -inline -boundscheck=off)
0. Supports @nogc

   Supports a gc and a nogc version.  Use --version=ParseJsonNoGC to enable the nogc version.  How does the parser support this?  The following is a list of what needs memory and how it is handled:

   MemoryType | How to make it nogc
   -----------|---------------
   Json Objects and Arrays | Allows the user to pass an interface to the parser to allocate these structures.  If no interface is passed in, the default malloc interface is used, which requires the user to free the memory.
   Parser Object and Array Tree | Allocated on the function stack.
   Other Parser Data Structures |  The internal data structures are handled using a few different techniques.  If the OneParseJsonAtATime version is used, then the data structures exist as a single __gshared global variable.  Otherwise, these data structures are allocated on the function stack and a global TLS pointer is setup to point to this stack memory.
   Exceptions             | The parser passes the Exception up the stack to the caller where it can either throw it or pass it back to the caller

0. It supports Lenient JSON
   The user can set a flag at runtime to make the parser accept "lenient json":
    - Allows comments ('//' or '#' or '/* ... */')
    - Allows unquoted strings
    - Allows trailing comma after the last item in an array/object

   This option is implemented at runtime, meaning, it is not done through a template parameter.  This allows a program to support both strict and lenient json without needing to create 2 instances of the parser.  It was done this way because the extra instructions to support lenient json are so minimal that it makes sense to support both options at runtime.

0. Json File/Line/Column information is stored seperately from the values.

   This allows the compiler to pack the JSON values tightly together and allows the lin/column/fine information to be optional without wasting memory at runtime and without having to create multiple instances of the parser to support a template option.

0. Supports JSON with multiple roots.

    The "parseJsonValues" function will return an array of Json values instead of just a single Json value with the "parseJson" function.

0. Templates have been placed strategically to minimize template bloat.
0. Supports a version called "OneParseJsonAtATime" that allows the parser to take advantage of shared globals. In the default version, the parser memory is managed by a single TLS pointer.  This pointer will be setup to point to any buffer provided by the user (meaning a user can pass in stack or heap memory).  Using the "OneParseJsonAtATime" version gives about a 30% speed boost when processing json in memory.
0. Unlike std.json, this parser will accept numbers that that have any number of decimal digits or exponent digits making it fully JSON compliant.

Design
---
This parser is implemented as a state machine.  The characters represent transitions and the various states include
"RootState"
"ObjectKeyState"
"ObjectValueState"
"ObjectCommaState"
etc...

TODO
---
Add support for UTF(16/32)(LE/BE)
    I may support these extra encodings through templates. Most applications will only need to support UTF-8, so having to create more instances to support more encodings may be an acceptable trade-off.
Store JSON value locations in a separate data structure to prevent wasteful use of memory








