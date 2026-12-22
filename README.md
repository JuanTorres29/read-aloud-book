# From a PDF to a story read aloud

A picture book goes in as a PDF. A narrated video comes out, with every word lit in yellow as it is spoken.

**[Watch the sample](https://juantorres29.github.io/read-aloud-book/)** (50 seconds, with sound)

![A page of the sample, with one word lit](poster.jpg)

1. The program reads the PDF and finds where each word sits on the page.
2. It creates the narration, with pauses where a person would make them, and keeps the moment each word starts and ends.
3. It estimates how near each part of an illustration is, so the drawing can move a few pixels in depth.
4. It puts the pages on a table, turns them and renders a 1920 x 1080 MP4.

One command does all of it, in about a minute for this sample. Nothing is placed by hand.

To check the timing, a second speech model listened to the narration and said when each of the 95 words starts. The typical difference is 31 milliseconds, one frame of video, after removing that model's own constant delay.

Made with Python and Remotion. This repository holds the sample, not the code.

*The Tale of Peter Rabbit*, by Beatrix Potter (1902), is in the public domain. This is a technical sample, not connected with its publishers. The font is Goudy Bookletter 1911 (OFL). The page sound is by Kenney and the table by Poly Haven, both CC0.
