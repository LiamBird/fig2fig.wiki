The `Bibliography` class is for entering the details of the article and different samples tested. 

The example shown uses data from D. Cheng _et al_,. _Carbon_ **154**, 58, (2019): 10.1016/j.carbon.2019.07.094

To use the `Bibliography` GUI in a Jupyter notebook, copy the `Bibliography.py` file to the same directory as your Jupyter notebook, and use:

```
from Bibliography import Bibliography
bib = Bibliography()
bib.tab
```

# Save and Reload
In the **Save and Reload** tab, you can either Create new data, or Reload previous data. Clicking the button opens a file explorer where you can select or create a new folder:

![image](https://github.com/user-attachments/assets/93a93113-2a33-4b36-ac83-6f2c252b6815)

**Figure 1**: Bibliography interface: the ‘save and reload’ tab

On clicking 'confirm', the selected directory is shown to the right of the 'confirm' button. 

# Article details
In the **Article details** tab, you can enter information to identify the article. The 'Optional label' is mostly for the user's convenience, but also helps differentiate between articles with the same first author name and publication year:

![image](https://github.com/user-attachments/assets/db61986e-a5e9-45de-bf8c-1ddf58126978)
** Figure 2**: Bibliography interface: the ‘article details’ tab

On clicking 'Save article details', the time of data saving is displayed next to the button to provide confirmation (here and for later tabs)

# Host
3.	Details of the carbon host matrix are entered where available. Different host matrices can be entered in the accordion at the bottom of the tab (see Fig. 3b). (here, differentiated by carbon type and by sulfur loading (wt%)). To ensure consistency and for convenience, common values can be entered in the fields at the top (here, the carbon source, sulfur loading method, conductive additive, binder, and electrode solvent), and copied into the corresponding fields for all of the accordion entries by clicking ‘update common’ (see Fig. 3a). 

![image](https://github.com/user-attachments/assets/2580f63a-9a86-48d0-be92-27bcf61de7be)

**Figure 3a**: Bibliography interface: the ‘Host’ tab showing fields for entry of parameters with values common to all reported hosts

![image](https://github.com/user-attachments/assets/1ab8d5c1-e421-45f5-8a45-f380e8a07d68)

**Figure 3b**: Host tab, showing accordion for entry of multiple host types expanded

# Electrochemistry

Details of the electrochemical testing parameters are entered where available. Text fields left empty (e.g. ‘Separator type’) and numerical fields set to 0 (e.g. ‘E/S ratio (µL/g)) are treated as missing data. 

![image](https://github.com/user-attachments/assets/5ec017dd-cc49-4ecd-a1c3-3433c0552747)

**Figure 4** Bibliography interface, showing the ‘Electrolyte’ tab

# Sulfur XRD
A qualitative estimate of the presence of crystalline S8 following sulfur loading is recorded. If XRD data is provided for a host matrix, the checkbox in the left column is marked as ‘True’, and if the XRD data shows visually apparent S8 peaks, the checkbox in the right column is also marked as ‘True’; if the XRD spectrum shows no visible S8 peaks, the checkbox in the right column is unchecked (‘False’). If no XRD spectrum is shown for a given host matrix, the checkbox in the left column is unchecked (‘None’). 

![image](https://github.com/user-attachments/assets/02617d56-fb1b-4ab6-bf7d-b47de0532148)

**Figure 5**: Bibliography interface, showing the 'Sulfur XRD' tab




