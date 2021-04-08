# Summer of Code project ideas

## text/font handling

Matplotlib's font handling is at the core of the library and was among the first code written (and pre-dates some modern font formats).  There is room for major improvement on the output side:

- Change postscript output to use the same mechanism as PDF and SVG, which
  allows text to be editable after export.
   - Related issues: [#131](https://github.com/matplotlib/matplotlib/issues/131), [#11233](https://github.com/matplotlib/matplotlib/issues/11233)
- Font subsetting in matplotlib. Currently all the PDFs and SVGs generated
    embed the entire font within them, subsetting is a way to just embed the glyphs
    required from the font files.
  - Related issues: [#12636](https://github.com/matplotlib/matplotlib/issues/12636)

Currently Matplotlib only support using one font at a time, if a given glyph does not exist in that font it will not be rendered even if there are other fonts on the system and known to Matplotlib that do have this glyph.

- Font fallback in matplotlib. Use the css-font fallback scheme to let user
   provide a list of (already-present) fonts 
   and render text-first instead of font-first. 
  - Related issues: [#18883](https://github.com/matplotlib/matplotlib/issues/18883), [#15260](https://github.com/matplotlib/matplotlib/issues/15260)

## user-supplied fonts for mathtext

Typesetting mathtext is a key feature of Matplotlib, however the user has limited control of the font.  We propose adding the ability Matplotlib to use user-provided fonts in a more convenient way. There are 2 ways to go about this:

 - (good) Add lualatex/xeetex like backends to work with extended DVI parser
 - (better) Add support to take font paths from user.
   (this will most probably require a working font-fallback idea, and may be taken as an extended goal for GSoC)

Related issues: [#2869](https://github.com/matplotlib/matplotlib/issues/2869)


## general mathtext work

As with the previous project the ability to typeset math is a key feature of Matplotilb and we have a number of outstanding issues. 

related issues: [text/mathtext tag](https://github.com/matplotlib/matplotlib/issues?q=is%3Aissue+is%3Aopen+label%3A%22topic%3A+text%2Fmathtext%22)


## Extensions to pytest-mpl

Image testing is a common tool for testing visualization libraries.  Matplotlib has an extensive test harness for this purpose and some of it has been pulled out into a pytest extension, however Matplotlib does not use pytest-mpl.  The proposed project is to move all of the functionality from Matplotilb's local test harness to pytest-mpl and have Matplotlib make use of pytest-mpl for running its tests. 

related issue: [#18168](https://github.com/matplotlib/matplotlib/issues/18168#issuecomment-671825627)


## image interpolation:
  - we currently rely on Agg to do image interpolation and resampling.  This has pretty signifcant limitations as Agg only works on numbers between 0 and 1.
  - project would consider re-implemmenting the sampling in python (numpy or using other image manipulation libraries) and/or our own C code.  
 - scope: 
    - well-defined as we have "working" implimentation to test against.  
    - could be partial (i.e. just impliment some of the more popular interpolation routines, and track to those when possible, and the old routines when not

## Collaborations with other projects:

### ipycanvas backend 

Continue implementation of a backend which directly outputs to an html5 canvas.

related issue: [ipycanvas/#179](https://github.com/martinRenou/ipycanvas/issues/179)

### improve integration with geopandas
Read about it on the [Geopandas GSOC page](https://github.com/geopandas/geopandas/wiki/Google-Summer-of-Code-2021#beautiful-maps-made-simple-a-static-plotting-project)

