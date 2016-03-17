## Sound

From experimentation, each HTML audio source can only be played once, even if referenced by multiple variables/playback functions.

The easiest work-around is to create a separate source HTML tag with unique id, up to the number of allowable simultaneous playbacks of that sound. When a sound is played, the particular source that is used is taken from an array (or array-like list) and the pointer is advanced 1. This means the most recently used source will be the last to be used again. As long as playback is stopped before being started again, the sound will play from the beginning. This puts a hard limit on the number of simultaneous playbacks of a given sound.