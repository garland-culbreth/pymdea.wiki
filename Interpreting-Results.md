# Fundamentals and notation

$\delta$ is the measured scaling of the time-series process.  

$\mu$ is a complexity index, defined as the power for the inter-event time distribution $1/\tau^{\mu}$ ($\tau$ being inter-event time).  

# Baselines for comparisons

For a totally random process, DEA yields $\delta = 0.5.$  

The closer $\delta$ is to 1, and the closer $\mu$ is to 2, the more complex the data-series is. Those are the critical values of $\delta$ and $\mu$.  

If $\delta < 0.5$, this usually means the time-series is not complex. At least, not in this sense. 

# Determining the correct $\mu$

Two ways of calculating $\mu$ are employed:  

 - For $1 < \mu < 2$: $\mu = 1 + \delta$.  
 - For $2 < \mu < 3$: $\mu = 1 + 1/\delta$.  

The correct calculation for $\mu$ varies. As rigorous rules for determining which is correct in what situation have yet to be laid down, both candidates are calculated and plotted so that the user may compare them. Typically the correct value for $\mu$ will lie along the line, as the line represents the theoretical relationship. If you already have an expectation for what range $\mu$ should be in, e.g. from theoretical arguments, use that.

The theoretical justifications for the two methods of deriving $\mu$ from the scaling $\delta$ are given in Section 3.2 of Scafetta, N., & Grigolini, P. ([2002](https://doi.org/10.1103/PhysRevE.66.036130)) and Section 3.1-3.2 of Grigolini, P., Palatella, L., & Raffaelli, G. ([2001](https://doi.org/10.1142/S0218348X01000865)).