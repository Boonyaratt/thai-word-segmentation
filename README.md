# Thai word segmentation

Where does one word end and the next begin in a Thai sentence written without spaces?

Super AI Engineer · [Explore the notebook](notebooks/main.ipynb)

## From character tags to words

On the LST20 validation split, cell 30 reports **eval_f1_macro 0.9813**. The notebook uses seqeval on its own word-boundary encoding. Seqeval issued tag-format warnings, so the value depends on that scoring convention. Illustrative segmentation: “เด็กอ่านหนังสือ” → “เด็ก | อ่าน | หนังสือ”.

## How it works

I used the annotated LST20 corpus to learn word boundaries. The Kaggle challenge supplies continuous Thai test text and a submission template for the predicted tags.

A token-classification head labels characters at word boundaries. The notebook also provides a PyThaiNLP baseline and converts predicted tags into the competition submission format.

```mermaid
flowchart TD
    n0["Continuous Thai text"]
    n1["WangchanBERTa"]
    n2["Character boundary tags"]
    n3["Reassemble words"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
```

## Challenge brief

Kaggle lists 37,248 characters in ws_test.txt and requires 35,182 rows in the submission template. Each scored position takes a tag from ws_list.txt. The competition also links the LST20 training corpus and includes its annotation guide.

The submission is a character-label table. For example, a three-character word takes B_WORD, I_WORD and E_WORD in sequence. The template determines which positions receive a prediction, so the complete test-text length and the required CSV row count differ. The notebook converts its token predictions back into that order.

- [Kaggle challenge brief](https://www.kaggle.com/competitions/super-ai-engineer-ss-6-word-segmentation) · [Kaggle data files](https://www.kaggle.com/competitions/super-ai-engineer-ss-6-word-segmentation/data)

- [LST20 training corpus](https://huggingface.co/datasets/lst-nectec/lst20)

## Run the project

Supply Corpus-LST20.tar.gz and the challenge files under /content. Run the LST20 preparation and WangchanBERTa sections using the notebook’s datasets version, then run evaluation and sliding-window inference.

[Main notebook](notebooks/main.ipynb)

Archived source: `Thai_word_segmentation.ipynb`. Cell numbers refer to the saved notebook order.
