### Main File Format
The main data file of a corpus is a .csv file containing the raw text of the turns and the main UID indexes. 

**Naming Convention:** the main file must must be named as follows "cccccc_main.csv", where cccccc is the corpus index CID.

**Index and attributes:** the main file must contain at least three mandatory columns:
* UID: the unique utterance indexes
* SID: the speaker names or ids for each turn
* SEG: the raw segment of text comprising the turn

![](https://github.com/CHANEL-JSALT-2020/Evaluation-Metrics/blob/master/Documents/Images/sample_data_files_1.png?raw=true)

This figure illustrates the first few rows of a corpus 'sample' main file 'sample_main.csv' 