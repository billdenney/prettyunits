# Color definition (like RGB) to a name

Color definition (like RGB) to a name

## Usage

``` r
pretty_color(color)

pretty_colour(color)
```

## Arguments

- color:

  A scalar color that is usable as an input to
  [`col2rgb()`](https://rdrr.io/r/grDevices/col2rgb.html) (assumed to be
  in the sRGB color space).

## Value

A character string that is the closest named colors to the input color.
The output will have an attribute of alternate color names (named
"alt").
