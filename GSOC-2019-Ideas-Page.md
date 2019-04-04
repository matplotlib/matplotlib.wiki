# Matplotlib Ideas Page
This is just a starting point. Your own ideas are most welcome. Please questions on [gitter](https://gitter.im/matplotlib/matplotlib?utm_source=share-link&utm_medium=link&utm_campaign=share-link)

We are under the NumFocus umbrella, so please check [their offical gsoc page](https://github.com/numfocus/gsoc) for information on how to apply. We are not requiring a pull request to apply. 

## Improved Matplotlib pass through in GeoPandas

[GeoPandas](http://geopandas.org/) allows users to work with geospatial data in Python by providing geospatial operations in Pandas and a high-level interface to multiple geometries to shapely. It also facilitates exploratory visualization of geospatial data via descartes and matplotlib. 

The visualization interface in geopandas is currently on the rough side; it generates simple polygon based maps that are inconsistent in terms of supporting matplotlib features such as color mapping and color bars. 

| **Intensity** | **Involves** | **Mentors**                           |
| ------------- | ------------ | ------------------------------------- |
| Intermediate  | Python, GIS  | [@story645](https://github.com/jorisvandenbossche), [@jorisvandenbossche](https://github.com/jorisvandenbossche), [@phobson](https://github.com/phobson) |

**Technical details**
This work will likely mostly be a matter of diagnosing failure points in the geopandas imshow and integrating support for features supported by matplotlib. For example:

- fixing support for [color mapping](https://github.com/geopandas/geopandas/issues/869)
- adding support for [colorbar arguments](https://paper.dropbox.com/doc/Matplotlib-Ideas-Page--AZ~p44NEyfyedhMQQ89WggWYAQ-zMfdeMS0Valmbjir1N5qU)
- customized legend markers for distinguishing points, lines and  polygons. 
- support choropleth with column with missing values
- other new [plotting](https://github.com/geopandas/geopandas/labels/plotting) features

This project is in collaboration with geopandas, and it’s expected that tasks will also be solicited from them. There is also room for collaboration with [Pysal](https://github.com/pysal/pysal/wiki/Google-Summer-of-Code-2019#geovisualization-module) 

**Open Source Development Experience**
This project involves experience with Python, understanding of matplotlib’s API, and understanding of geospatial data analysis and visualization. 

