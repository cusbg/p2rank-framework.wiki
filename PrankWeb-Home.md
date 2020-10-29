Proteins are fundamental building blocks of all living organisms.
They perform their function by binding to other molecules.
This project deals with interactions between proteins and small molecules (so called ligands) because most of the currently used drugs are small molecules. While there are several tools that can predict these interactions, they are almost none for their visualization.
Thus, we built a new visualization website by combining several protein visualizers together.
Since evolutionary homology correlates with binding sites, our web interface also displays homology for comparison.
We developed several ways how to calculate homology, and used it to improve detection of protein-ligand binding sites.
Here we present PrankWeb, a modern web application for structure and sequence visualization of a protein and its protein-ligand binding sites as well as evolutionary homology.
We hope that it will provide a quick and convenient way for scientists to analyze proteins.

## How do I ... ?
* [Use PrankWeb](./PrankWeb-User-guide)
* [Cite PrankWeb](./PrankWeb-Home#how-to-cite)
* [Run P2Rank on my computer with Docker](./P2Rank-Deploy-Docker)

## Underlying method
PrankWeb is web interface based on [p2rank] standalone method.
For batch-processing, it is recommended to download standalone version of [p2rank] and run experiments locally.

## How to cite
If you use P2Rank online service, please cite:
* Lukáš Jendele and Radoslav Krivák and Petr Škoda and Marian Novotný and David Hoksza. [PrankWeb: a web server for ligand binding site prediction and visualization](https://doi.org/10.1093/nar/gkz424). Nucleic Acids Research. May 2019 
* Radoslav Krivák and David Hoksza. [P2Rank: machine learning based tool for rapid and accurate prediction of ligand binding sites from protein structure](https://doi.org/10.1186/s13321-018-0285-8). Journal of Cheminformatics. Aug 2018

## Authors
List of authors who have colaborated on the initial versions of PrankWeb.

### Lukas Jendele
Faculty of Mathematics and Physics, Charles University

Department of Computer Science, ETH Zurich

lukas.jendele (at) gmail.com

### David Hoksza
Faculty of Mathematics and Physics, Charles University

Luxembourg Centre for Systems Biomedicine, University of Luxembourg

david.hoksza (at) mff.cuni.cz

### Radoslav Krivák
Faculty of Mathematics and Physics, Charles University

rkrivak (at) gmail.com

### Marian Novotný
Faculty of Science, Charles University

marian.novotny (at) natur.cuni.cz



[p2rank]: <https://github.com/rdk/p2rank> 