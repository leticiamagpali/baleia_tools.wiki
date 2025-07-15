## 🍄 Creating folder structure:
To store the codeml analyses, create the following folder structure (hint: using `mkdir`)

![image](https://github.com/user-attachments/assets/09aee20f-9c88-449b-9bbe-8cb7d51aa8b1)

🍄‍🟫 Then make a copy of all the following scripts and transfer them to your codeml folder: <br>
[create-ctl.py](https://github.com/leticiamagpali/phd-project/blob/main/scripts/evol_analyses/create-ctl.py) <br>
[label-trees.py](https://github.com/leticiamagpali/phd-project/blob/main/scripts/evol_analyses/label-trees.py) <br>
[run-codeml.py](https://github.com/leticiamagpali/phd-project/blob/main/scripts/evol_analyses/run-codeml.py) <br>
[results-codeml.py](https://github.com/leticiamagpali/phd-project/blob/main/scripts/evol_analyses/results-codeml.py) <br>

For the transfer, you can use the `Filezilla` app or the `scp` terminal command.

## 🍄 Labelling gene trees

To label our gene trees, we will use the python script `label-trees.py`

To run it, type python `label-trees.py [foreground branches] [label] [path to tree folder]`. <br>
Here's how to set each one of the options:

🍄‍🟫  **1. Set your `foreground branches`** <br>
_(according to what you would like to label)_

- **To label individual tips**: type a string with all of the branches you would like to label separated by a comma, like in the example: `whale,orca,bat,monkey`. In this case, each of these individual branches will be tagged at the tip with a `#`.
- **To label whole clades:** type the most external and the most internal taxon of the clade, separated by a colon, like this: `whale,orca:dolphin,bat,monkey`- in this case the clade goes from orca to dolphin, so the script will tag the ancestor of this clade with a `$`(which on codeml means tagging the whole clade), and the other taxa (whale, bat, monkey) with a `#` at the tip.


🍄‍🟫  **2. Set your `label(s)`**

- Type the number corresponding to the label you want to place, without the `#` (the code already takes care of that)

> [!WARNING]
> You can only place one label (number) at a time. So, for example, if you have two sets of branches, one with label `#1` and another with label `#2` you need to run the code two times, one for each set.

🍄‍🟫  **3. Set your `tree folder(s)`:**

- Write the pathway to the tree folder corresponding to the hypothesis you want to label. 


## 🍄 **Preparing control files**

To prepare the codeml control files, we will use the python script `create-ctl.py` <br>
This script goes to your run folder for each model, and creates one folder for each gene containing a codeml control file that is specified with the options you selected.

Let's see how to run it step by step:

🍄‍🟫  **1. Make input files for the script** <br>

_1.1. Input paths file_

- Using `pwd`, take the pathway to your alignment folder and each one of your tree folders (you'll have one per hypothesis) 
- Make one path file per hypothesis, containing the alignment and tree folder pathway (one in each line), like this:
```
/home/leticiamagpali/phd/evol_models/codeml/small_dataset/cml_align
/home/leticiamagpali/phd/evol_models/codeml/small_dataset/cml_trees/gene_trees/H1a_gene_trees
```
Name this file: `paths_Hn.txt`, replacing Hn with your hypothesis number.

_1.2. Parameters file_

- Create a text file where the first line is your model name (e.g., 2model, Amodel, etc) and the remaining lines contain the parameter values for codeml, in this order: 
    - model
    - NSsites
    - CodonFreq
    - omega
    - fix_omega
    - ncatG (only needed for model B null)

Here's an example of a file specifying the branch-site model A:
```
Amodel
2
2
7
0.5
0
```
🍄‍🟫  **2. Set script options** <br>

The python script `create.ctl` has the following options:
```python
python create-ctl.py [runfolder] [input_paths_file] [parameters_file] [hypothesis] [ctl_template]
```
Here's what to write for each option:

- `runfolder`: pathway to the master run folder for that model
- 
