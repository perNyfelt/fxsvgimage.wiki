Therere several ways to add styling to an element:
* By setting explicitly the value for styling attributes for an element. For example: `fill="red"`
* By setting the value for the style attribute for an element. For example: `style="fill: red;"`
* By setting the content for the style element. For example: `<style>.st0{fill: red;}</style>`

# Support for style attributes
The following [style attributes](https://www.w3.org/TR/SVG11/styling.html) elements are supported in the library:
* fill. See also [Gradients support](Gradients-support)
* stroke
* [stroke properties](Strokes-support)
* font-family
* font-size
* font-weight
* font-style
* text-decoration
* baseline-shift on tspan elements
* opacity
* fill-opacity
* style
* class
* clipPath
* filter: see [filters support](Filters-Support)
Note that the opacity and transform attributes are supported for all elements.

### Example
```xml
<svg xmlns:svg="http://www.w3.org/2000/svg" xmlns="http://www.w3.org/2000/svg"
     xmlns:xlink="http://www.w3.org/1999/xlink" width="200" height="200" viewBox="0 0 200 200">
   <g>
      <rect fill="red" width="100" height="100" x="50" y="50" />
   </g>
</svg>
```

## Support for styles specified within the style _attribute_
The following styles are supported within the [style attribute](https://www.w3.org/TR/SVG11/styling.html#StyleAttribute) :
* fill
* stroke
* [stroke properties](Strokes-support)
* font-family
* font-size
* font-weight
* font-style
* text-decoration
* opacity
* fill-opacity
* clipPath

### Example
```xml
<svg xmlns:svg="http://www.w3.org/2000/svg" xmlns="http://www.w3.org/2000/svg"
     xmlns:xlink="http://www.w3.org/1999/xlink" width="200" height="200" viewBox="0 0 200 200">
   <g>
      <rect style="fill:red;" width="100" height="100" x="50" y="50" />
   </g>
</svg>
```

## Support for styles specified in the style _element_
The following styles are supported within the rules specified in the [style element](https://www.w3.org/TR/SVG11/styling.html#StyleElement) , and can be accessed through the [class attribute](https://www.w3.org/TR/SVG11/styling.html#ClassAttribute) :
* fill
* stroke
* stroke-width
* stroke-dasharray
* font-family
* font-size
* font-weight
* font-style
* text-decoration
* opacity
* fill-opacity

### Example
```xml
<svg xmlns:svg="http://www.w3.org/2000/svg" xmlns="http://www.w3.org/2000/svg"
     xmlns:xlink="http://www.w3.org/1999/xlink" width="200" height="200" viewBox="0 0 200 200">
   <style>.st0{fill: red;}</style>
   <g>
      <rect class="st0" width="100" height="100" x="50" y="50" />
   </g>
</svg>
```