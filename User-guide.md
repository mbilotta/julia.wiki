## Basic concepts

Every single image created with Julia comes from the combination of 4 essential elements plus an optional one:

* *Number factory* and its parameters.
* *Formula* and its parameters.
* *Representation* and its parameters.
* *Rectangle* in the complex plane.
* *Julia set point c<sub>0</sub>* (optional element).

The first three in the list are called *plugins*. Their purpose is already explained in the [README](https://github.com/mbilotta/julia#pluggable-architecture).

Specifying point c<sub>0</sub> will switch from *Mandelbrot set* iteration to *Julia set* iteration for that formula. This should be possible with every formula available to Julia. You should always be able to generate one Mandelbrot set and infinitely many Julia sets regardless of which formula you choose to iterate.

When you run Julia you see a separate window with controls grouped in collapsible panels. That is called *control window*. As you may guess, each group corresponds to an item in the above list, in the same order. You may not see the panel for c<sub>0</sub> because it needs to be explicitly activated by checking *Enabled* in the *Julia set point* menu of the control window.

So, lastly, every image comes from the user entering a certain amount of parameters of various types: integer, real, enumerative, boolean; there are parameters for setting specific colors and parameters that set a *color gradient*.

Given the possibly high number of parameters involved, a combination of values that would result in an appealing image could be hard to find. That's the reason why plugins must provide the user at least one *hint* for each parameter. A special hint is the *default value* that is used as initial value for the parameter. It must always be provided.