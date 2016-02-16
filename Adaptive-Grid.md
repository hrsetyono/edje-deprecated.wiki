Have you ever tried responsifying complex site? By "complex" I mean you need to adjust the media query every 50 pixels down or else the site breaks.

This is where **Adaptive Grid saves the day**.

Normally, the grid always be as wide as the screen. With adaptive enabled (in `_setting`), your site will have fixed-width until it reaches the next breakpoints.

Let's say the breakpoints are 1120px, 960px and 720px. When the screen reaches below 1120px, the grid will become fixed into 960px. After it reaches the last breakpoint, in this case 720px, the grid reverts back to normal.

Notes:

- The breakpoints are defined in the variable `$adaptive-breakpoints`, Make sure it's ordered **descendingly**.
