## Preparation
1. Edit the configuration file to point at the new Indonesian server
    * open <user home>/.qgis2/python/plugins/lifemapperTools/config/config.ini
    * change 2 lines starting with **ogc_service_url**, and **webservices_root** to:
        > ogc_service_url = http://frontpragma.cs.ui.ac.id/ogc
>         webservices_root = http://frontpragma.cs.ui.ac.id
1. Open QGIS 
1. Install plugin
    * Plugins (top menu) → Manage and Install Plugins …
    * Search for Lifemapper, select Lifemapper MacroEcology Range and Diversity Tools 
    * Click Install plugin
    * Copy sample data from the shared drive to the local drive
1. Sign in to Lifemapper
    * Lifemapper top menu option, choose Sign In
    * Create a user account by clicking the **sign up** link in the left of dialog to open a browser 
    * If you are a new user, the app will prompt you to create a new workspace - choose a local drive in the lab and  and create a new directory

## Species Distribution Modeling 

**Definitions (in this context)**
* **Algorithm** is the statistical procedure or method for calculating a model from data inputs 
* **Model** is a formula relating species data to environmental layerset 
* **Projection** is an application of the model onto an environmental layerset resulting in a raster map

1. To request an SDM experiment:
    * Choose Lifemapper (top menu) → LmSDM: Species Distribution Modeling
    * In the Perform a Lifemapper SDM Experiment dialog there are four sections:
        * Name and Description
        * Species Points 
        * Environmental Layer Set
        * Algorithm 
    * In the Species Points, type in the middle box to activate auto-complete and choose a species with some points. The Lifemapper Species point set id will be filled in.  
    * Click the **layerset** icon (it looks like a stack of papers) to the left of this box to populate the Environmental Layer Set drop-down box with layersets matching the projection of these point data. These data may be edited in QGIS then uploaded as your own point data set
    * Now the Environmental Layer Set box shows the public and (your) user layersets with a matching projection.  Users can upload their own layers, but we will choose from the existing public layersets
    * Modeling for ‘current’ occurrence data will use ‘current’ climate or other environmental data (i.e. Worldclim 1.4)
Models can be projected back onto the same current climate layerset and onto predicted future climate layersets (i.e. those produced by Global Climate Models, GCMs, for the International Panel on Climate Change)
Layersets must have layers with identical layer ‘types’ (elevation, temp, precipitation, etc) with the same value types (inches vs centimeters, etc) and value scale (0-1 vs 0-100, etc)
Algorithm  
Choose an algorithm 
Advanced tab: parameters (initially filled with defaults)
Click the Submit Exp button
List Experiments - for all user experiments/details, drill down for metadata 
Lifemapper (top menu) → LmSDM: Species Distribution Modeling → List Experiments
Choose experiment
Drill down to projections (final maps)
Click the Download link– this downloads the projection raster file into the experiment directory within your workspace directory, 
The projection is added to your canvas; choose symbolization by double clicking on the layer, then choosing:
Singleband layer
Calculate min/max 
Color interpolation, nice ramps
Dismiss all dialogs
Multi-species analyses - Range and Diversity 
Lifemapper (top menu) → LmRAD: Range and Diversity → List Experiments,
Select African_Mammals, click Get Grids button below
In Get Grids dialog …
Select Fifty_Five_Km_Grid, check that it says Stage=Calculate, Status=completed, then click Get Grid in the left column to download the grid into your workspace and add it to QGIS canvas
Click the ? button to display context-sensitive help
(Tip) If you dismiss this dialog, you can return to it by choosing the menu options LmRAD:Range and Diversity → Current Experiment →Access Grids
Select the Fifty_Five_Km_Grid  in the QGIS canvas, then Click the Get Statistics button 

Site based workflow (geospatial statistics, i.e. richness/diversity, displays (plot) linked with map 
In the PAM statistics dialog … 
Make sure Fifty_Five_Km_Grid  in the QGIS canvas is still the selected layer
Under original and randomized pams, select All pams
Choose the original pam: id xxx
Right of Statistics heading, check the Link Plot to Active Lyr box
Under Statistics heading select Site based 
In the drop down menu, select All Site-based stats
Finally, click View in table button to display a table of statistics 
Tips:
id xxx after each statistic name to indicate which PAM that statistic is tied to
The ? button displays a wealth of context sensitive help
Clicking inside the column selects it, clicking the column heading sorts the contents
Scroll to the right and select the columns by holding the control key, then first choosing (by clicking inside the column) meanproportionalrangesize (x axis), second proportionalspeciesdiversity (y axis)
Click the Scatter Plot button above the table
Dismiss the PAM statistics dialog
In the resulting Range Diversity Plot window … 
This is a site-based plot, so all points represent sites (cells) in the grid 
Choose the rectangular select icon at the bottom
Use the cursor to select sites in the plot
Check the map to see the location in the map of your selected sites
Dismiss the Range Diversity Plot
From the top menu, choose LmRAD:Range and Diversity → Current Grid → Statistics → Plots and Tables to get the Pam Statistics dialog again 
Click All pams in the left column, then click the Spatially View button to bring up more options (more info available from the help button)
Choose a field to classify the layer on, i.e. Species Richness, then click the Map It! Button
Look at the beautiful Species Richness layer just added
Dismiss the Pam Statistics dialog
In the QGIS canvas, double click the Species Richness layer just added
Click the Load Style button in the lower left of the dialog, navigate to the workshop directory in your workspace and choose africa_workshop.qml
Click Apply then look at the more beautiful map
Right click on the layer to Open Attribute Table
While the map shows one statistic, the attribute table has all statistics attached to the grid
Since all stats are available, you can reclassify on a different column, using the same style (colors).  Choose mntd (mean nearest taxon distance) and hit Apply (or Ok in some versions).  Now species less-closely related are warmer colors

Species based workflow (species statistics, i.e. mean proportional range size; displays map linked with phylogenetic tree)
In the PAM statistics dialog … 
Under original and randomized pams, select All pams
Choose the original pam: id xxx
Under Statistics heading select Species based 
In the drop down menu, select All Species-based stats
Click View in table button to display a table of statistics 
Scroll to the right and select the columns by holding the control key, then first choosing (by clicking inside the column) meanproportionalspeciesdiversity (x axis), second proportionalrangesize (y axis)
Click the Scatter Plot button above the table. Leave this Range Diversity Plot window open.
In the PAM statistics dialog, click the Tree View button to open the Phylo View window
Dismiss the PAM statistics dialog
In the Phylo View window
Use the L/R button (Load/Reload) to show the tree
Play with tree (move slowly to zoom in and out, left click to pan around).  Mouse works better than trackpad.
In the drop down menu at the lower right of the Phylo View dialog, start typing Microgale … and see that this is a ‘hint service’ which gives you options within this data, scroll in the drop down to choose the genus Microgale
Click the FC button (Find Clade) to the right of the drop down menu, then click the little < arrow button to the right of FC to bring up a Selected window with a listing of all the taxa within that clade.  
You can grab this window and ‘un-dock’ it or dock it.  
All of the taxa in this window are selected (in yellow).
Double click on a name to select a single taxa (in red) from the selected set.  
This will also zoom to the selected set in the Phylo View display
Next click the button MNTD, this calculates the Mean Nearest Taxon Distance for the selected species in the tree.  
The result shows in the text window to the right of the button.
This is same statistic for a custom set of species as the MNTD statistic calculated for each species in a cell in the grid that we mapped previously. 
Place the Range Diversity Plot window next to the Phylo View window for easier comparison
Click See Leaves in Plot in the Phylo View window to view these same selected species in the Range Diversity Plot
Drive the species selection from the plot to the tree by using the select rectangle on the plot (lower right icon in the dialog) to select a handful of species.  
The selected species in the plot will be highlighted (yellow) in the tree.  
Double click on a species in the Selected species window to zoom to see selected species in the tree
Calculate the MNTD for this new set of selected species.
Dismiss the Range Diversity Plot
Now we will use the tree to look at individual species ranges geographically.  Click the PAM (Presence Absence Matrix) button on the lower panel of the Phylo View window.  
Wait for the progress bar at the bottom to complete.  
A Coordinate Reference System Selector window may appear.  If so, choose Authority ID EPSG:3410 in the lower list
When it is finished a new layer called pam will be added to your QGIS canvas. This is the raw PAM data, i.e. calculated presence or absence for each species layer for every cell in the grid.
Using the Selected (species list) window, double click on a species to display the range of that species in the map. Double click on a couple of species (one at a time) to explore different ranges.  It may take a few seconds for each range to load; PAMs are very big!
Using the drop down box in the Phylo View window, choose a cool animal, like Panthera leo. 
Double click the resulting name in the Selected species window to zoom to that location in the tree AND show that species’ range!

 New experiment workflow 
Copy data from G drive to your local D drive.  Our sample data includes corrected range data from Nature Serve (pretty dirty geometry) and a phylogenetic tree for Oven Birds (Parulidae a New World Warbler family, not tasty fowl) and Treecreepers (family Certhiidae, tree climbing birds) from the Neo Tropics.
Select LmRAD:Range and Diversity → New Experiment 
In the New Range and Diversity Experiment dialog give your experiment a name.  QGIS will save your project with the same name.
Type 4326 (EPSG code for Geographic Coordinate System, Datum WGS 84) in the Define Experiment Projection box
Choose Add Tree and Local Species from the radio buttons on the right of the dialog, then click the OK button
In the Add Presence/Absence Layers dialog, with the Local tab at the top selected.  
Click the Browse button and navigate to and select the OvenBird.nhx file in the sample data.  
Click Convert to populate the layer_name column with all leaves in the tree
Click Browse (next to Add Layers), then navigate to and Select Folder Birds_for_the_NeoTropics.  
This will match the layer_name rows (tree leaves) with local layer files that have the same name.  
Leaves without matching layers will disappear from the table
Layers without matching leaves will not show up in the list
In the first row, populate each column …
Double click please select in the Presence Attribute column of the table.  Select PRESENCE from the list of all attributes in that layer. 
Double click in each of the following cells of the first row to populate:
Minimum Presence = 1
Maximum Presence = 2
Percent Presence = 25
For each column, right click on the top cell and choose Set All in this column to xxx where xxx is the value in the first row (i.e. PRESENCE, 1, 2, 25)
Click the Add to Experiment button
Click LmRAD:Range and Diversity → Current Experiment  → Access Grids  
Click OK on There are no Grids for this Experiment dialog
Click the Add Grid button on the resulting Experiment Grids dialog.
The Construct Macroecology Grid dialog will appear.
Dismiss the Experiment Grids dialog.
Activate your QGIS canvas and Add Vector Layer using the top icon on the left or the menu.  
Navigate to and Open NeoTropics_Mask.shp in the workshop data directory.
Choose the Select yellow square icon on the top to Select Features by area or single click  and click on the polygon displayed
Return to the Construct Macroecology Grid dialog, 
choose Use selected feature, auto-filling the extent and EPSG code
Choose Cell Shape = square
Enter the Cell Size in map units (decimal degrees for these data) – use 1
Enter a descriptive Grid Name (i.e. OneDegreeGridNeoTropics), then click OK
Return to LmRAD:Range and Diversity → Current Experiment  → Access Grids  
Select your newly constructed grid
Click Intersect & Calculate
Dismiss the resulting info dialog, check back later to explore your newly constructed PAM as in Steps 10 and 11 in this document.

Computational Biodiversity Workshop
Using Open Source GIS Tools
Mr. Jeff Cavner
Dr. Jorge Sóberon
Biodiversity Institute, University of Kansas
January 22, 2015

Introductions
Software preparation
Open QGIS 
Install plugin
Plugins (top menu) → Manage and Install Plugins …
Search for Lifemapper, select Lifemapper MacroEcology Range and Diversity Tools 
Click Install plugin
Copy sample data from the G: shared drive to the D: local drive
Sign in to Lifemapper
Lifemapper top menu option, choose Sign In
You will sign in as users Workshop1 to Workshop14, same password
Later, if you want to do your own, 
Click sign up button lower left of dialog to open a browser (http://www.lifemapper.org/signup)
Fill out form in browser, click Sign Up! button
Sign in (email inactive)
If you are a new user, the app will prompt you to create a new workspace - choose D:/ (local drive in the lab), and type a new directory; i.e. username_workspace
Species Distribution Modeling 
Definitions (in this context)
An Algorithm is the statistical procedure or method for calculating a model from data inputs 
A Model is a formula relating species data to environmental layerset 
A Projection is an application of the model onto an environmental layerset resulting in a raster map
Click Lifemapper (top menu) → LmSDM: Species Distribution Modeling
In the Perform a Lifemapper SDM Experiment dialog there are four sections:
Name and Description
Species  Points  
Search Lifemapper species points (populated by GBIF)
Type in the box to activate auto-complete and choose a species with some points.  The Lifemapper Species point set id will be filled in.  
Click the layerset icon to the left of this box to populate the Environmental Layer Set drop-down box with layersets matching the projection of these point data.
These data may be edited in QGIS then uploaded as your own point data set
Environmental Layer Set 
Shows public and (your) user layersets with the same EPSG 
Users can upload, but we will choose from existing public layersets
Modeling for ‘current’ occurrence data will use ‘current’ climate or other environmental data (i.e. Worldclim 1.4)
Models can be projected back onto the same current climate layerset and onto predicted future climate layersets (i.e. those produced by Global Climate Models, GCMs, for the International Panel on Climate Change)
Layersets must have layers with identical layer ‘types’ (elevation, temp, precipitation, etc) with the same value types (inches vs centimeters, etc) and value scale (0-1 vs 0-100, etc)
Algorithm  
Choose an algorithm 
Advanced tab: parameters (initially filled with defaults)
Click the Submit Exp button
List Experiments - for all user experiments/details, drill down for metadata 
Lifemapper (top menu) → LmSDM: Species Distribution Modeling → List Experiments
Choose experiment
Drill down to projections (final maps)
Click the Download link– this downloads the projection raster file into the experiment directory within your workspace directory, 
The projection is added to your canvas; choose symbolization by double clicking on the layer, then choosing:
Singleband layer
Calculate min/max 
Color interpolation, nice ramps
Dismiss all dialogs
Multi-species analyses - Range and Diversity 
Lifemapper (top menu) → LmRAD: Range and Diversity → List Experiments,
Select African_Mammals, click Get Grids button below
In Get Grids dialog …
Select Fifty_Five_Km_Grid, check that it says Stage=Calculate, Status=completed, then click Get Grid in the left column to download the grid into your workspace and add it to QGIS canvas
Click the ? button to display context-sensitive help
(Tip) If you dismiss this dialog, you can return to it by choosing the menu options LmRAD:Range and Diversity → Current Experiment →Access Grids
Select the Fifty_Five_Km_Grid  in the QGIS canvas, then Click the Get Statistics button 

Site based workflow (geospatial statistics, i.e. richness/diversity, displays (plot) linked with map 
In the PAM statistics dialog … 
Make sure Fifty_Five_Km_Grid  in the QGIS canvas is still the selected layer
Under original and randomized pams, select All pams
Choose the original pam: id xxx
Right of Statistics heading, check the Link Plot to Active Lyr box
Under Statistics heading select Site based 
In the drop down menu, select All Site-based stats
Finally, click View in table button to display a table of statistics 
Tips:
id xxx after each statistic name to indicate which PAM that statistic is tied to
The ? button displays a wealth of context sensitive help
Clicking inside the column selects it, clicking the column heading sorts the contents
Scroll to the right and select the columns by holding the control key, then first choosing (by clicking inside the column) meanproportionalrangesize (x axis), second proportionalspeciesdiversity (y axis)
Click the Scatter Plot button above the table
Dismiss the PAM statistics dialog
In the resulting Range Diversity Plot window … 
This is a site-based plot, so all points represent sites (cells) in the grid 
Choose the rectangular select icon at the bottom
Use the cursor to select sites in the plot
Check the map to see the location in the map of your selected sites
Dismiss the Range Diversity Plot
From the top menu, choose LmRAD:Range and Diversity → Current Grid → Statistics → Plots and Tables to get the Pam Statistics dialog again 
Click All pams in the left column, then click the Spatially View button to bring up more options (more info available from the help button)
Choose a field to classify the layer on, i.e. Species Richness, then click the Map It! Button
Look at the beautiful Species Richness layer just added
Dismiss the Pam Statistics dialog
In the QGIS canvas, double click the Species Richness layer just added
Click the Load Style button in the lower left of the dialog, navigate to the workshop directory in your workspace and choose africa_workshop.qml
Click Apply then look at the more beautiful map
Right click on the layer to Open Attribute Table
While the map shows one statistic, the attribute table has all statistics attached to the grid
Since all stats are available, you can reclassify on a different column, using the same style (colors).  Choose mntd (mean nearest taxon distance) and hit Apply (or Ok in some versions).  Now species less-closely related are warmer colors

Species based workflow (species statistics, i.e. mean proportional range size; displays map linked with phylogenetic tree)
In the PAM statistics dialog … 
Under original and randomized pams, select All pams
Choose the original pam: id xxx
Under Statistics heading select Species based 
In the drop down menu, select All Species-based stats
Click View in table button to display a table of statistics 
Scroll to the right and select the columns by holding the control key, then first choosing (by clicking inside the column) meanproportionalspeciesdiversity (x axis), second proportionalrangesize (y axis)
Click the Scatter Plot button above the table. Leave this Range Diversity Plot window open.
In the PAM statistics dialog, click the Tree View button to open the Phylo View window
Dismiss the PAM statistics dialog
In the Phylo View window
Use the L/R button (Load/Reload) to show the tree
Play with tree (move slowly to zoom in and out, left click to pan around).  Mouse works better than trackpad.
In the drop down menu at the lower right of the Phylo View dialog, start typing Microgale … and see that this is a ‘hint service’ which gives you options within this data, scroll in the drop down to choose the genus Microgale
Click the FC button (Find Clade) to the right of the drop down menu, then click the little < arrow button to the right of FC to bring up a Selected window with a listing of all the taxa within that clade.  
You can grab this window and ‘un-dock’ it or dock it.  
All of the taxa in this window are selected (in yellow).
Double click on a name to select a single taxa (in red) from the selected set.  
This will also zoom to the selected set in the Phylo View display
Next click the button MNTD, this calculates the Mean Nearest Taxon Distance for the selected species in the tree.  
The result shows in the text window to the right of the button.
This is same statistic for a custom set of species as the MNTD statistic calculated for each species in a cell in the grid that we mapped previously. 
Place the Range Diversity Plot window next to the Phylo View window for easier comparison
Click See Leaves in Plot in the Phylo View window to view these same selected species in the Range Diversity Plot
Drive the species selection from the plot to the tree by using the select rectangle on the plot (lower right icon in the dialog) to select a handful of species.  
The selected species in the plot will be highlighted (yellow) in the tree.  
Double click on a species in the Selected species window to zoom to see selected species in the tree
Calculate the MNTD for this new set of selected species.
Dismiss the Range Diversity Plot
Now we will use the tree to look at individual species ranges geographically.  Click the PAM (Presence Absence Matrix) button on the lower panel of the Phylo View window.  
Wait for the progress bar at the bottom to complete.  
A Coordinate Reference System Selector window may appear.  If so, choose Authority ID EPSG:3410 in the lower list
When it is finished a new layer called pam will be added to your QGIS canvas. This is the raw PAM data, i.e. calculated presence or absence for each species layer for every cell in the grid.
Using the Selected (species list) window, double click on a species to display the range of that species in the map. Double click on a couple of species (one at a time) to explore different ranges.  It may take a few seconds for each range to load; PAMs are very big!
Using the drop down box in the Phylo View window, choose a cool animal, like Panthera leo. 
Double click the resulting name in the Selected species window to zoom to that location in the tree AND show that species’ range!

 New experiment workflow 
Copy data from G drive to your local D drive.  Our sample data includes corrected range data from Nature Serve (pretty dirty geometry) and a phylogenetic tree for Oven Birds (Parulidae a New World Warbler family, not tasty fowl) and Treecreepers (family Certhiidae, tree climbing birds) from the Neo Tropics.
Select LmRAD:Range and Diversity → New Experiment 
In the New Range and Diversity Experiment dialog give your experiment a name.  QGIS will save your project with the same name.
Type 4326 (EPSG code for Geographic Coordinate System, Datum WGS 84) in the Define Experiment Projection box
Choose Add Tree and Local Species from the radio buttons on the right of the dialog, then click the OK button
In the Add Presence/Absence Layers dialog, with the Local tab at the top selected.  
Click the Browse button and navigate to and select the OvenBird.nhx file in the sample data.  
Click Convert to populate the layer_name column with all leaves in the tree
Click Browse (next to Add Layers), then navigate to and Select Folder Birds_for_the_NeoTropics.  
This will match the layer_name rows (tree leaves) with local layer files that have the same name.  
Leaves without matching layers will disappear from the table
Layers without matching leaves will not show up in the list
In the first row, populate each column …
Double click please select in the Presence Attribute column of the table.  Select PRESENCE from the list of all attributes in that layer. 
Double click in each of the following cells of the first row to populate:
Minimum Presence = 1
Maximum Presence = 2
Percent Presence = 25
For each column, right click on the top cell and choose Set All in this column to xxx where xxx is the value in the first row (i.e. PRESENCE, 1, 2, 25)
Click the Add to Experiment button
Click LmRAD:Range and Diversity → Current Experiment  → Access Grids  
Click OK on There are no Grids for this Experiment dialog
Click the Add Grid button on the resulting Experiment Grids dialog.
The Construct Macroecology Grid dialog will appear.
Dismiss the Experiment Grids dialog.
Activate your QGIS canvas and Add Vector Layer using the top icon on the left or the menu.  
Navigate to and Open NeoTropics_Mask.shp in the workshop data directory.
Choose the Select yellow square icon on the top to Select Features by area or single click  and click on the polygon displayed
Return to the Construct Macroecology Grid dialog, 
choose Use selected feature, auto-filling the extent and EPSG code
Choose Cell Shape = square
Enter the Cell Size in map units (decimal degrees for these data) – use 1
Enter a descriptive Grid Name (i.e. OneDegreeGridNeoTropics), then click OK
Return to LmRAD:Range and Diversity → Current Experiment  → Access Grids  
Select your newly constructed grid
Click Intersect & Calculate
Dismiss the resulting info dialog, check back later to explore your newly constructed PAM as in Steps 10 and 11 in this document.