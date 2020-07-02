Chanel Unified Dialogue Data Formats provides guidelines on how to store, maintain and handle dialogue corpora.

### Multiple File System 
Dialogue data sets are stored across multiple files. This are the supported types of files:
* **Source**. The file or files containing the dialogue corpus in its original format (optional)
* **Readme**. A .txt file providing general information about the corpus (required)
* **[Main](https://github.com/CHANEL-JSALT-2020/Wiki/wiki/File-Data-Formats#main-file-format)**. The main data file of the corpus in .csv format containing the raw text of the turns and the main indexes (required) 
* **Metadata**. Auxiliary files providing complementary metadata related to the corpus such as dialogue boundaries, speech signals, etc. The supported metadata files are the following:
     * **[dialogueinfo](https://github.com/CHANEL-JSALT-2020/Wiki/wiki/File-Data-Formats#metdata-file-dialogueinfo)** (CSV). Used to save information that is relevant at the dialogue level.
     * **[audioreference](https://github.com/CHANEL-JSALT-2020/Wiki/wiki/File-Data-Formats#metdata-file-audioreference)** (CSV). Used to reference turns in the main file to the corresponding audio sources.
     * **[corpusreference](https://github.com/CHANEL-JSALT-2020/Wiki/wiki/File-Data-Formats#metdata-file-corpusreference)** (CSV). Used to reference turns/dialogues to turns/dialogues in other corpora.
     * **context** (CSV). Used to provide dialogue context information at the turn and supra-turn level.
* **Feature**. Auxiliary files containing features extracted at the different levels of granularity (dialogue, turn, token, etc.)
     * **[sentence](https://github.com/CHANEL-JSALT-2020/Wiki/wiki/File-Data-Formats#feature-file-sentence)** (CSV). Used to reference sentences (or other sub-utterance splits) within an utterance.
     * **[entity](https://github.com/CHANEL-JSALT-2020/Wiki/wiki/File-Data-Formats#feature-file-entity)** (CSV). Used to reference named entities (or other sub-utterance elements) within a utterance.
     * **[pos]** (CSV). Used to assign Part-of-Speech tags to tokens within a utterances.
     * **[parse]** (CSV). Used to store dependency parsing information related to utterances (or sub-utterance units)
     * **[tokenization](https://github.com/CHANEL-JSALT-2020/Wiki/wiki/File-Data-Formats#feature-file-tokenization)** (CSV). Used to store tokenized versions of the text.
     * **[static embedding](https://github.com/CHANEL-JSALT-2020/Wiki/wiki/File-Data-Formats#feature-file-embedding-static)** (TXT). Used to store static embeddings such as word2vec, fasttext, glove, etc.
     * **[contextual embedding](https://github.com/CHANEL-JSALT-2020/Wiki/wiki/File-Data-Formats#feature-file-embedding-contextual)** (PICKLE). Used to store contextual embeddings at word, sentence, turn or context level.
* **Annotation**. Auxiliary files containing quality metric annotations at the different levels of granularity (system, dialogue, turn, etc.)

For detailed information on file formatting and naming conventions, [follow this link](https://github.com/CHANEL-JSALT-2020/Wiki/wiki/File-Data-Formats).

### Standardized Indexing System 
This indexing system allows to link pieces of information back and forth across the different files and different levels of granularity.
The central component to it is the UID (unique utterance index), which identifies the utterance number within a dialogue within a corpus.

The UID is of the form **cccccc-dddddd-uuuu**, where:
* cccccc: six alphanumeric characters identifying the corpus
* dddddd: six digits identifying the dialogue number inside the corpus
* uuuu: four digits identifying the utterance number inside the dialogue

Supra-utterance indexes include:
* CID (corpus index): **cccccc** the six alphanumeric characters identifying the corpus
* SCID (sub-corpus index): **cccccc-[dddddd,dddddd]** the CID followed by the start and end dialogue numbers
* DID (dialogue index): **cccccc-dddddd** the CID followed by the dialogue number
* SDID (sub-dialogue index): **cccccc-dddddd-[uuuu,uuuu]** the DID followed by the start and end turn numbers
* TDID (time sub-dialogue index): **cccccc-dddddd-[hh:mm:ss.sss,hh:mm:ss.sss]** like SDID but uses timestamps instead of turn numbers

Sub-utterance indexes include:
* SUID (sub-utternace index): **cccccc-dddddd-uuuu-[xxxx,xxxx]** the UID followed by the start and end character numbers
* TUID (time sub-utternace index): **cccccc-dddddd-uuuu-[hh:mm:ss.sss,hh:mm:ss.sss]** like SUDID but uses timestamps instead of character numbers

For specific examples on how to use the indexing system, look at the examples describing file types.

### Overall Considerations
* Follow indexing and file formatting and naming conventions as they are indicated above and the examples in the links.
* All CSV files must include the headers (which are either indexes, as defined above, or attribute names)
* Attribute names must be unique across the different dialogue files of a same corpus, only indexes can be repeated across files.
* Attribute names must be consistent across the same dialogue files of different corpora, see the examples in the links above.
* Different types of information must be stored in different files, see the examples in the links above for more information.
* Indexing must follow the provided formatting guidelines and all numeric index counts must follow phyton indexing conventions (i.s. counts must start from 0, and [xxxx,yyyyy] must be used to indicate from xxxx to yyyy-1, inclusive).
* All files of a given corpus must be uploaded into the S3 Bucket and their corresponding information updated in the “file registry”

### Additional Information
* The online version of the file_registry.csv file is maintained [here](https://docs.google.com/spreadsheets/d/1Iqu0HtTpQlHtJSkGWnCJU_Obl2dNhksM3nh3A4M6ecQ/edit#gid=162674165).
* There is a demo available for version 1 of the tools in github folder [CHANEL-JSALT-2020/Evaluation-Metrics/demo-tools](https://github.com/CHANEL-JSALT-2020/Evaluation-Metrics/tree/master/demo_tools)
* To run the demo you need to download the data from the S3 Bucket. Instructions are provided here.
