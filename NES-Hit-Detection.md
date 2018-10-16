Many rumors will say that the NES Zapper determines hit detection based on knowing when the screen portion that contains the target is being drawn on the tv (using extremely tight timing) and detecting the actual scan line.

While some light guns may use this method, the NES Zapper has a very different method.

IF you've ever played Duck Hunt, you may have noticed the screen flash when you pull the trigger. This isn't a video effect to make it feel like you're shooting a gun. It's actually the hit detection system taking over.

Whenever you pull the trigger to shoot down one of those ducks, the NES will perform a couple simple steps.

Firstly, the screen is cleared and a black screen is presented.

Then, a white box will appear in the screen position that a target previously existed.
If the zapper is pointed at this target, it will sense the white light at this point and send a signal to the NES.
Since CRT's have a very stable response time, the console can use some tight timing to determine if a target was hit inside of an individual frame and then, based on which frame detected a hit, register the hit on the correct target. 

If there is more than one targets on the screen, the NES will repeat the process, displaying one target square at a time.