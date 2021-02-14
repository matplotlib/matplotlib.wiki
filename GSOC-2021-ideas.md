# Summer of Code project ideas
- last years gsoc https://github.com/matplotlib/matplotlib/projects/12
- (TH) extensions on pytest-mpl inspired from https://github.com/matplotlib/matplotlib/issues/18168#issuecomment-671825627
- 3rd party package revamp
- mathtext overhaul
    - https://github.com/matplotlib/matplotlib/issues?q=is%3Aissue+is%3Aopen+label%3A%22topic%3A+text%2Fmathtext%22
- ipycanvas backend https://github.com/martinRenou/ipycanvas/issues/179
- text/font handling
    - Change postscript output to use the same mechanism as PDF and SVG, which
    allows text to be editable after export.
        - Related issues: [#131](https://github.com/matplotlib/matplotlib/issues/131), [#11233](https://github.com/matplotlib/matplotlib/issues/11233)
    - Font fallback in matplotlib. Use css-font fallback ideology to let user
    provide a list of (already-present) fonts (for non-shipped fonts, refer to 3rd idea),
    and render text-first route instead of font-first route. (a bit of surgery req.)
        - Related issues: [#18883](https://github.com/matplotlib/matplotlib/issues/18883), [#15260](https://github.com/matplotlib/matplotlib/issues/15260)
    - Font subsetting in matplotlib. Currently all the PDFs and SVGs generated
    embed the entire font within them, subsetting is a way to just embed the glyphs
    required from the font files.
      - Related issues: [#12636](https://github.com/matplotlib/matplotlib/issues/12636)
- mathtext
    - Allow mathtext in matplotlib to use user-provided font. There are 2 ways to go about this:
      - (good) Add lualatex/xeetex like backends to work with extended DVI parser
      - (better) Add support to take font paths from user.
      (this will most probably require a working font-fallback idea, and may be taken as an extended goal for GSoC)
      - Related issues: [#2869](https://github.com/matplotlib/matplotlib/issues/2869)

