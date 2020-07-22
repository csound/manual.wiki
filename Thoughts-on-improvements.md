* i have always kept the sr at 44100, CD quality, but that was years ago.
I think it might be a good idea to change that to sr = 96000 in case of aliasing. In that case i think it might be worth to add a comment why this sr is so high.
I mean, 44100 runs on every laptop everywhere, but if you add a comment why you want to do it differently then everybody can understand-

* loscilx has extreme kr values, but, at the time, i did not want to touch much on already existing examples out of respect for the creator
How can we deal with this?

* FLTK is no longer available on the Mac. We should think, in case of examples that need to use frontends, how to resolve that

* we should take care of not uploading too much samples, as the manual might become a big downloads. Also, using the same set of samples shows better what is happening in the simple example. For musical examples, this might be different, but then that sample should be available in the examples folder

* same header for all the examples?
 sr = ?
 kr = ?
 nchnls = 2
 0dbfs  = 1