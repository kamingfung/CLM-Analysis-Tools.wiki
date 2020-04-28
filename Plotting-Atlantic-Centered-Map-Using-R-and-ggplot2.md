This is an example to plot a world map with Atlantic Centered Map Using R and ggplot2.

```{r}
# sourcing the library for plotting
library(ggplot2)

ggplot() + borders("world2") + coord_fixed(expand = FALSE) + theme_bw()
```

You can then add other geometry objects onto the maps.