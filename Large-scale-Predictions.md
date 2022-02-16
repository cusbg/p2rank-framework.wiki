This page provides tips for calculating P2Rank predictions for very large datasets, namely the entire Protein Data Bank (PDB) and the AlphaFold database (DB). Readers are expected to have familiarized themselves with performing small-scale predictions in the previous tutorials; usage of a UNIX-like operating system is assumed.

# PDB

We start in an empty directory; the `../p2rank_2.4-beta.3.tar.gz` file is the P2Rank release we are going to use for the predictions, and `../../model-training/p2rank_2.4-beta.3/config/` and `../../model-training/p2rank_2.4-beta.3/models/` are directories in which appropriate P2Rank configurations and models, respectively, are found (for example, if these were previously prepared for this purpose and are not yet present in the latest P2Rank release). We set up P2Rank:
```bash
cp ../p2rank_2.4-beta.3.tar.gz .
tar xzf p2rank_2.4-beta.3.tar.gz
rm p2rank_2.4-beta.3.tar.gz
cd p2rank_2.4-beta.3/
sed -i 's/2048m/16G/' prank
rm -r config/ models/
cp --recursive ../../model-training/p2rank_2.4-beta.3/config/ .
cp --recursive ../../model-training/p2rank_2.4-beta.3/models/ .
```

Next, we download the PDB archive (see [here](https://www.wwpdb.org/ftp/pdb-ftp-sites) for additional information):
```bash
mkdir datasets
cd datasets/
rsync -rlpt -v -z --delete \
rsync.ebi.ac.uk::pub/databases/pdb/data/structures/divided/pdb/ \
./pdb > download-pdb.log
```

We then create a dataset file (`pdb.ds`) for further use and utilize P2Rank to extract protein sequences in FASTA format:
```bash
for f in $(grep .ent.gz download-pdb.log)
do
        echo pdb/${f} >> pdb.ds
done
cd ../
./prank analyze fasta-masked datasets/pdb.ds -o datasets/fastas/ &> datasets/fastas.log
```

We use the following Python script (in an executable file named `generate_chunks.py` found in our starting directory):
```python
#!/usr/bin/env python3

from glob import glob
from os import mkdir

CHUNK_SIZE = 100

input_fasta_files = glob('fastas/*.fasta')

sequence_to_ids = dict()

for input_fasta_file in input_fasta_files:
    with open(input_fasta_file) as f:
        next(f)
        sequence = next(f).strip()
        if sequence in sequence_to_ids:
            sequence_to_ids[sequence].append(input_fasta_file.split('/')[1][:-6])
        else:
            sequence_to_ids[sequence] = []
            sequence_to_ids[sequence].append(input_fasta_file.split('/')[1][:-6])

sequences = sorted(sequence_to_ids)
sequence_chunks = (sequences[i:i + CHUNK_SIZE] for i in range(0, len(sequences), CHUNK_SIZE))

mkdir('chunks/')
for chunk_number, chunk_sequences in enumerate(sequence_chunks):
    mkdir('chunks/chunk_{}/'.format(chunk_number))
    for sequence_number, sequence in enumerate(chunk_sequences):
        with open('chunks/chunk_{}/sequence_{}.fasta'.format(chunk_number, sequence_number), mode='w') as f:
            print('chunks/chunk_{}/sequence_{}.fasta'.format(chunk_number, sequence_number), ';'.join(sequence_to_ids[sequence]), sep='\t')
            f.write('>' + ';'.join(sequence_to_ids[sequence]) + '\n' + sequence + '\n')
```
to find unique sequences and split them into chunks of 100 for parallel processing:
```bash
cd datasets/
../../generate_chunks.py > chunks.log
```

# Compute conservation scores for individual chunk sequences
# ...

# Unpack the conservation score files
../../unpack_homs.py

# Run the predictions
mkdir predictions
cd ../
for configuration in conservation_hmm default
do
        ./prank eval-predict datasets/pdb.ds -c ${configuration}.groovy -conservation_dirs homs/ -o datasets/predictions/${configuration}/ -threads 16 &> datasets/predictions/${configuration}.log
done

# AlphaFold DB