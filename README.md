# Reading the Fed: FOMC Minutes as Data

## Objective
I turned the minutes of 243 FOMC meetings into numbers with TF-IDF and word-list sentiment scores to see how the Fed's language changed over time and around major policy events.

## Methodology
- I loaded a saved copy of the minutes of 243 FOMC meetings, from 2000-02-02 to 2026-07-29, from the HuggingFace dataset vtasca/fomc-statements-minutes.
- I cleaned the text with NLTK: lowercase, letters only, stop words and one- or two-letter words removed, and words reduced to their dictionary form with the WordNet lemmatizer.
- I built a TF-IDF matrix of 243 documents by 5,000 terms with scikit-learn's TfidfVectorizer, keeping single words and two-word pairs used in at least 5 meetings and at most 85% of them. I also computed the textbook TF-IDF formula by hand for two words.
- I scored each meeting's net sentiment, (positive - negative) / total tokens, and uncertainty, uncertainty words / total tokens, with short word lists in the style of Loughran-McDonald (55 negative, 44 positive and 46 uncertainty words).
- I plotted both scores over time with a 12-month rolling average and marked four events: the Lehman Brothers failure, the 2013 taper remarks, the emergency COVID meeting and the first rate rise of 2022.
- I wrote a function, tfidf_score(), that computes the TF-IDF score of any word in any document from the formula, and it passed the lab's check.
- I split the meetings at March 2020 and compared the net sentiment of the two periods with box plots.

## Key Findings
- The TF-IDF matrix is 69.14% zeros. The top terms by average TF-IDF were messrs, july, loan, january and october, and eight of the top ten were month names, so part of the strongest signal is when a meeting happened, not what was said.
- "inflation" appears in all 243 sets of minutes, so its TF-IDF is 0 even though the 16 December 2008 minutes use it 28 times. "recession", used twice there, scores 0.000443.
- Mean net sentiment was 0.007020. The most negative meeting was 2008-12-16 (-0.0192), the meeting that cut the federal funds rate to near zero, and both 2008 and 2009 had negative yearly means.
- The scores didn't always follow the story I expected. Uncertainty didn't spike around the taper tantrum or COVID (it fell to 0.0181 in 2020), and net sentiment stayed positive during the 2022 tightening (+0.0059). A word-count dictionary measures words, not policy.
- My tfidf_score() gave 0.01852 for "coronavirus" in the 15 March 2020 minutes and 0.01205 for "tariff" in the 7 May 2025 minutes. Neither word is on the sentiment lists, so TF-IDF picks up new topics that a fixed word list misses.
- After March 2020, mean net sentiment fell from 0.008107 to 0.003127, but mean uncertainty also fell, from 0.021894 to 0.021087. The minutes became more negative but not more uncertain.
