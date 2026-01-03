# SVG support

This library supports:
* px, pt, cm, mm, on, and % units. See also [units support](https://fxsvgimage.sourceforge.io/articles/article_units.html)
* filters. See also [filters support](https://fxsvgimage.sourceforge.io/articles/article_filters.html)
* clip paths and masks. See also [clipPath support](https://fxsvgimage.sourceforge.io/articles/article_clippath.html)
* linear and radial gradients. See also [Gradients support](https://fxsvgimage.sourceforge.io/articles/article_gradients.html)
* the style element. See also [support for styles specified in the style element](https://fxsvgimage.sourceforge.io/articles/article_styling.html#support_for_styles_specified_in_the_style_element)
* rect, circle, ellipse, path, polygon, polyline, line, image, text, tspan elements. See also [SVG shapes support](https://fxsvgimage.sourceforge.io/articles/article_shapes.html)
* the symbol element. See also [symbol element support](https://fxsvgimage.sourceforge.io/articles/article_symbol.html)
* the use element. See also [use element support](https://fxsvgimage.sourceforge.io/articles/article_use.html)
* fill, stroke, style, class attributes. See also [svg styling support](https://fxsvgimage.sourceforge.io/articles/article_styling.html)
* transform attributes. See also [svg transform support](https://fxsvgimage.sourceforge.io/articles/article_transform.html)
* animations. See also [svg animations support](https://fxsvgimage.sourceforge.io/articles/article_animations.html)
* The viewport on the SVG root. See also [SVG root support](https://fxsvgimage.sourceforge.io/articles/article_svg.html)
Note that the support is mainly for SVG 1.1, but some SVG 1.2 constructs are also supported.

## Limitations
* Radial gradients which use absolute values for their definitions do not work correctly for the moment
* Some filters are not handled