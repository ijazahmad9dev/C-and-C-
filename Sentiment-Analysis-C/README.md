# Sentiment Analysis in C

A simple AI-based sentiment classifier implemented in core C. It categorizes user-provided text reviews as Positive, Negative, or Neutral based on word matching against predefined lexicons.

## Features
- **Text Preprocessing**: Automatically removes punctuation, converts text to lowercase, and filters out common stop-words.
- **Lexicon-Based Scoring**: Uses provided lists of positive and negative words to calculate sentiment scores.
- **Interactive Interface**: Simple terminal-based loop for entering and analyzing reviews.
- **Zero Dependencies**: Built entirely using standard C libraries (`stdio.h`, `string.h`, `ctype.h`).

## Project Structure
- `sentiment.c`: The core logic for preprocessing and classification.
- `positive-words.txt`: A list of ~2,000 positive sentiment words.
- `negative-words.txt`: A list of ~4,800 negative sentiment words.
- `stopwords.txt`: Common words (e.g., "is", "the", "and") ignored during analysis.

## How to Compile and Run

### Prerequisites
- A C compiler (e.g., `gcc`)

### Compilation
```bash
gcc setiment.c -o sentiment_analyzer
```

### Execution
```bash
./sentiment_analyzer
```

## Example Usage
```text
enter a review -- Press return to exit:
Loved every minute of it
Positive Sentiment

enter a review -- Press return to exit:
A weak script that ends with a quick and boring finale
Negative Sentiment
```

## Logic
1. **Punctuation**: Replaced with spaces.
2. **Case**: Converted to lowercase.
3. **Stop-words**: Removed to focus on sentiment-bearing words.
4. **Matching**: Counts matches in positive and negative word lists.
5. **Verdict**: The sentiment with the highest count is assigned.

---
**Author:** Ijaz Ahmad
