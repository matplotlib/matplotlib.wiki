## Mentors

- [Hannah Aizenman](https://github.com/story645)
- [Elliott Sales de Andrade](https://github.com/QuLogic)
- [Kyle Sunden](https://github.com/ksunden)


## Project Ideas

This is just a starting point. Your own ideas are most welcome. Please ask questions and post proposals on https://discourse.matplotlib.org/

### Indirect Transforms 

| **Project Length** | **Intensity** | **Category**      | **Involves**                                    |
|--------------------|---------------|-------------------|-------------------------------------------------|
|      175-350 hours | medium        |  core development | creating new transform and refactoring code to use it |

This project involves factoring out the coordinate systems out of the Annotation API into a reusable positioning API. This would include factoring out Annotations support for relative positioning with respect to  base artist into something like `IndirectTransform(func: Callable[[], Transform])`. This would include a lot of work to then thread the use of the function and transform back into the annotation API, plus new documentation and examples of using the new transform. 


Related Issues/Prs: https://github.com/matplotlib/matplotlib/issues/22223#issuecomment-1011957191

#### Prerequisite Knowledge
- Python programming
- understanding of matplotlib's [transform machinery](https://matplotlib.org/devdocs/users/explain/artists/transforms_tutorial.html)

#### Expected outcomes
- new `IndirectTransform` transform + docs
- new internal function handling the coordinates dispatching found in annotation
- code refactor to make use of the API 

#### Notes
This project can be a medium to large project depending on the scope of work in the API building on this new functionality. 


### "overlay" layer API for interactive backends
| **Project Length** | **Intensity** | **Category**   | **Involves**                                    |
|--------------------|---------------|----------------|-------------------------------------------------|
|                    |                |               |  creating new API on the canvas                 |                                               |

Integrate "native" gui overlays into the backend API to allow cross hairs and similar. Potentially experiment with new scheme for passing things into the backend using dataclasses as entry point to using the pattern in the backend. 

Related Issues/Prs: [#30515](https://github.com/matplotlib/matplotlib/issues/30515)


#### Prerequisite Knowledge
- Python programming

#### Expected outcomes
-  new crosshair tool in addition to Pan and Zoom.

