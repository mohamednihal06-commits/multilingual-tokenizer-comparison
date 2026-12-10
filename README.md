# Multilingual Tokenizer Comparison

How do BERT, mBERT and XLM-RoBERTa tokenizers handle Tamil, Hindi, Arabic, Spanish and English?

## Models tested
- BERT: `bert-base-uncased`
- mBERT: `bert-base-multilingual-cased`
- XLM-R: `xlm-roberta-base`

## What I measured
- Token count
- UNK count (unknown tokens the model could not read)
- Tokens per word (lower is better)

## Results: tokens per word

| Language | BERT | mBERT | XLM-R |
|----------|------|-------|-------|
| Tamil    | 4.0  | 4.0   | 1.5   |
| Hindi    | 3.2  | 2.7   | 1.3   |
| Arabic   | 6.3  | 2.7   | 1.7   |
| Spanish  | 3.2  | 1.8   | 1.2   |
| English  | 1.0  | 1.2   | 1.0   |

## Results: total tokens

| Language | BERT | mBERT | XLM-R |
|----------|------|-------|-------|
| Tamil    | 16   | 16    | 6     |
| Hindi    | 19   | 16    | 8     |
| Arabic   | 19   | 8     | 5     |
| Spanish  | 13   | 7     | 5     |
| English  | 5    | 6     | 5     |

## Results: UNK count

| Language | BERT | mBERT | XLM-R |
|----------|------|-------|-------|
| Tamil    | 2    | 0     | 0     |
| Hindi    | 1    | 0     | 0     |
| Arabic   | 0    | 0     | 0     |
| Spanish  | 0    | 0     | 0     |
| English  | 0    | 0     | 0     |

## Example: Tamil with XLM-R

Sentence: தொழில்நுட்பம் கற்றுக்கொள்ள மிகவும் பிடிக்கும்

Tokens: `▁தொழில்நுட்பம்`, `▁கற்றுக்`, `கொள்ள`, `▁மிகவும்`, `▁பிடிக்க`, `ும்`

4 words became 6 tokens.

## What I found
1. English is about the same in all three models (5 to 6 tokens). The big gaps are in the other languages.
2. BERT uncased is weak on non-English text. Arabic is the worst at 6.3 tokens per word. It also gave UNK tokens for Tamil (2) and Hindi (1).
3. mBERT removes the UNK problem, but it does not fix Tamil. Tamil stays at 16 tokens, same as BERT.
4. 4. XLM-R is the best or tied in every language. The biggest gains are in Tamil and Arabic. Tamil drops from 16 tokens to 6. Arabic drops from 19 to 5.

## Limitations
- I used only one sentence per language. This is a small test, not a full benchmark.
- The sentences may not be exact translations, so word counts differ.
- Tokens per word is not fair across languages, because Tamil and Arabic have long words. Compare models inside one language.

## Next steps
- Run on parallel sentences from FLORES-200 (100+ sentences per language).
- Report the average and spread, not a single number.

## How to run
Open `tokenizer_comparison.ipynb` and run all cells.
