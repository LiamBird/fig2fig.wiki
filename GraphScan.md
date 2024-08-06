The `GraphScan` class is for inferring numerical data from graphical figures, and directly linking the datasets to the parameters input using the `Bibliography` class.

The example shown uses data from D. Cheng et al,. Carbon 154, 58, (2019): 10.1016/j.carbon.2019.07.094

To use the `GraphScan` GUI in a Jupyter notebook, first follow the [instructions](https://github.com/LiamBird/fig2fig/wiki/Bibliography) to enter the article details using the `Bibliography` GUI. Copy the `GraphScan.py` file to the same directory as your Jupyter notebook, and use:

```
from GraphScan import GraphScan
gs = GraphScan()
gs.tab
```

# Load data
The GraphScan GUI can be used to create new data, or re-load previously-entered data. Previously entered data for each graph image is stored in a series of numpy files in a subdirectory with the same name as the corresponding image. 

![image](https://github.com/user-attachments/assets/5a71032a-ede3-43a7-aa29-048a432576c0)

**Figure 6**: GraphScan interface, showing the 'Load data' tab

# Axis limits
The image is loaded as an array, with its scales corresponding to pixels. To link the pixel size to the measured values, the user enters the minimum and maximum x and y values displayed on the graph (Fig. 7a). 

**In general**: where the graph is inside a solid box, the solid axes are continuous throughout their corresponding row/ column. As shown in Fig. S7b, summation of the RGB array over rows/ columns identifies the axes as sharp inflection points. The left/ right or top/ bottom axes can be identified as maxima either side of the image mid-point (shown by dotted and dashed lines in Fig. 7b). 

In exceptional cases: where the graph does not have upper and right axes (Fig S7c i) or a graph feature is parallel to the upper axis (Fig S7 cii), the method shown in Fig S7 b fails. Here, the ‘manually select area’ button in the GUI may be used, with the user clicking and dragging to select the graph area corresponding to the entered axis limits. 
After clicking confirm, these axis limits and identified edges are applied to the image (see Fig. S8). 
