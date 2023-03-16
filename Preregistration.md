Welcome to the LongPhon wiki!

# Study Information
### Title of the project
The development on early phonological networks: An analysis of individual longitudinal vocabulary growth

### Authors of the project
Judith Kalinowski, Laura Hansel, Michaela Vystrčilová, Alexander Ecker & Nivedita Mani

### Description of the project
The influence of phonological similarity between words on the development of early vocabulary has caught the interest of language learning research in recent years. In order to investigate the influence of already learned words on the acquisition of new and phonologically similar words, the vocabulary of individual children must be analyzed over time, as each child learns in a different way. Previous research has used networks to represent children's vocabulary. However, these are based on data averaged over many children (Fourtassi et al., 2020; Siew & Vitevitch, 2020). Laing (2022) used data from individual children in her analysis, but only had a small data set. Because of the different data and the different phonological distances used in the previous studies, the results of the analyses differ: Fourtassi et al. (2020) showed that words that have many phonologically similar words in the children's linguistic environment are more likely to be learned earlier than words that have hardly any similar words in the environment (EXT). Laing (2022) found that previously learned words that are phonologically similar to many other previously learned words attract similar new words. Consequently, children would learn these first (INT). However, Siew & Vitevitch (2020) found that both INT and EXT are statistically significant predictors of word learning, but also argued that INT has a greater impact on phonological network growth. In the present work, we address the problem regarding different (non-longitudinal) data and phonological distances, thus making the results comparable. We use a large longitudinal data set of 1,565 Norwegian children, compare three different phonological distances, and apply them to our model. This allows us to investigate whether early lexicons grow in an INT- or EXT-like manner and whether different phonological distances lead to different results.

### Hypotheses
1. Higher INT-values predict learning of words.
2. Higher EXT-values predict learning of words.
3. Different phonological distances (Levenshtein distance, Laing’s feature distance and our own feature distance) lead to different results in (1.) and (2.). Based on Fourtassi et al. (2020), we hypothesize that the EXT-values evolved from the Levenshtein distance predict learning. For the other two distances we hypothesize that the INT-values predict learning (cf. Laing, 2022).


# Design Plan

### Study type
Computational analysis of existing CDI data from wordbank.edu. No data will be collected.

### Blinding
No blinding is involved in this study.

### Is there any additional blinding in this study?
No.

### Study design
Mixed effects logistic regression (for more details see 20. Statistical models) with nested model comparison.

### Randomization (optional)
Not applicable.


# Sampling Plan

### Existing data: 
* Norwegian longitudinal vocabulary corpus (Words and Sentences) from wordbank.edu, telling us which child could produce at which observation which words.
* Child, age of the child, grammatical word category (from wordbank.edu; Frank et al., 2017), word frequency from NoWaC (Guevara, 2010)
* IPA-transcriptions of the words from the Norwegian Web as Corpus Guevara (2010); we had a few missing IPA-transcriptions added by hand by a Norwegian linguist.
* Phoneme Features from PHOIBLE (Moran & McCloy, 2019).

### Explanation of existing data
We do not collect any data but use data which were collected by other researchers.

### Data collection procedures
No data will be collected for the study.

### Sample size
The Norwegian longitudinal vocabulary corpus (Words and Sentences) from wordbank contains data from 8,753 observations, 4,609 different children and 731 words. Since we are interested in longitudinal vocabulary development, we deleted all data from children with only one observation, which resulted in data from 1,565 children with 5,709 surveys. Furthermore, some words/expressions were deleted from the data frame because they would have distorted the results (see 23. Data exclusion for explanation), leaving 699 words for our analysis. Find a list of excluded words in 23. Data exclusion.

### Sample size rationale
Not applicable

### Stopping rule
Not applicable


# Variables

### Manipulated variables
None.

### Measured variables
None.

### Computed variables:
* Phonological distances: Our own feature distance (FDK), a distance similar to Laing (2022)’s distance (FDL), and the Levenshtein distance (LD). All distances were first IPA-transcribed. After calculating pairwise distances, we divided them by the longer phoneme length of the two words. We finally normalized the distances by dividing them by the highest distance of all word pairs in each of the three measurements.

* FDK: Phoneme feature distance between word pairs with syllable permutations. Each phoneme was represented by a vector of its phoneme features. We split the words into their syllables and split them again into their onset, vowel, and coda. Within the onset, vowel, and coda, we moved the phonemes so that more similar phonemes of two compared syllables would be mapped onto each other (see Table 1).

![Table1](https://user-images.githubusercontent.com/75787954/225594880-1de273b2-6b57-4fad-a86c-947cf709a7bb.png)

