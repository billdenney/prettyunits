# Round a value to a defined number of digits printing out trailing zeros, if applicable

Round a value to a defined number of digits printing out trailing zeros,
if applicable

## Usage

``` r
pretty_round(x, digits = 0, sci_range = Inf, sci_sep = "e")
```

## Arguments

- x:

  The number to round.

- digits:

  integer indicating the number of decimal places.

- sci_range:

  See help for
  [`pretty_signif()`](http://r-lib.github.io/prettyunits/dev/reference/pretty_signif.md)
  (and you likely want to round with
  [`pretty_signif()`](http://r-lib.github.io/prettyunits/dev/reference/pretty_signif.md)
  if you want to use this argument).

- sci_sep:

  The separator to use for scientific notation strings (typically this
  will be either "e" or "x10^" for computer- or human-readable output).

## Value

A string with the value.

## Details

Values that are not standard numbers like `Inf`, `NA`, and `NaN` are
returned as `"Inf"`, `"NA"`, and `"NaN"`.

## See also

[`round()`](https://rdrr.io/r/base/Round.html),
[`pretty_signif()`](http://r-lib.github.io/prettyunits/dev/reference/pretty_signif.md).
