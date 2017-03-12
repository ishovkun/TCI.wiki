# The most basic example
In this section we provide the most simplistic example of TCI usage. We will be using TCI's trend feature to estimate the Young modulus and Poisson ratio of the rock from the geomechanical loading test.

## Evaluating Young's modulus
Plot the deviatoric stress SigD as a function of axial strain Ex. In order to select Ex as the x-coordinate click on the drop-down list in the options menu on the left-hand-side and select Ex as shown in figure.

<img src="leanote://file/getImage?fileId=587c058fa1f5da5a2200000a" width="300">

After the aforementioned actions the plot should look similarly to the following figure:

<img src="leanote://file/getImage?fileId=587c071da1f5da5a2200000b" width="600">

Now use the slider to zoom to a semi-liner interval of the data. It is recommended that Young's is measured on a part of the curve corresponding to unloading the sample. Now click the `Show trend` checkbox to fit a linear trend to the data. The plot now should look as follows:

<img src="leanote://file/getImage?fileId=587c096ea1f5da5a2200000e" width="600">

Take a look at the options widget. The `Trend` checkbox is checked and 
the widget shows two parameters: `Slope` and `Intersection`.
The value in the `Intersection` textbox is the value of Young modulus we were after because
$$ E = \frac{\partial \sigma_a} {\partial \varepsilon_a}$$

## Poisson ratio
In order to find the Poisson ratio of a rock, the user need to perform the actions similar to described in [previous section](#young). The only difference is that the user needs to plot the radial strain `Eya` or `Eyb` vs the axial strain `Ex` at the data range corresponding to the loading/unloading interval. The value of the sample's Poisson ratio is given by the slope because
$$ \nu = \frac{\partial \varepsilon_r}{\partial \varepsilon_a} $$
Make sure the selected range of data yields a physical value $0 < \nu < 0.5$.

