# JavaFX to svg conversion usage
You use the library by calling one of the convert methods of the [SVGConverter](https://fxsvgimage.sourceforge.io/javadoc/org/girod/javafx/svgimage/tosvg/SVGConverter.html) class.

For example:
   SVGConverter converter = new SVGConverter();
   converter.convert(<my JavaFX root>, <my SVG file>);
## Parameters
Main Article: [ConverterParameters](https://fxsvgimage.sourceforge.io/articles/article_parameters_1.html)

By default the width and the height of the resulting svg document are those of the root node bounds. However several parameters allow to configure the result. For example:
```java
   ConverterParameters params = new ConverterParameters();
   params.width = 150;
   params.height = 150;      
   SVGConverter converter = new SVGConverter();
   converter.convert(<my JavaFX root>, params, <my SVG file>);
```
## See also
[Convert to SVG](https://fxsvgimage.sourceforge.io/articles/article_tosvgconverter.html): This article presents the built-in browser