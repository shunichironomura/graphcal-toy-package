# graphcal-toy-package

A tiny public Graphcal package for package-manager end-to-end testing.

Package name: `graphcal_toy_units`

Example import from a dependent project:

```gcl
import toy_units.lib.{ one, scale_factor };
node result: Dimensionless = @one + @scale_factor;
```
