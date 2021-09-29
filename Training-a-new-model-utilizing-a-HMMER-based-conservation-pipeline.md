This page presents an updated (as of Sep 29, 2021/P2Rank version 2.3), step-by-step tutorial for training a P2Rank model utilizing the HMMER-based conservation pipeline. This pipeline becomes the default PrankWeb conservation calculation method in October 2021. It also serves as a documentation detailing the training of the [`conservation_hmm.model` model](https://github.com/rdk/p2rank/tree/develop/distro/models) used in PrankWeb with the new conservation calculation pipeline.

Before going over the commands below, users are advised to read the [model training and evaluation](./P2Rank-Model-Training-and-Evaluation) and [conservation feature](./P2Rank-Conservation) tutorials, as these provide a good introduction to the files and commands used in P2Rank model training. Nevertheless, some of the commands presented in these older tutorials may be out-of-date; users are thus advised to use the commands presented on this page and, if necessary, refer to the older tutorials only for additional information.

# Prerequisites

Create a new directory and download the files from the [`model-training/` directory](https://github.com/cusbg/p2rank-framework/tree/main/model-training) to it; then, change to the directory. The `
conservation_hmm.groovy` file is a simple P2Rank configuration we will use. The `fix_filenames.py` file is a helper script necessary to avoid some errors related to unorthodox filenames present in the datasets (see below). The `model-training.sh` file is a script containing all the commands executed in this tutorial. You will further need to have the [HMMER software package](http://hmmer.org/) installed; for details see the [related documentation](https://github.com/cusbg/prankweb/tree/master/conservation/conservation_hmm).

