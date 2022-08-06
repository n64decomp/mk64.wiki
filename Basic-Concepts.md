# Basic Concepts

#### Definitions
* `Jump/Branch/Function` - Tells the cpu to execute instructions somewhere else and come back here when done.`
* `Hexadecimal` - A [numbering system](https://en.wikipedia.org/wiki/Hexadecimal) just like decimal (also called base-ten) or roman numerals. An easy method for programmers and computers to understand each other which groups/separates bytes of information in a readable format. Representing information as decimal results in an unreadable mess.
* `s32/word/int` - A size of data represented as 32 bits or 4 bytes: `0x00000001`. It consists of eight digits.
* `s16/half-word/short` - A size of data represented as 16 bits or 2 bytes: `0x0001`. It consists of four digits.
* `s8/byte/char` - A size of data represented as 8 bits or 1 byte: `0x01`. It consists of four digits.

## Addresses
Computers use addresses to jump through code. This works similar to finding a house using its address. Except, that reaching the house is nearly instantaneous and it only contains more instructions and jumps or some data such as a texture or a text string. Also, when finished with the house, you travel back to the previous destination which may have some left-over instructions or more jumps. You can imagine this quickly becoming a spaghetti monster jumping all over the place.

A typical N64 address: `0x8029E158`

Addresses start at `0x80000000` and as you create code, data, and the like, it will just add onto this base number.

```
s32 a_value = 2;
s32 b_value = 7;
```
Might compile a_value to `0x80000004` and b_value to `0x80000008`. At anytime if you manually wrote:
```
print(0x80000004); // or
print(a_value);
```
Both would output `2`. This allows some trickery. Such as pointer math: `print(0x800000004 + 0x80000004)` would output `7`.

Addresses generally count up by fours: `0x4, 0x8, 0xC, 0x10, 0x14, etc.`

It does not when working with s8 and s16 integer types. An s32 or int always takes up eight digits: `00000001`
```
s32 a = 1;
print(a);
```
Will output `1` but if you opened the program in a hexadecimal file you will notice that its written to disc as `0x00000001`

An s16 looks like: `0x0001` an s8 looks like: `0x01`.

Data can take up tonnes of space:
```
Texture a_texture[] = {
  0x01, 0x0A, 0xAA, 0x34, 0x23, // Imagine five-hundred lines of this
};
```
The address of this could extend from `0x80000100` to `0x800000534`. However, you would not see `0x80000533`. The compiler generally aligns objects to 4, 8, or C. With the exception being when you're working with s16 and s8. If you have:
```
s16 a = 3;
s32 b = 5;
```
You might expect to see this: `000300000005` or `0x0003 0x00000005` But actually, it will be this:
```
0003000000000005 or 0x0003 0x0000 0x00000005
```
Of course, if you program two s16's then the blank `0x0000` will be filled. The maximum size of an s8 is 0xFF or 255. Trying to write an s8 higher than its supposed may crash the program as it might try to write onto the next variable.  

The googles may do a better job of explaining addresses and pointers too. However, this explanation is written with the N64 specifically in-mind.