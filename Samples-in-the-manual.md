* a new stereo high res sample: 96kHz/24bits, thinking right now about drums
* add loop points to some samples so this makes sense in sampler opcodes like loscil3
* replace kickroll.wav as it is a bad stereo sample
This new sample will have qualities to better explain the examples of the manual, like for example the MS opcodes.
Problem with kickroll.wav is that it is 'just not stereo enough'
We are thinking about a drum solo of 2 or 3 seconds in 96kHz/24 bit- a real High resolution sample
but are not sure how that turns out in the 44.1 kHz environment of all our examples....
Then we should resample to the standard of all examples (= 44.1 kHz) so that this stereo sample can be used.

`bbcuts.csd`
`filelen.csd`
`filenchnls.csd`
`ftchnls.csd`
`ftsr.csd`
`loscil.csd`
`loscil3.csd`
`loscilx.csd`
`lposcilsa.csd`
`lposcilsa2.csd`
`nsamp.csd`
`pconvolve.csd`
`sndwarpst.csd`
`soundin.csd`
`vdelayxs.csd`
`vdelayxws.csd`

* request for a modern drum loop. What is wrong with the present one?
* look into sample with more noise and reverb so to de-noise it with GEN43 and pvstencil
* add good samples for use in lpslot and lpinterp examples
* Richard: Mary.wav is not normalized, dull, and have 1 second of silence before it begins - should be edited or replaced
* Richard: We need a file that plays a melody or a scale - I have share oboeScale.aif (mono) and oboeScaleS.aif (stereo) for your consideration





