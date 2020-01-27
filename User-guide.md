## Basic concepts

Every single image created with Julia comes from the combination of 4 essential elements plus an optional one:

* *Number factory* and its parameters.
* *Formula* and its parameters.
* *Representation* and its parameters.
* *Rectangle* in the complex plane.
* *Julia set point c<sub>0</sub>* (optional element).

Specifying point c<sub>0</sub> will switch from *Mandelbrot set* iteration to *Julia set* iteration for that formula. This should be possible with every formula available to Julia. You should always be able to generate one Mandelbrot set and infinitely many Julia sets regardless of which formula you choose to iterate.

