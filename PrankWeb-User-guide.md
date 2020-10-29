PrankWeb is a web-based application that allows to predict and visualize protein-ligand binding sites.
Furthermore, it allows to compare the location of predicted pockets with highly conserved areas as well as actual ligand binding sites.
All one needs to use PrankWeb is a device with a web-browser that supports WebGL.

## Specify what protein to analyze
There are two options to analyze a protein:
* PrankWeb can download it automatically from PDB database provided the protein identification code.
* A protein PDB file can be uploaded from user's computer. For description of PDB format, please see its [official documentation](http://www.wwpdb.org/documentation/file-format).

## Homology
Besides selecting what protein to analyze, one can also specify whether evolutionary conservation should be included in the prediction model by checking the *Run conservation analysis* checkbox.
Note that calculating conservation score for user-defined protein file can significantly increase the time of analysis unless you specify its PDB identification code or upload multiplesequence alignments for homology calculation.

There are three ways how to calculate the conservation score for the protein:
1. You can specify custom alignment file, using which PrankWeb will calculate the conservation score for your protein.
2. If you know the PDB code of you protein, you can specify in the the textbox and PrankWeb will calculate the homology from the alignment in HSSP database.
3. Fallback method: If any of the previous methods fails or neither pdb code nor the alignment file is specified, PrankWeb will calculate the conservation score automatically using alignment of similar proteins.

## Visualization
Once the protein visualization is loaded, three main panels appear: sequence visualization, structural visualization and the pocket panel.

[[images/prankweb-manual-00.png]]

### Structural visualization
The largest panel contains the three-dimensional visualization of the protein.

* By default, the protein surface is displayed, and individual pocket areas are highlighted with different colors. Ligands (if available) are displayed with yellow.
* If conservation is available, the protein atoms is colored with 11 shades of gray according to the conservation score of each residue. Darker color depicts higher conservation score.
* To switch between the views of the protein, use *Peptide visualisation* and *Pockets visualisation* selections at top of the pocket panel on the right.

### Controls
The molecule can be rotated by moving mouse while holding left mouse button. 
On a touch device, just slide your finger.
To zoom in or out, move your mouse while holding the right mouse button or use the pinch gesture on a touch display.
In order to move the protein, do the same, but this time hold the wheel button.
Lastly, for slabbing the protein, scroll the mouse wheel or use the three finger gesture.

Using the buttons in the top-right corner, one can:
* Display a help window.
* Setup the scene such as the visualization background or the field of view.
* Create a snapshot of current visualization.
* Toggle advanced control panels.
* Toggle full-screen mode.

By toggling the advanced control panel, one has full control over the content of the visualization using LiteMol.
For more help with LiteMol, please visit its [wiki page](https://webchem.ncbr.muni.cz/Wiki/LiteMol:UserManual).

### Sequence visualization
The panel above protein 3D visualization displays protein sequence.
* All chains are concatenated and visualized at once. Chains can be identified by regions marked on the main sequence.
* Colored rectangles depict areas with predicted pockets and real binding areas (if available).
* Real binding sites are residues within 4 Å from any ligand atom.
* If available, conservation scores are portrayed using a bar chart.
As one hovers over the sequence with mouse, the residues are highlighted in the 3D visualization.
This feature allows to analyze the protein both from the structural and sequential point of view.
By default, the sequence view is zoomed out so that the whole protein is displayed.
You can use the trackbar control to zoom in, or select the area with mouse and zoom to the selection.
A snapshot of the sequence can be captured and exported to SVG (Scalable Vector Graphics) file using the rightmost button.

### Pocket panel
The right panel contains several control buttons and a list of predicted pockets.
Use the control buttons to download PrankWeb report, hide the sequence view or switch between the structural views.
In the pocket list, pocket name, rank, size and average conservation score (if available) is displayed for each pocket.
Each pocket also contains several buttons related to visibility of the pockets in the visualizations.
