# Pretty formatting of time intervals (difftime objects)

Pretty formatting of time intervals (difftime objects)

## Usage

``` r
pretty_dt(dt, compact = FALSE)
```

## Arguments

- dt:

  A `difftime` object, a vector of time differences.

- compact:

  If true, then only the first non-zero unit is used. See examples
  below.

## Value

Character vector of formatted time intervals.

## See also

Other time:
[`pretty_ms()`](http://r-lib.github.io/prettyunits/dev/reference/pretty_ms.md),
[`pretty_sec()`](http://r-lib.github.io/prettyunits/dev/reference/pretty_sec.md)

## Examples

``` r
pretty_dt(as.difftime(1000, units = "secs"))
#> [1] "16m 40s"
pretty_dt(as.difftime(0, units = "secs"))
#> [1] "0ms"
```
