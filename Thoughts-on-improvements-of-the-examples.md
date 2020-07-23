* crossfm:
(menno):i have always kept the sr at 44100, CD quality, but that was years ago.
I think it might be a good idea to change that to sr = 96000 in case of aliasing. In that case i think it might be worth to add a comment why this sr is so high.
I mean, 44100 runs on every laptop everywhere, but if you add a comment why you want to do it differently then everybody can understand-
(tgrey):in my local clone of the git repo, the example for crossfm is different than what shows on the manual page... and it runs at 48000.  i think we should try to make examples 44100 as much as possible going forward, but we need to be careful changing examples historically.

* loscilx
(menno): loscilx has extreme kr values, but, at the time, i did not want to touch much on already existing examples out of respect for the creator
How can we deal with this?
(tgrey): Perhaps we wrap the parts that need to be at that rate in a udo with setksmps=1?  if it's even needed... will take a look too.

* (tgrey):The part about "i did not want to touch much on already existing examples out of respect for the creator" warrant's it's own discussion.  I'm of the mind that for this effort any creators of examples that would like to keep work in the manual can be contributing to this effort with us, otherwise we should feel empowered to make changes as needed.  Thoughts?
(menno): some of those examples are untouched as the creator is no longer alive or is also the creator of the opcode in this example itself...first of all, they should just work out of box, that' s for sure. 

* FLTK is no longer available on the Mac. We should think, in case of examples that need to use frontends, how to resolve that
(tgrey): call me label crazy, but i think FLTK should get a label and we can identify them and replace them too. ;)(menno): there are quite a few FLTK opcodes in the manual, we should decide if they are deprecated or not and move them over to that section of the manual

* we should take care of not uploading too much samples, as the manual might become a big downloads. Also, using the same set of samples shows better what is happening in the simple example. For musical examples, this might be different, but then that sample should be available in the examples folder
(tgrey): agreed, i feel like we should include some caveats that musical examples are single file and within a rough time limit.  for example, as much as i love electric priest, that's very long for an example.  maybe we could take an excerpt?(menno): excerpt is fine, but we should as permission to do so from the creator of that piece. And add a comment that it IS an excerpt. Better is to have musical examples that are not part of anything, so we won' t have to chase people that are gone for over 20 years...

* same header for all the examples?
 sr = ?
 kr = ?
 nchnls = 2
 0dbfs  = 1
(tgrey): i think all of these could be guides for future examples, but we should be very careful if we change any existing examples.  iirc some opcodes don't respect 0dbfs.  so again, there may be exceptions, but targeting 1 for most examples seems logical too.  I think sr=44100 is logical for compatibility.
(tgrey): kr or ksmps?  personally i've found myself using the latter more.  i like it because it allows krate to scale automatically with sr if it's adjusted for a different user for whatever reason.(menno): +1