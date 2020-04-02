## Summary

An ordered collection of `Grid` instances.

## Example

Creating a series from a list of several equal-shaped grids

    >>> from Termighty import Grid, Series
    >>> grids = [Grid.empty((5,5)) for i in range(10)]
    >>> series = Series(grids)
