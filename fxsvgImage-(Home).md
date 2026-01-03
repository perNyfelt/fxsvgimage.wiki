The fxsvgImage library allows to:
* Convert a SVG file to a JavaFX Node tree or an Image
* Convert a JavaFX Node tree to a SVG file


Note that contrary to other existing libraries, this library has no external dependencies (including Batik).

# SVG to JavaFX conversion usage
Main Article: [SVG to JavaFX conversion Usage](https://fxsvgimage.sourceforge.io/articles/article_usage.html)

The most simple way to use the library is just by calling one of the SVGLoader.load static methods. For example:
   SVGImage img = SVGLoader.load(<my SVG file>);
The SVGImage class is a JavaFX Group.

# JavaFX to svg conversion usage
Main Article: [JavaFX to svg conversion usage](https://fxsvgimage.sourceforge.io/articles/article_tosvgusage.html)

You use the library by calling the SVGConverter.convert methods. For example:
   SVGConverter converter = new SVGConverter();
   converter.convert(<my javaFX root>, <my SVG file>);

# Distribution
Main Article: [Distribution](https://fxsvgimage.sourceforge.io/articles/article_distrib.html)

# SVG support
Main Article: [SVG support](https://fxsvgimage.sourceforge.io/articles/article_support.html)

This library supports:
* px, pt, cm, mm, on, and % units. See also [units support](https://fxsvgimage.sourceforge.io/articles/article_units.html)
* filters. See also [filters support](https://fxsvgimage.sourceforge.io/articles/article_filters.html)
* clip paths. See also [clipPath support](https://fxsvgimage.sourceforge.io/articles/article_clippath.html)
* linear and radial gradients. See also [Gradients support](https://fxsvgimage.sourceforge.io/articles/article_gradients.html)
* the style element. See also [support for styles specified in the style element](https://fxsvgimage.sourceforge.io/articles/article_styling.html#support_for_styles_specified_in_the_style_element)
* rect, circle, ellipse, path, polygon, polyline, line, image, text, tspan elements. See also [SVG shapes support](https://fxsvgimage.sourceforge.io/articles/article_shapes.html)
* the symbol element. See also [symbol element support](https://fxsvgimage.sourceforge.io/articles/article_symbol.html)
* the use element. See also [use element support](https://fxsvgimage.sourceforge.io/articles/article_use.html)
* fill, stroke, style, class attributes. See also [svg styling support](https://fxsvgimage.sourceforge.io/articles/article_styling.html)
* transform attributes. See also [svg transform support](https://fxsvgimage.sourceforge.io/articles/article_transform.html)
* animations. See also [svg animations support](https://fxsvgimage.sourceforge.io/articles/article_animations.html)
* The viewport on the SVG root. See also [SVG root support](https://fxsvgimage.sourceforge.io/articles/article_svg.html)

# Built-in browser
Main Article: [Browser](https://fxsvgimage.sourceforge.io/articles/article_browser.html)

You can start the built-in browser by double-clicking on the fxsvgBrowser.jar jar file.

# License
Main Article: [License](https://fxsvgimage.sourceforge.io/articles/article_license.html)

# History
Main Article: [Release history](https://fxsvgimage.sourceforge.io/articles/article_history.html)
