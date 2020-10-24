# The basics

* **examples should just work out of box.** 
 
(tgrey):The part about "i did not want to touch much on already existing examples out of respect for the creator" warrant's it's own discussion.  I'm of the mind that for this effort any creators of examples that would like to keep work in the manual can be contributing to this effort with us, otherwise we should feel empowered to make changes as needed.
(menno)Caveat: some of those examples are untouched as the creator is no longer alive or is also the creator of the opcode in this example itself.

* **all examples should work from the terminal** 

on the 3 main platform OSX, Windows and Linux

* **in principle, same header for all the examples**

    `sr = 44100`

    `ksmps = 32`

    `nchnls = 2`

    `0dbfs  = 1`

all of these could be guides for future examples, but we should be very careful if we change any existing examples.  iirc some opcodes don't respect 0dbfs.  There may be exceptions: soem examples require sr = 96000 in case of aliasing. In that case i think it might be worth to add a comment why this sr is so high. AND we need to be careful changing examples historically. AND Perhaps we wrap the parts that need to be at that rate in a udo with setksmps=1

* **Example filenames:**

 the filename are currently a suggestion, feel free to comment:
  If only one example file used:
*     opcodename.csd - the most basic display of the essence of the opcode. Why does this opcodes exist? Why is it different from other (similar) opcodes, who needs it?
  If there are multiple examples:
*     opcodename.csd - the most basic display of the essence of the opcode. Why does this opcodes exist? Why is it different from other (similar) opcodes, who needs it?
*     opcodename-advanced.csd - in what kind of situation/environment is the opcode needed? What is its interaction with other code?
*     opcodename-musical.csd - a cool musical gesture


***

***
# Further thoughts


* **FLTK is no longer available** on the Mac. FLTK should get a label so we can identify them and replace the examples (menno): there are quite a few FLTK opcodes in the manual, we could _at one point decide if they are deprecated or not_ and move them over to that section of the manual.  Lengthier discussions about FLTK here: https://github.com/csound/manual/wiki/FLTK-no-longer-supported-by-all-platforms--how-to-deal-with-it%3F

* what about **TCL/TK** (button,checkbox etc.)

* we should take care of **not uploading too much samples**, as the manual might become a big downloads. Also, using the same set of samples shows better what is happening in the simple example. For musical examples, this might be different, but then that sample should be available in the examples folder
(tgrey): agreed, i feel like we should include some caveats that musical examples are single file and within a rough time limit.  for example, as much as i love electric priest, that's very long for an example.  maybe we could take an excerpt?(menno): excerpt is fine, but we should as permission to do so from the creator of that piece. And add a comment that it IS an excerpt. Better is to have musical examples that are not part of anything, so we won' t have to chase people that are gone for over 20 years...



* send out **a message to the forum on a regular basis**, and to ask people to send in their reactions on existing, bad or missing examples or asking for musical examples

* Jacko opcodes should link to example at https://csound.com/manual/JackoOpcodes.html

* add a section of the manual that discusses the caveats of the frontends

* (Stefano) I also think would be better **to link same kind of opcode** to the same example with all the variants:

    `outq1, outq2, outq3, outq4`

    `ampdb, ampdbfs, db, dbamp, dbfsamp`

    `in32, inh, etc`

    `….`