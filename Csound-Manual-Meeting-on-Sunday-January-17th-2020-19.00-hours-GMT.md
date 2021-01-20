1. review of committed examples to manual
  - possible release in a month or so, probably 2 months. Present condition of manual is ready to go.
  - hvs2 still has 2nd example FLTK. Shall we take that one out? _Menno makes a video on the workings and we will make a decision based on that._
  - about musical fof example: different section for musical examples, link to them a new folder: examples/musical-examples
  - addition of 2 stereo samples to examples folder: better left right sample and midside sample
2. how to deal with groups of opcodes and adding the same example to every member of this opcode, so that these opcodes can be compared
  - taking a "group" like floor/ceil/round in 1 example under their 3 names, so user can compare and make the right choice which opcode to pick. Same example gets the different names: floor.csd, ceil.csd and round.csd.
  - create a list of opcodes that are part of these groups
3. how to deal with musical examples
  - _tgrey adds new page in manual for these examples and add link from opcode to this musical example/musical_
4. future of Slack manual channel
  - _Kevin is now maintainer of the Slack channel._ What does this mean? Will other Csound channels be removed from Slack and #manual will be the only Slack Csound channel? 
  - How do we keep relations with the other #documentation from Discord? _Menno copypastes anything relevant that is mentioned in #documentation_
  - https://github.com/gogins/csound-extended-manual. _Contact Michael by Menno: what is going on? Information on his this is done and_
5. time for a new request for musical examples
  - after changes have been made with new section.
6. must the manual remain a 'scientific' model or can it - like FLOSS- show some unexpected examples as well
  - not a classroom tutorial, basic example, basic-advanced, or different same on the same level


**Immediate Todo List:**
1. 2 new opcodes and manual pages have been added
the 2 examples both use the virtual keyboard and thus FLTK. We should ask for clarity from the developers on how they stand regarding FLTK or else it is not needed to change all those examples...
this feels like mopping the floor with the crane open- like they say here :slightly_smiling_face: (edited) 
2. MidSide: Stefano created 2 wavs and 1 csd
I think the right place to put them is: mentioning MIdSide on the page https://csound.com/manual/SigmodPanspatl.html?
What about the UDO from Steven Yi?
OR: 2 new opcodes for midside encoding and decoding