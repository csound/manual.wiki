(Menno):
* **FLTK opcodes**:
1. ask Csound forum about present status of FLTK in Csound, also expected future status
2. if FLTK will no longer be a part of Csound --> change the 8 FLTK example in manual and move all FLTK opcodes to Deprecated Section
(427, 422, 414, 413, 371, 357, 313, 311, 304, 237, 210, 193)

* check for **low-hanging-fruit** and divide creation of examples among us?

*  discussion on **round, int**. Are there things not clear yet? If so, ask Csound forum for a decision

* check Dr.B remarks on wterrain2 and cntCreate. Just checked wterrain2 and i do not see the opcode in my build from October 15th. Regarding the cntCreate example, i copied it to a new issue so it won't get lost

* 460, 454, 453, 452, 440, 439, 206 not highlighted SOLVED< UPDATED PYGMENTS 

* Loris: yes in manual, no as opcode --> deprecated section! SOLVED-NOW IN HISTORICAL OPCODES

(tgrey):
1. project workflow feedback?
* 	useful, not useful?
* 	anything to add/change/delete if continuing to use it?

2. FLTK - can we finally come to an agreement, this seems to come up every discussion:
*	find all FLTK examples 
*	tag the examples
*	write replacement non FLTK examples
*	move old example.csd to example-FLTK.csd
*	wait for deprecation officially in core
*	all examples to delete are now easily identified by filename :)

3. long term batch changes:
*	who wants to participate, if anyone?
*	ksmps / kr
*	0dbfs
*	incorrect headers (for example, 20 opcodes output to oscil.wav)
*	any others?


***

**Meeting notes:**

_tgrey: long FLTK example = FLpanel-sensekey2.csd , realtime rendering manual examples (talk to the web ide guys about getting the ability to play examples in the web page), HDF5??read&write_

_Stefano: _

_Menno: Steven tied notes must be converted to a musical example_
