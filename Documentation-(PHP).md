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

**colori.php** is a PHP library to convert a color into its different CSS-supported formats (RGB, HSL, HWB), and to manipulate colors with some useful functions (blend two colors, calculate their contrast, etc.).

(Note: _**colori**_ means _**colors**_ in Italian. The singular is _**colore**_.)

## How to use colori.php

You need to download the file colori.php, then just import it into your PHP code like this:

```php
require_once 'colori.php';
```

The `colori.php` file starts with `class Couleur`. You can replace `Couleur` by any other name you want to give to the class. Remember this any time you read `Couleur` on this page.

(Note: _**couleur**_ means _**color**_ in French.)

## Create a color

To be able to use colori.php's functions, you need to create a `Couleur`\-type object:

```php
$rouge = new Couleur('red');
```

```php
$rouge == object(Couleur)[1]
  public 'r' => float 1
  public 'g' => float 0
  public 'b' => float 0
  public 'h' => float 0
  public 's' => float 1
  public 'l' => float 0.5
  public 'w' => float 0
  public 'bk' => float 0
  public 'a' => float 1
  public 'ciel' => float 0.5429173546502365
  public 'ciea' => float 80.81243175889557
  public 'cieb' => float 69.8850744848609
  public 'ciec' => float 106.83900393835908
  public 'cieh' => float 0.11347954138219268
  public 'name' => string 'red'
```

The parameter in `new Couleur($parametre)` must be a string in a supported format [according to the CSS specification about color formats](https://drafts.csswg.org/css-color/#colorunits).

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

You can get the string containing the expression of the color in the desired format by using the `hex()`, `rgb()` et `hsl()` methods:

```php
$rouge->hex() == '#ff0000'
$rouge->rgb() == 'rgb(255, 0, 0)'
$rouge->hsl() == 'hsl(0, 100%, 50%)'
$rouge->hwb() == 'hwb(0 0% 0%)'
$rouge->lab() == 'lab(54% 81 70)'
$rouge->lch() == 'lch(54% 107 41)'
```

Transparent colors (`a < 1`) are supported too:

```php
$couleur = new Couleur('rgb(147 28 45 / .3)');
```

```php
$couleur->hex() == '#931c2d4d'
$couleur->rgb() == 'rgb(147, 28, 45, 0.3)'
$couleur->hsl() == 'hsl(351, 68%, 34%, 0.3)'
$couleur->hwb() == 'hwb(351 11% 42% / 0.3)'
$couleur->lab() == 'lab(33% 49 23 / 0.3)'
$couleur->lch() == 'lch(33% 54 25 / 0.3)'
```

The `hex`, `rgb`, `hsl`, `hwb`, `lab` and `lch` properties don't display opacity when it's equal to 1. If you want to display it anyway, you can use the `hexa`, `rgba`, `hsla`, `hwba`, `laba` and `lcha` properties:

```php
$rouge->hex() == '#ff0000'
$rouge->hexa() == '#ff0000ff'

$rouge->rgb() == 'rgb(255, 0, 0)'
$rouge->rgba() == 'rgba(255, 0, 0, 1)'

$rouge->hsl() == 'hsl(0, 100%, 50%)'
$rouge->hsla() == 'hsla(0, 100%, 50%, 1)'

$rouge->hwb() == 'hwb(0 0% 0%)'
$rouge->hwba() == 'hwb(0 0% 0% / 1)'

$rouge->lab() == 'lab(54% 81 70)'
$rouge->laba() == 'lab(54% 81 70 / 1)'

$rouge->lch() == 'lch(54% 107 41)'
$rouge->lcha() == 'lch(54% 107 41 / 1)'
```

## Modify a color

### `change`

The `change` method can modify any property from a color, and then gives you a new `Colore`\-type object whose properties have all been recalculated taking the change into account. For example, to reduce luminosity `l` by 10%:

```php
$nouvelleCouleur = $rouge->change('l', '-10%');
```

```php
$rouge->hsl() == 'hsl(0, 100%, 50%)'
$nouvelleCouleur->hsl() == 'hsl(0, 100%, 40%)'
```

To replace the chosen value instead of adding it (for example, to set luminosity to 35% instead of increasing it by 35%), you can add `{replace: true}` as the third parameter:

```php
$nouvelleCouleur = $rouge->change('l', '35%', {replace: true});
```

```php
$rouge->hsl() == 'hsl(0, 100%, 50%)'
$nouvelleCouleur->hsl() == 'hsl(0, 100%, 35%)'
```

* * *

### `replace`, `scale`

The `replace` method is identical to the `change` method with option `{replace: true}` :

```php
$nouvelleCouleur = $rouge->replace('l', '20%');
```

```php
$rouge->hsl() == 'hsl(0, 100%, 50%)'
$nouvelleCouleur->hsl() == 'hsl(0, 100%, 20%)'
```

The `scale` method replaces the given property by a percentage of its initial value. In other words, it multiplies the value by the given percentage :

```php
$nouvelleCouleur = $rouge->scale('l', '20%');
```

```php
$rouge->hsl() == 'hsl(0, 100%, 50%)'
$nouvelleCouleur->hsl() == 'hsl(0, 100%, 10%)'
```

* * *

### `darken`, `lighten`, `desaturate`, `saturate`

Multiple functions are available to simplify the use of `change`. For example, to lower luminosity by 10% relative to its current value, you can use `darken`:

```php
$nouvelleCouleur = $rouge->darken('10%');
```

```php
$rouge->hsl() == 'hsl(0, 100%, 50%)'
$nouvelleCouleur->hsl() == 'hsl(0, 100%, 45%)'
```

If you want to lower luminosity by 10% of its absolute value instead, you can add the `{scale: false}` option:

```php
$nouvelleCouleur = $rouge->darken('10%', {scale: false});
```

```php
$rouge->hsl() == 'hsl(0, 100%, 50%)'
$nouvelleCouleur->hsl() == 'hsl(0, 100%, 40%)'
```

Here is a list of other functions that work exactly like `darken`:

*   `darken`, to decrease luminosity
*   `lighten`, to increase luminosity,
*   `desaturate`, to decrease saturation
*   `saturate`, to increase saturation

* * *

### `greyscale` / `grayscale`

The `greyscale` (or `grayscale`) method returns a grey color with the same luminosity as the initial color. It is equivalent to `desaturate('100%')` :

```php
$nouvelleCouleur = $rouge->greyscale();
```

```javascript
$rouge->hsl() == 'hsl(0, 100%, 50%)'
$nouvelleCouleur->hsl() == 'hsl(0, 0%, 50%)'
```

* * *

### `complement`, `negative` / `invert`

The `complement` (or `invert`) method computes the complementary color of a color, and the `negative` method computes the inverse color of a color:

```php
$rose = new Couleur('pink');
$complementaire = $rose->complement();
$negative = $rose->negative();
```

```php
$rose->rgb() == 'rgb(255, 192, 203)'
$complementare->rgb() == 'rgb(194, 255, 245)'
$negative->rgb() == 'rgb(0, 63, 52)'
```

* * *

### `blend`

The static method `blend` from class `Colore` blends two colors: pass it one opaque `Colore`\-type object (`a == 1`) and one transparent `Colore`\-type object (order doesn't matter), and `blend` will give you the color obtained by overlaying the transparent color over the opaque one:

```php
$transparente = new Couleur('rgba(255, 255, 255, .5)');
$opaque = new Couleur('rgb(0, 0, 0)');
$fusion = Couleur::blend($transparente, $opaque);
```

```php
$fusion->rgb() == 'rgb(128, 128, 128)'
```

## Compare two colors

### `contrast`

To calculate the contrast between two colors, for example to check if it passes the [WCAG 2.0 guidelines](https://www.w3.org/TR/WCAG20/#visual-audio-contrast-contrast), you can use static method `contrast`:

```php
$blanc = new Couleur('white');
$noir = new Couleur('black');
```

```php
Couleur::contrast($noir, $blanc) == 21
```

The `contrastedText` method tells you if black or white text would have better contast on a colored background:

```php
$fond = new Couleur('darkred');
```

```php
$fond->contrastedText() == 'white'
```

The `luminance` method gives the relative luminance of the color, [as defined by W3C](https://www.w3.org/TR/WCAG20-TECHS/G18.html#G18-procedure) and used in the calculation of contrast:

```php
$fond->luminance() == 0.05488967453113127
```