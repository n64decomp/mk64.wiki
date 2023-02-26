Segments can be very confusing especially for those with poor memory retention. As such, this page hopes to explain this in an easily refreshable manner.

* `Data` - Geometry, object models, animations, course paths, textures, audio, etc.
* `Displaylist`- A list of commands sent to the N64 graphics processor (rsp and rdp). Synonymous to a function or block of code.

All of these elements need to be loaded from the cartridge and placed into ram. The confusing part is how the game magically knows where to find this data on cartridge. In essence, it's very simple.

mk64 creates sixteen segments labelled 0x0 to 0xF.

The goal here is to eventually describe what's in each segment and where to find it in the code-base.

Seg | Desc
--- | ---
0 | General Purpose; contains the game code addressed as `0x80000000` ex `0x8029E158`
1 | ?
2 | Unknown data
3 | Common and Course Specific Textures loaded by func_8029E158. Sets data to segment F for extraction.
4 | Course meshes for collision and graphics
5 | Course Textures
6 | Course data overlay consisting of displaylists, textures, models, actor spawn locations, and path data.
7 | Unpacked displaylists which reference course mesh data.
8 | ?
9 | Course offsets for texture lists and a jump table consisting of segment 06 display list.
A | ?
B | ?
C | ?
D | ?
E | ?
F | Temporary buffer for course mesh MIO0 and packed dlists / Course collisions table (44 byte entries)