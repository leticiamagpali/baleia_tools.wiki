## 🍄 Sequence alignment - MAFFT

🍄‍🟫 **Nucleotide alignment:**
``` bash
mafft --nuc --globalpair --maxiterate 1000 --inputorder [input] > [output] 
````
🍄‍🟫 **Protein alignment:**
- translate unaligned nucleotide sequences
```bash
mafft --amino --globalpair --maxiterate 1000 --inputorder [input] > [output] 
```
> [!NOTE]
> You can also use a shortened version of the mafft command: 
> For example, instead of writing `mafft --nuc --globalpair --maxiterate 1000 --inputorder`, you can replace it by `ginsi --nuc --inputorder`

🍄‍🟫 **Integrating on a bash script for multiple runs:**
```bash
for i in $(find . -name "*nuc.fasta"); do ginsi --nuc --inputorder ${i} > aligned_sequences/${i:2:(${#i}-2-6)}_aligned.fasta; done

for i in $(find . -name "*prot.fasta"); do ginsi --amino --inputorder ${i} > aligned_sequences/${i:2:(${#i}-2-6)}_aligned.fasta; done
```
This script was saved as align_seqs.sh and run using `nohup bash align_seqs.sh &`, and run after `source activate mafft`

## 🍄 Codon alignment

🍄‍🟫 **PAL2NAL**

```bash
source activate pal2nal
pal2nal.pl [protein_alignment] [nucleotide_alignment] -output fasta > [output_name]

# For multiple alignments, use:
for i in $(find . -name [*alignment_suffix]); do pal2nal.pl ${i} ${i:2:(${#i}-2-19)}_nuc_aligned.fasta -output fasta > ${i:2:(${#i}-2-19)}_codon_aligned.phy; done
```

🍄‍🟫 **PRANK**

```bash 
prank -d=[input_dna.fasta] -o=[output_codon.fasta] -codon -F
```

> [!NOTE]
> Before making a codon alignment, check for nucleotides that don't form triplets and remove them.

## 🍄 Quality control 
1) Removing all sequences with > 50% gaps using a custom Python script
2) Removing errors in small species-specific stretches of the multiple sequence alignments - [TAPER](https://github.com/chaoszhang/TAPER/tree/master)
```bash
for i in $(find trimmed -name "*_codon_aligned_filtered.fasta"); do julia-1.10.4/bin/julia correction_multi.jl -m N -a N ${i} > trimmed/${i:8:(${#i}-8-29)}_codon_aligned_filtered_taper.fasta; done
```

3) Removing alignment positions (columns) with > 50% gaps
* Create a text file with the names of all your alignments (one per line)
```bash
# list all alignment files and dump them into a text file
ls *_codon_aligned_filtered_taper.fasta > pathnames_gblocks.txt
```
* Run Gblocks for multiple alignment files by passing a text file with the file names to Gblocks
```bash
Gblocks pathnames_gblocks.txt -t=c -b3=50 -b4=5 -b5=h -e=.fa
```
OBS: Run Gblocks inside the same folder where your alignments are!

## 🍄 Changing alignment format using PRANK

- PRANK command:
```bash
prank -convert -d=alignment_codon.fas -f=paml -o=output_file_name -keep
```
- Integrating on a bash script for multiple runs:
```bash
for i in $(find codon_align_fasta/ -name "*.fasta"); do prank -convert -d=${i} -f=paml -o=codon_align_phy/${i:18:(${#i}-18-10)} -keep; done
```
This script was saved as change_align_format.sh and run using `nohup bash change_align_format.sh &`, and run after `source activate prank`