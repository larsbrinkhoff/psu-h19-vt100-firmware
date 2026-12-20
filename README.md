Custom VT100 compatible firmware for the Heathkit H19 and Z19.  It was
written by Bryan Jensen, Doug Washabaugh, and Chuck Palmer at
Pennsylvania State University.

Also includes the original H19 firmware, and a Z19 monitor.

This was posted to the Society of Eight-Bit Heathkit Computerists
in December 2026.  https://groups.google.com/g/sebhc/c/ur0U-7PgQrM

---

Round about 1983 we wrote new firmware for our H19 and Z19 terminals
to make them work on DEC VMS operating system as a VT100.  I have the
files from that work, and a terminal that needs repairs.  It needs a
DECsystem 10 (or 20) for recompiling.  I do have one in the form of a
simh simulation.

The H19 software was developed for internal use at the PSU Engineering
Computer Lab, though one of the staff did distribute it, I don't know
how far it went.  And when I moved across the street to ARL I found
someone had it there, somehow.  Quite possibly because Chuck Palmer,
in the quote above, was an engineer there.  I called it V19 because I
needed a way to distinguish it from the VT100 (it has a 25 line screen
instead of 24 lines).

The readme file follows.

Files more or less dating from 1982 for my specific environment
in a lab running a DECsystem 10 KA10 processor.

INSTALL.TXT

        Instructions on programming the two 2732 EPROMs and modifying
        the H19 or Z19 jumpers on the PC board to support two 4K EPROMs.
        Each model of terminal board would require unique changes,
        schematics of your particular board are really useful.

OLD_H19.Z80

        Original H19 Terminal Firmware.  We bought the paper listing and
        typed it in, presumably we left out most comments.  As I remember
        it, we did burn this to EPROM and it did work.

VT100.RNO
VT100.MEM

        Full documentation on how the new firmware behaves.

VT100.Z80

        Source code for the new firmware

Z19MON.Z80
RAM.TXT

        Looks like a Z19 debugging program for loading and testing code.
        I don't remember how we developed the code.  Kind of looks like
        we added RAM to our development terminal, H19 itself has only
        256 bytes of RAM, barely enough for data, nothing for program

---

This is the actual PDP-10 that we used:
https://www.youtube.com/watch?v=Hm3UY1o7Bdo&t=10s

Downloading hex object code to the H19 (into RAM we added to the H19)
would have been through a serial port.

Any TOPS-10 or TOPS-20 system should be able to run the software, so
long as it has file transfer capability (which the real DEC machine
did not, ours did).  From the list above, "ka1050 TOPS-10 6.03a sim
KA10 1050" is very nearly an exact match.  If Compuserv were still
alive, with 3rd party software, the assembler should already be on it.

old_h19.z80 - Here is the source code for the original H19.  We typed
it in from the Heath Kit source listing we purchased (I still have the
paper listing).  We modified the source to account for the significant
differences in assembler syntax.  It appears to me Heath Kit used 8080
syntax and I used Z80 syntax for instructions.

vt100.mem vt100.rno - Documentation for our rewrite.  vt100.rno is of
course the DEC runoff document source, vt100.mem is the readable copy.

vt100.z80 vt100.intel - Here is our rewrite.  vt100.intel is the intel
format hex object code requiring 8 KB of EPROM (two 2732 EPROMs).

ram.txt z19mon.z80 - Finally, here is the code we ran out of EPROM on
the H19 to load firmware from the PDP-10 and do the usual - display
and set memory, set breakpoints.
