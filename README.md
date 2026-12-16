<h2>Back to 70s: a generic-CP/M 8080-based computer emulator in a single web page.</h2>

<b>Back to 70s</b> emulates a generic 8080-based computer with a CP/M-alike operating system able to run <b>some</b> software in a single web page - so it's quite portable and usable on any platform (PCs/Macs/tablets/smartphones...)
It even comes with the iconic wooden frame that's so 70s!
A built-in assembler lets you edit and re-assemble the examples.
The CP/M system calls (BDOS) are handled in JavaScript, and there is a small A> prompt that understands DIR, CLS, VER and program names.

<h2>Disk features and user-provided software:</h2>
<li>You're able to use both floppy disks A: and B:</li>
<li>You're able to ADD files to both floppy disks unit (that is: you can <i>upload</i> your own programs (.COM) and generic files to a single disk.</li>
<li>You can insert a blank B: disk available and use it as a data disk</li>
<br />

<img width="2064" height="2622" alt="Back to 70s CPM 8080 Computer Emulator" src="Back to 70s CPM 8080 Computer Emulator v. 0.2.png" />

<h2>Tested software disks and files</h2>
Still work in progress on this side - a full list with URLs and compatibility notes will follow.

As of today, I've been successfully testing:
<li><b>MBASIC.COM 5.21</b>: can you really think of a CP/M machine without this BASIC interpreter? (http://www.retroarchive.org/cpm/lang/Mbasic.com)</li>
<li><b>Zork 1</b>: the classic adventure (https://electrickery.hosting.philpem.me.uk/comp/trs80-4p/trs80Archives_cpm/zork188c.zip)</li>
<li>Most of the programs in the <b>CP/M User Group (CPMUG) archive</b> have been tested <i></i>and they're a lot!</i>  (https://www.s100computers.com/Software%20Folder/Programs%20Archive%20Store/CPMUGFiles%20Contents.htm)</li>
<li><b>StarTrek.BAS</b> (yes, the original game, see CPMUG)</li>
<li><b>Othello</b> - both .COM and .BAS (see CPMUG)</li>
<li>Almost all of <b>David Ahl Disk #3 Basic game listings</b> (https://deramp.com/downloads/altair/software/icom_floppy/FD3812/Creative%20Computing%20Games%20Disk%203/BASICGAMES3-8IN-SSSD.DSK)</li>

<h2>References</h2>
<li>The original Digital Research CP/M Reference Guide https://www.cpm.z80.de/manuals/SC-CPM.pdf</li>
<li>A partial list of CP/M Computers in UK https://www.retrocompute.co.uk/list-of-cpm-computers/</li>
<li>Wikipedia CP/M page, what else? https://en.wikipedia.org/wiki/CP/M</li>

<h2>Note:</h2>
Part of the code has been created by Claude: it helped <b>a lot</b> with the first attempt at building an 8080 emulator and sort out most BDOS and CP/M basic stuff.
I've been <del>tweaking</del> playing with it a lot and I'm still working for an optimal result with both emulation and speed.

<h2>Disclaimer:</h2>
All trademarks, service marks, and trade names mentioned on this site are the property of their respective owners.
It goes the very same as with any vintage computer project: study, reseaarch, preservation and knowledge are the final goal.
