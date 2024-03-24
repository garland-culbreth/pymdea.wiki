This page is a how-to guide for performing a DEA analysis.

# High-level procedure
 
 1. Load your data into the `data` variable. For testing, the `sample_data` function can be used to generate a random walk.
 2. Choose the number of stripes to apply, and the interval (slice) over which to fit.  
 3. Run!  
 4. Adjust `number_of_stripes` and slicing indexes, `fit_start` and `fit_stop`, and re-run, as necessary.  

# What DEA produces

A progress bar will display progress and time elapsed/remaining. On completion, two figures will be drawn with the results:

   - One will be of $S(l)$ vs. $ln(l)$, with the slope fit overlaid. This is the main result.
   - The other will be a display of the two possible values for $\mu$, drawn on a graph of the analytical behavior of $\delta$ vs. $\mu$. This is to help you determine which $\mu$ value is right.

Interpretation of results has [its own page](https://github.com/garland-culbreth/Diffusion-Entropy-Analysis/wiki/Interpreting-Results).

# Methodological considerations

## Choosing number of stripes

Run a few initial tests with different values. e.g. 10, 50, 100. If there is significant disagreement in the scalings measured, vary about those trial numbers. The correct number of stripes to use is that number such that when varied up or down a little, the scaling does not change.

Rigorous rules for this are still being developed.

## Choosing fit interval

In the result figure, if the results are good, there will be a region in the loglog figure that appears linear. You want the fit interval to line up with this region. $S(l)$ is logged in calculation, $l$ is logged by the scale of the plot. The fitting function accounts for this.