`GraphScan` can take a screenshotted graph from an article and infer the numerical values shown. It treats the screenshot as a (X x Y x 4) RGBA array. 



# Identifying axis limits

In general: where the graph is inside a solid box, the solid axes are continuous throughout their corresponding row/ column. As shown in Fig. A, summation of the RGB array over rows/ columns identifies the axes as sharp inflection points. The left/ right or top/ bottom axes can be identified as maxima either side of the image mid-point (shown by dotted and dashed lines in Fig. A). 

The left/ right or top/ bottom axes can be differentiated from each other as maxima either side of the image mid-point (shown by dotted and dashed lines in Fig. A). 

![image](https://github.com/user-attachments/assets/262f78ab-4882-4a34-bfdd-59765532ceb5)

**Figure A**: Schematic showing method of automatic axis identification for graph images with solid enclosing borders

In exceptional cases: where the graph does not have upper and right axes (Fig Ai) or a graph feature is parallel to the upper axis (Fig Aii), the method shown in Fig A fails. 
Here, the ‘manually select area’ button in the GUI may be used, with the user clicking and dragging to select the graph area corresponding to the entered axis limits (based on [this code](https://stackoverflow.com/a/12057517 )). 
After clicking confirm, these axis limits and identified edges are applied to the image. 

![image](https://github.com/user-attachments/assets/c1490771-ccd3-4b1d-91af-88408258e795)
Ai

![image](https://github.com/user-attachments/assets/8f463d63-d6aa-4bdb-bad2-8ceea28732c5)
Aii

Figure 7: Examples of images where automatic axis identification method fails. b) Graph without upper and right bounding box, from H. Köse, et al ([10.1016/j.synthmet.2020.116471](https://doi.org/10.1016/j.synthmet.2020.116471)) , c) graph with black horizontal data (here, Coulombic efficiency) from G. Li, et al [10.1038/ncomms10601](https://doi.org/10.1038/ncomms10601)).






# Scanning numerical values

## General example
![image](https://github.com/user-attachments/assets/2424f037-93f3-45ca-99ae-96dee5ef6a43)

## Monochrome example
![image](https://github.com/user-attachments/assets/64800f85-f556-471c-94e2-998babae8bb6)


