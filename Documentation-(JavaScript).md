> ### Quick navigation:
> * [How to use colori](#how-to-use-colorijs)
> * [Create a color](#create-a-color)
> * [Express a color in different formats](#express-a-color-in-different-formats)
> * [Modify a color](#modify-a-color)
>     * [change](#change)
>     * [replace, scale](#replace-scale)
>     * [darken, lighten, desaturate, saturate](#darken-lighten-desaturate-saturate)
>     * [greyscale / grayscale](#greyscale--grayscale)
>     * [complement, negative / invert](#complement-negative--invert)
>     * [blend](#blend)
> * [Compare two colors](#compare-two-colors)
>     * [contrast](#contrast)

* * *

**colori.js** is a JavaScript module to convert a color into its different CSS-supported formats (RGB, HSL, HWB), and to manipulate colors with some useful functions (blend two colors, calculate their contrast, etc.).

(Note: _**colori**_ means _**colors**_ in Italian. The singular is _**colore**_.)

## How to use colori.js

You need to download the file colori.js, then just import it into your JavaScript code like this:

```javascript
import Colore from 'colori.js';
```

You can replace `Colore` by any other name you want to give to the class. Remember this any time you read `Colore` on this page.

## Create a color

To be able to use colori.js's functions, you need to create a `Colore`\-type object:

```javascript
const rosso = new Colore('red');
```

```javascript
rosso == {
  "r": 1,
  "g": 0,
  "b": 0,
  "a": 1,
  "h": 0,
  "s": 1,
  "l": 0.5,
  "w": 0,
  "bk": 0,
  "ciel": 0.5429173546502365,
  "ciea": 80.81243175889557,
  "cieb": 69.8850744848609,
  "ciec": 106.83900393835908,
  "cieh": 0.11347954138219268,
  "name": "red"
}
```

The parameter in `new Colore(parameter)` must be a string in a supported format [according to the CSS specification about color formats](https://drafts.csswg.org/css-color/#colorunits).

The `Colore`\-type object thus created stores 15 properties from its color. Each numerical value of these properties (except `ciea`, `cieb` and `ciec`) is clamped to the \[0, 1\] interval.

*   The `r`, `g` and `b` properties are the red, blue and green values of the color, when it's expressed in RGB format. These values are usually given by a number between 0 and 255 or a percentage.
*   The `h` property is the hue of the color, when it's expressed in HSL or HWB format. This value is an angle, usually given in degrees (from 0 to 360), gradians (from 0 to 400), radians (from 0 to 2π) or turns (from 0 to 1).
*   The `s` and `l` properties are the saturation and luminosity values of the color, when it's expressed in HSL format. These values are usually given as percentages.
*   The `w` and `bk` properties are the whiteness and blackness values of the color, when it's expressed in HWB format. These values are usually given as percentages.
*   The `a` property is the opacity of the color. This value is usually given in the \[0, 1\] interval or as a percentage.
*   The `ciel` property is the luminosity value of the color in [the Lab or LCh color space](https://en.wikipedia.org/wiki/CIELAB_color_space). This value is usually given in the \[0, 1\] interval or as a percentage. The specification allows values greater than 1 (or 100%) for compatibility with the HDR standard.
*   The `ciea` and `cieb` properties are the values of the color on the "a" and "b" axes of [the Lab color space](https://en.wikipedia.org/wiki/CIELAB_color_space). They can be equal to any numerical value, but they are usually contained in the \[-160, 160\] interval.
*   The `ciec` property is the chroma value of the color in [the LCh color space](https://en.wikipedia.org/wiki/CIELAB_color_space). It can be equal to any positive numerical value, but it is usually contained in the \[0, 230\] interval.
*   The `cieh` property is the hue of the color in [the LCh color space](https://en.wikipedia.org/wiki/CIELAB_color_space). This value is an angle, usually given in degrees (from 0 to 360), gradians (from 0 to 400), radians (from 0 to 2π) or turns (from 0 to 1). It is similar to the `h` property from HSL, but its value is defined in a slightly different way.
*   The `name` property is the name of the color, if it's among the [named colors in the CSS spec](https://drafts.csswg.org/css-color/#named-colors). Otherwise, `name == null`.

## Express a color in different formats

You can get the string containing the expression of the color in the desired format by using the `hex`, `rgb` and `hsl` properties:

```javascript
rosso.hex == '#ff0000'
rosso.rgb == 'rgb(255, 0, 0)'
rosso.hsl == 'hsl(0, 100%, 50%)'
rosso.hwb == 'hwb(0 0% 0%)'
rosso.lab == 'lab(54% 81 70)'
rosso.lch == 'lch(54% 107 41)'
```

Transparent colors (`a < 1`) are supported too:

```javascript
const colore = new Colore('rgb(147 28 45 / .3)');
```

```javascript
colore.hex == '#931c2d4d'
colore.rgb == 'rgb(147, 28, 45, 0.3)'
colore.hsl == 'hsl(351, 68%, 34%, 0.3)'
colore.hwb == 'hwb(351 11% 42% / 0.3)'
colore.lab == 'lab(33% 49 23 / 0.3)'
colore.lch == 'lch(33% 54 25 / 0.3)'
```

The `hex`, `rgb`, `hsl`, `hwb`, `lab` and `lch` properties don't display opacity when it's equal to 1. If you want to display it anyway, you can use the `hexa`, `rgba`, `hsla`, `hwba`, `laba` and `lcha` properties:

```javascript
rosso.hex == '#ff0000'
rosso.hexa == '#ff0000ff'

rosso.rgb == 'rgb(255, 0, 0)'
rosso.rgba == 'rgba(255, 0, 0, 1)'

rosso.hsl == 'hsl(0, 100%, 50%)'
rosso.hsla == 'hsla(0, 100%, 50%, 1)'

rosso.hwb == 'hwb(0 0% 0%)'
rosso.hwba == 'hwb(0 0% 0% / 1)'

rosso.lab == 'lab(54% 81 70)'
rosso.laba == 'lab(54% 81 70 / 1)'

rosso.lch == 'lch(54% 107 41)'
rosso.lcha == 'lch(54% 107 41 / 1)'
```

## Modify a color

### `change`

The `change` method can modify any property from a color, and then gives you a new `Colore`\-type object whose properties have all been recalculated taking the change into account. For example, to reduce luminosity `l` by 10%:

```javascript
const nuovoColore = rosso.change('l', '-10%');
```

```javascript
rosso.hsl == 'hsl(0, 100%, 50%)'
nuovoColore.hsl == 'hsl(0, 100%, 40%)'
```

To replace the chosen value instead of adding it (for example, to set luminosity to 35% instead of increasing it by 35%), you can add `{replace: true}` as the third parameter:

```javascript
const nuovoColore = rosso.change('l', '35%', {replace: true});
```

```javascript
rosso.hsl == 'hsl(0, 100%, 50%)'
nuovoColore.hsl == 'hsl(0, 100%, 35%)'
```

* * *

### `replace`, `scale`

The `replace` method is identical to the `change` method with option `{replace: true}` :

```javascript
const nuovoColore = rosso.replace('l', '20%');
```

```javascript
rosso.hsl == 'hsl(0, 100%, 50%)'
nuovoColore.hsl == 'hsl(0, 100%, 20%)'
```

The `scale` method replaces the given property by a percentage of its initial value. In other words, it multiplies the value by the given percentage :

```javascript
const nuovoColore = rosso.scale('l', '20%');
```

```javascript
rosso.hsl == 'hsl(0, 100%, 50%)'
nuovoColore.hsl == 'hsl(0, 100%, 10%)'
```

* * *

### `darken`, `lighten`, `desaturate`, `saturate`

Multiple functions are available to simplify the use of `change`. For example, to lower luminosity by 10% relative to its current value, you can use `darken`:

```javascript
const nuovoColore = rosso.darken('10%');
```

```javascript
rosso.hsl == 'hsl(0, 100%, 50%)'
nuovoColore.hsl == 'hsl(0, 100%, 45%)'
```

If you want to lower luminosity by 10% of its absolute value instead, you can add the `{scale: false}` option:

```javascript
const nuovoColore = rosso.darken('10%', {scale: false});
```

```javascript
rosso.hsl == 'hsl(0, 100%, 50%)'
nuovoColore.hsl == 'hsl(0, 100%, 40%)'
```

Here is a list of other functions that work exactly like `darken`:

*   `darken`, to decrease luminosity
*   `lighten`, to increase luminosity,
*   `desaturate`, to decrease saturation
*   `saturate`, to increase saturation

* * *

### `greyscale` / `grayscale`

The `greyscale` (or `grayscale`) method returns a grey color with the same luminosity as the initial color. It is equivalent to `desaturate('100%')` :

```javascript
const nuovoColore = rosso.greyscale();
```

```javascript
rosso.hsl == 'hsl(0, 100%, 50%)'
nuovoColore.hsl == 'hsl(0, 0%, 50%)'
```

* * *

### `complement`, `negative` / `invert`

The `complement` (or `invert`) method computes the complementary color of a color, and the `negative` method computes the inverse color of a color:

```javascript
const rosa = new Colore('pink');
const complementare = rosa.complement();
const negativo = rosa.negative();
```

```javascript
rosa.rgb == 'rgb(255, 192, 203)'
complementare.rgb == 'rgb(194, 255, 245)'
negativo.rgb == 'rgb(0, 63, 52)'
```

* * *

### `blend`

The static method `blend` from class `Colore` blends two colors: pass it one opaque `Colore`\-type object (`a == 1`) and one transparent `Colore`\-type object (order doesn't matter), and `blend` will give you the color obtained by overlaying the transparent color over the opaque one:

```javascript
const trasparente = new Colore('rgba(255, 255, 255, .5)');
const opaco = new Colore('rgb(0, 0, 0)');
const fusione = Colore.blend(trasparente, opaco);
```

```javascript
fusione.rgb == 'rgb(128, 128, 128)'
```

You can also use `blend` as a non-static method by applying it directly to one of the two colors you want to blend. `colore1.blend(colore2)` is equivalent to `Colore.blend(colore1, colore2)` :

```javascript
const fusione = opaco.blend(trasparente);
```

```javascript
fusione.rgb == 'rgb(128, 128, 128)'
```

The non-static method can take a second optional argument, used as the opacity of the second color. Thus, `colore1.blend(colore2, .5)` is equivalent to `Colore.blend(colore1, colore2.replace('a', '.5'))`.

## Compare two colors

### `contrast`

To calculate the contrast between two colors, for example to check if it passes the [WCAG 2.0 guidelines](https://www.w3.org/TR/WCAG20/#visual-audio-contrast-contrast), you can use static method `contrast`:

```javascript
const bianco = new Colore('white');
const nero = new Colore('black');
```

```javascript
Colore.contrast(nero, bianco) == 21
```

You can also use `contrast` as a non-static method by applying it directly to one of the two colors you want to compare. `colore1.contrast(colore2)` is equivalent to `Colore.contrast(colore1, colore2)` :

```javascript
nero.contrast(bianco) == 21
```

The `contrastedText` method tells you if black or white text would have better contast on a colored background:

```javascript
const sfondo = new Colore('darkred');
```

```javascript
sfondo.contrastedText() == 'white'
```

The `luminance` method gives the relative luminance of the color, [as defined by W3C](https://www.w3.org/TR/WCAG20-TECHS/G18.html#G18-procedure) and used in the calculation of contrast:

```javascript
sfondo.luminance() == 0.05488967453113127
```