# Changelog

## prettyunits (development version)

- Add `"q"`, `"r"`, `"R"`, `"Q"` prefix from
  [BIPM](https://www.bipm.org) to
  [`pretty_num()`](http://r-lib.github.io/prettyunits/dev/reference/pretty_num.md)
  ([\#41](https://github.com/r-lib/prettyunits/issues/41),
  [@cregouby](https://github.com/cregouby))

## prettyunits 1.2.0

CRAN release: 2023-09-24

- New
  [`pretty_num()`](http://r-lib.github.io/prettyunits/dev/reference/pretty_num.md)
  function with all the [BIPM](https://www.bipm.org) agreed unit prefix
  ([\#26](https://github.com/r-lib/prettyunits/issues/26),
  [@cregouby](https://github.com/cregouby)).

- New
  [`pretty_round()`](http://r-lib.github.io/prettyunits/dev/reference/pretty_round.md)
  and
  [`pretty_signif()`](http://r-lib.github.io/prettyunits/dev/reference/pretty_signif.md)
  functions preserve the requested number of digits as character strings
  ([\#14](https://github.com/r-lib/prettyunits/issues/14),
  [@billdenney](https://github.com/billdenney)).

- New
  [`pretty_p_value()`](http://r-lib.github.io/prettyunits/dev/reference/pretty_p_value.md)
  function to convert p-values to character strings where small values
  are shown like “\<0.0001”
  ([\#13](https://github.com/r-lib/prettyunits/issues/13),
  [@billdenney](https://github.com/billdenney)).

- New
  [`pretty_color()`](http://r-lib.github.io/prettyunits/dev/reference/pretty_color.md)
  functionm converts a color to a named color
  ([\#12](https://github.com/r-lib/prettyunits/issues/12),
  [@billdenney](https://github.com/billdenney)).

## prettyunits 1.1.1

CRAN release: 2020-01-24

- Fix spurious zero fractions in
  [`pretty_bytes()`](http://r-lib.github.io/prettyunits/dev/reference/pretty_bytes.md)
  when formatting vectors of sizes
  ([\#23](https://github.com/r-lib/prettyunits/issues/23)).

## prettyunits 1.1.0

CRAN release: 2020-01-09

- [`pretty_dt()`](http://r-lib.github.io/prettyunits/dev/reference/pretty_dt.md),
  [`pretty_ms()`](http://r-lib.github.io/prettyunits/dev/reference/pretty_ms.md)
  and
  [`pretty_sec()`](http://r-lib.github.io/prettyunits/dev/reference/pretty_sec.md)
  now handle `NA` values properly, and return `NA_character_` for them
  ([\#10](https://github.com/r-lib/prettyunits/issues/10),
  [@petermeissner](https://github.com/petermeissner)).

- [`pretty_bytes()`](http://r-lib.github.io/prettyunits/dev/reference/pretty_bytes.md)
  now formats quantities just below the units better. E.g. 1MB - 1B is
  formatted as `"1 MB"` instead of `"1000 kB"`
  ([\#18](https://github.com/r-lib/prettyunits/issues/18)).

- [`pretty_bytes()`](http://r-lib.github.io/prettyunits/dev/reference/pretty_bytes.md)
  now has multiple styles. In particular, a fixed width style is useful
  for progress bars. Another style avoids the left-padding with spaces.

- The new low level
  [`compute_bytes()`](http://r-lib.github.io/prettyunits/dev/reference/pretty_bytes.md)
  function can be used to create custom formatters for bytes.

## prettyunits 1.0.2

CRAN release: 2015-07-13

- [`pretty_bytes()`](http://r-lib.github.io/prettyunits/dev/reference/pretty_bytes.md)
  always uses two fraction digits for non-integers. This looks nicer in
  a progress bar, as the width of string does not change so much.

## prettyunits 1.0.1

First version with a NEWS file.

- Get rid of `R CMD check` notes.

## prettyunits 1.0.0

CRAN release: 2014-10-13

Last version without a NEWS file.
