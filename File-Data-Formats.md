### Main File Format
The main data file of a corpus is a .csv file containing the raw text of the turns and the main UID indexes. 

**Naming Convention:** the main file must must be named as "cccccc_main.csv", where cccccc is the corpus index CID.

**Index and attributes:** the main file must contain at least three mandatory columns:
* UID: the unique utterance indexes
* SID: the speaker names or ids for each turn
* SEG: the raw segment of text comprising the turn

![](https://github.com/CHANEL-JSALT-2020/Evaluation-Metrics/blob/master/Documents/Images/sample_data_files_1.png?raw=true)

This figure illustrates the first few rows of a corpus 'sample' main file 'sample_main.csv' 

### Metdata File: dialogueinfo
This .csv metadata file is used to save information that is relevant at the dialogue level.

**Naming Convention:** the dialogueinfo file must must be named as "cccccc_dialogueinfo.csv", where cccccc is the corpus index CID.

**Index and attributes:** the dialogueinfo file might contain some of the following columns:
* DID: the unique dialogue indexes
* n_turns: the total number of turns in the dialogue
* n_speakers: the number of different speakers participating the dialogue
* bot_name: the name of the chabot used to generate the dialogue
* movie_name: if the dialogues are extracted from movies
* book_name: if the dialogues are extracted from books
* more to be added...

![](https://github.com/CHANEL-JSALT-2020/Evaluation-Metrics/blob/master/Documents/Images/sample_data_files_2.png?raw=true)

This figure illustrates the first few rows of a corpus 'sample' file 'sample_dialogueinfo.csv' 
