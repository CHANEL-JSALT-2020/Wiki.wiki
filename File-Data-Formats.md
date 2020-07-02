### Main File Format
The main data file of a corpus is a .csv file containing the raw text of the turns and the main UID indexes. 

**Naming Convention:** the main file must must be named as "cccccc_main.csv", where cccccc is the corpus index CID.

**Index and attributes:** the main file must contain at least three mandatory columns:
* UID: the unique utterance indexes
* SID: the speaker names or ids for each turn
* SEG: the raw segment of text comprising the turn

![](https://github.com/CHANEL-JSALT-2020/Evaluation-Metrics/blob/master/Documents/Images/sample_data_files_1.png?raw=true)

This figure illustrates the first few rows of a corpus 'sample' main file 'sample_main.csv' 

### Metadata File: dialogueinfo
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

### Metadata File: audioreference
This .csv metadata file is used to reference turns in the main file to the corresponding audio sources.

**Naming Convention:** the audioreference file must must be named as "cccccc_audioreference.csv", where cccccc is the corpus index CID.

**Index and attributes:** the audioreference file must contain the following columns:
* TUID: the unique dialogue indexes in timestamp form cccccc-dddddd-uuuu-[hh:mm:ss.sss,hh:mm:ss.sss]
* audio_file: the location and name of the audio file containing the dialogue turn.

IMPORTANT: in the audioreference file, the timestamps in the TUID refers to the complete turn time span

![](https://github.com/CHANEL-JSALT-2020/Evaluation-Metrics/blob/master/Documents/Images/sample_data_files_3.png?raw=true)

This figure illustrates the first few rows of a corpus 'sample' file 'sample_audioreference.csv' 

### Metadata File: corpusreference
This .csv metadata file is used to reference turns/dialogues to turns/dialogues in other corpora. This functionality allows to track data across different corpora when a new corpus is created by combining dialogues from different corpora.

**Naming Convention:** the corpusreference file must must be named as "cccccc_corpusreference.csv", where cccccc is the corpus index CID.

**Index and attributes:** the corpusreference file must contain the following columns:
* UID: the unique utterance indexes (if mapping across corpora is done at the turn level)
* source_UID: the unique utterance indexes as in the source corpora (if mapping across corpora is done at the turn level)
* DID: the unique dialogue indexes (if mapping across corpora is done at the dialogue level)
* source_DID: the unique dialogue indexes as in the source corpora (if mapping across corpora is done at the dialogue level)

![](https://github.com/CHANEL-JSALT-2020/Evaluation-Metrics/blob/master/Documents/Images/sample_data_files_4.png?raw=true)

This figure illustrates the first few rows of a file 'sample_corpusreference.csv' mapping utterances from corpus 'sample' into other corpora.

### Feature File: sentence
This .csv feature file is used to reference sentences within an utterance. Alternative sub-utterance splits can be represented in files similar to this one.

**Naming Convention:** the sentence file must must be named as "cccccc_sentence.csv", where cccccc is the corpus index CID. For alternative
sub-turn splits, a similar naming convention must be used and 'sentence' must be replaced with the appropriate term (i.e. chunk, clause, etc.)

**Index and attributes:** the sentence file must contain at least a SUID column. It might also contain other attribute columns:
* SUID: the sub-utterance index cccccc-dddddd-uuuu-[xxxx,xxxx] identifying boundaries of the sentence in the utterance
* sentence_splits: the raw text of the sentences (notice that this field is redundant as sentence texts are completely determined by SUIDs and can be extracted from column SEG in the main data file)
* any additional feature that can computed at the sentence level sentence level must be included in this file (polarity, intent, etc.)

![](https://github.com/CHANEL-JSALT-2020/Evaluation-Metrics/blob/master/Documents/Images/sample_data_files_6.png?raw=true)

This figure illustrates the first few rows of a corpus 'sample' file 'sample_sentence.csv'.

### Feature File: entity
This .csv feature file is used to reference named entities within a utterance. Alternative sub-utterance elements can be represented in files similar to this one.

**Naming Convention:** the sentence file must must be named as "cccccc_entity.csv", where cccccc is the corpus index CID. For alternative
sub-turn elements, a similar naming convention must be used and 'entity' must be replaced with the appropriate term (i.e. collocation, semrole, etc.)

**Index and attributes:** the entity file must contain at least a SUID column. It might also contain other attribute columns:
* SUID: the sub-utterance index cccccc-dddddd-uuuu-[xxxx,xxxx] identifying boundaries of the named entity in the utterance
* named_entity: the raw text of the named entity (notice that this field is redundant as named entity texts are completely determined by SUIDs and can be extracted from column SEG in the main data file)
* entity_type: the category of the named entity
* any additional feature related to the entities must be included in this file

![](https://github.com/CHANEL-JSALT-2020/Evaluation-Metrics/blob/master/Documents/Images/sample_data_files_7.png?raw=true)

This figure illustrates the first few rows of a corpus 'sample' file 'sample_entity.csv'.

### Feature File: tokenization
This .csv feature file is used to store tokenized text.

**Naming Convention:** when the tokenization is applied to the SEG column of the main data file, the tokenization file must must be named as "cccccc_tokenization.csv", where cccccc is the corpus index CID. If the tokenization file refers to a different split of the data, its name must
include the name of the text column it applies to, i.e. if the tokenization is applied to sentences, the file name must be "cccccc_tokenization_sentence_splits.csv"

**Index and attributes:** the tokenization file must contain at least an index column (UID or SUID) and one or more tokenized text strings:
* UID: the utterance index (if the tokenization is applied to the SEG column in the main data file)
* SUID: the sub-utterance index (if the tokenization is applied to a different split of the utterances)
* tok_spacy: a string containing the tokenized text using the SpaCy tokenizer 
* tok_bert: a string containing the tokenized text using the BERT tokenizer
* tok_'other': a string containing the tokenized text using any 'other' tokenizer

![](https://github.com/CHANEL-JSALT-2020/Evaluation-Metrics/blob/master/Documents/Images/sample_data_files_5.png?raw=true)

This figure illustrates the first few rows of a corpus 'sample' file 'sample_tokenization.csv'.

### Feature File: embedding (static)
This .txt file is used to store static embeddings such as word2vec, fasttext, glove, etc.

**Naming Convention:** static embedding file names must include the specific embedding system used "cccccc_embedding_'type_and_version'.txt", where cccccc is the corpus index CID and 'type_and_version' is a string referring to the type of embedding used and its version.

**File format:** static embedding files must follow the standard format used for this type of data:
* One word and its vector per row (using blanks as separators): word d.dddd d.dddd d.dddd ... d.dddd

![](https://github.com/CHANEL-JSALT-2020/Evaluation-Metrics/blob/master/Documents/Images/sample_data_files_9.png?raw=true)

This figure illustrates the first few lines of a static embedding file 'sample_emmbedding_word2vec300.txt'.

### Feature File: embedding (contextual)
This .pkl (pickle) file is used to store contextual embeddings at either word, sentence, turn or context level

**Naming Convention:** contextual embedding file names must include the specific embedding system used "cccccc_embedding_'type_and_version'.pkl", where cccccc is the corpus index CID and 'type_and_version' is a string referring to the type of embedding used and its version.

**File format:** contextual embedding files must use a dictionary with the following elements:
* file: the specific corpus data file containing the units being encoded
* text_field: the specific column header with in file containing the text of the units being encoded
* vocab: (only for vector model representations, i.e. binary, tfidf, etc.) the list of terms mapping to each vector dimension
* UID/SUID: one dictionary for each specific unit being encoded. Two keys are provided for each UID/SUID: norm and vector

![](https://github.com/CHANEL-JSALT-2020/Evaluation-Metrics/blob/master/Documents/Images/sample_data_files_8.png?raw=true)

This figure illustrates the first few lines of a contextual embedding file 'sample_emmbedding_spacy_sm.pkl'.
