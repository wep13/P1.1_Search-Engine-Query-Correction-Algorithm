# Search Engine Query Correction Algorithm

**Project of the Master in AI Development — Module “Python Programming”**  
**Student:** Michele Assirelli

A Python program that fixes typos in queries for a company search engine, comparing each word against a dictionary using the **Levenshtein distance**.

## How it works

1. The query is converted to lowercase and split into words, ignoring punctuation. A query with no words is reported as empty.
2. If every word is in the dictionary, the query is reported as correct.
3. Otherwise, the closest dictionary entry is found for each word:
   - if any word has a distance greater than 2, the query is not modified;
   - otherwise, the misspelled words are replaced and the corrected query is suggested.

The Levenshtein distance is the minimum number of insertions, deletions and substitutions needed to turn one string into another. It is implemented with dynamic programming, without external libraries.

The dictionary contains 50 business-related Italian and English words, plus common Italian prepositions, articles, conjunctions and elided forms (such as `l` in `l'azienda`). Program messages are in English, while the sample queries are in Italian.

## Requirements

- Python 3.9 or higher
- No external dependencies

## Usage

```bash
python project_main.py
```

The script runs a set of sample queries and prints the result for each one.

## Examples

| Query | Result |
|---|---|
| `motore ricerca aziendale` | query is correct |
| `motor ricerca aziendale` | `motore ricerca aziendale` |
| `ricerca documetni aziendale` | `ricerca documenti aziendale` |
| `ciao sono michele` | cannot be corrected |

## Limitations and possible improvements

- The fixed threshold of 2 is too permissive for very short words (e.g. `xy` becomes `e`): it could scale with word length.
- Swapping two adjacent letters counts as 2 edits: the Damerau-Levenshtein distance would count it as 1.
