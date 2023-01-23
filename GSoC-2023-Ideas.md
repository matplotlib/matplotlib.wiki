# Matplotlib GSoC 2023 Ideas

## Bivariate Colormaps

Sometimes there are additional pieces of information that we would like to be able to represent in plots.

In particular, this may include representing the phase and magnitude of an image with complex (a + bi) values (or any other similar pair of numbers).

Related Issues/Prs: [#4369](https://github.com/matplotlib/matplotlib/issues/4369), [#8738](https://github.com/matplotlib/matplotlib/issues/8738), [#14168](https://github.com/matplotlib/matplotlib/issues/14168), [#18809](https://github.com/matplotlib/matplotlib/issues/18809)

## Improve Test Image Infrastructure

The test images represent a large portion of the Matplotlib git repository (and especially make updating the images challenging/have increased long term cost, resulting in additional development effort being spent)

Related Issues/Prs: [#5329](https://github.com/matplotlib/matplotlib/issues/5329), [#16447](https://github.com/matplotlib/matplotlib/issues/16447), [#11732](https://github.com/matplotlib/matplotlib/pull/11732), [#17434](https://github.com/matplotlib/matplotlib/pull/17434), [#17557](https://github.com/matplotlib/matplotlib/pull/17557)

## Improved Custom Hatch Patterns

Hatching adds patterns on top of patches used in Matplotlib Artists.
These hatch patterns make things like bar graphs differentiable even when represented in Black and White or for colorblind readers.

Some fields additionally have standardized hatch patterns which are not available in Matplotlib by default.

Extending the current hatch patterns to allow registering custom hatch patterns would benefit users in such fields.

Related Issues/Prs: [topic: hatch](https://github.com/matplotlib/matplotlib/labels/topic%3A%20hatch), particularly [#20690](https://github.com/matplotlib/matplotlib/issues/20690), [#20029](https://github.com/matplotlib/matplotlib/issues/20029)

## Improvements to MathTeX support

Representing text, and in particular mathematical expressions using LaTeX, are key parts of Matplotlib.
This project is less about a single major contribution and more about smaller contributions which add up to much better support for MathTeX overall.

Related Issues/Prs: [topic: text/mathtex](https://github.com/matplotlib/matplotlib/labels/topic%3A%20text%2Fmathtext)