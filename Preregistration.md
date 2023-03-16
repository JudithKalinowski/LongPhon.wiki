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

* * FDK: Phoneme feature distance between word pairs with syllable permutations. Each phoneme was represented by a vector of its phoneme features. We split the words into their syllables and split them again into their onset, vowel, and coda. Within the onset, vowel, and coda, we moved the phonemes so that more similar phonemes of two compared syllables would be mapped onto each other (see Table 1).

    ![Table 1](https://user-images.githubusercontent.com/75787954/225594880-1de273b2-6b57-4fad-a86c-947cf709a7bb.png)

    Some words include very similar syllables, but do not have them in the same place of the word (e.g., football and ballplay). To not compare foot-ball and ball-play, but foot-play and ball-ball, we calculated the distance between all syllable permutations and took the minimum distance as our FDK. The distance is defined as the Euclidean distance between the vectors of each phoneme pair. We then summed up all distances to get the FDL of the word pair (see Figure 1).

    ![Figure 1](https://user-images.githubusercontent.com/75787954/225595015-251d3aa4-67f6-44d5-920c-7026ea0cbd20.png)

    In case of a difference in phoneme length of the two syllables, we took the minimum distance of the permutations and added the mean of the missing phoneme(s) with all other phonemes of the shorter syllable. We did the same if the words had a different number of syllables, i.e., calculated the distances with the other syllables and took the mean distance as this syllable’s FDK (see Figure 2).

    ![Figure 2](https://user-images.githubusercontent.com/75787954/225595101-189507a8-64fe-450c-b084-06f938e8ec53.png)

* * FDL: Phoneme feature distance between word pairs. Each phoneme was represented by a vector of its phoneme features. We split the words into their syllables and mapped the vowels of the syllables onto each other. In case of a difference in phoneme length of the two syllables, we added ‘empty phonemes’ to the shorter syllable, i.e., phonemes which are represented by a null vector. We did the same if the words had a different number of syllables. Afterwards, we calculated the Euclidean distance between the vectors of each phoneme pair. We then summed up all distances to get the FDL of the word pair (see Figure 1).

* * LD: Edit distance between word pairs. Calculates the distance by changing one word into another by the number of additions, deletions, or replacement of phonemes.

    ![Figure 3](https://user-images.githubusercontent.com/75787954/225595234-c944e185-d6ac-4383-8e03-2a98dcbf5e66.png)

* INT- and EXT-values for each word. The INT- and EXT-values are computed based on the connections between words in vocabulary networks. The connections between words exist if either (a) the phonological distance is smaller or equal 0.25 (threshold criterion) or (b) the phonological distance is not 0 (weighted edges criterion). In the latter, the connections get weighted, i.e., their weight equals 1 - the phonological distance. See Figure 10 and 11 for the calculation of the INT- and EXT-values.

     ![Figure 10](https://user-images.githubusercontent.com/75787954/225595873-0413aca2-2eb5-4263-a795-16b4b8e201a5.png)

     ![Figure 11](https://user-images.githubusercontent.com/75787954/225595920-9aff6da2-13b2-4e15-9366-0eb58c69e45d.png)

* Word length in phonemes.

### Indices
None.

# Analysis Plan

### Statistical models

Mixed effects logistic regression models.

**Binary dependent variable (learned)**
The word can be produced (1) or not (0) in each observation.

**Independent variables**
Our main predictor is the INT-/ EXT-values. The independent variables word length and word frequency are known to influence word learning such that shorter words are learned earlier than longer words, and more frequent words are learned earlier than less frequent words. We account for variability among children by adding child as a random intercepts effect with by-child random slopes for the effects of age, INT- and EXT-values as their effect might differ between children.

Vocabulary growth research in the past has almost always only investigated nouns, as first words of children are highly biased towards nouns (e.g., Hills et al. 2009, Fourtassi et al. 2020, Siew & Vitevitch 2020). We will therefore add a random intercepts effect of category and by-category random slope for the effect of frequency, word length and INT- and EXT-values and age of the child because all of them differ between the words’ categories. To account for differences between words, we finally add a random intercepts effect of word (not nested in cat since each word belongs to only one category) and a by-word random slope for the effect of INT, age and their interaction.

1. Fixed effects
* INT/EXT: The value of a word’s connectiveness in the network; based on the INT- or EXT-network growth scenario and the threshold- or weighted-edges criterion; INT- and EXT-values are log-transformed and then z-transformed (to a mean of zero and a standard deviation of one). INT- and EXT-values are not correlated.
* Length: The phoneme length of a word in its IPA-transcription; z-transformed.
* Frequency: The frequency of a word; log- and then z-transformed.
* Age: Age of the child; z-transformed.

2. Random effects:
- Child: each individual child with by-child random slopes for the interaction of age with INT- and EXT-values (and the respective main effects), word length and word frequency.
- Cat: Category of a word with by-category random slopes for the effect of word frequency, word length, and the interaction between INT- and EXT-values with age of the child.
- Word: the specific word and by-word random slopes of INT, age, and their interaction.

We will use the glmer function from the lme4 R library to fit a generalized linear mixed model with ‘binomial’ as family argument and the link function ‘logit’. Into all models we shall include all theoretically identifiable random slopes (see 20.2.). We shall also try to include parameters for the correlations among random intercepts and slopes, but if a model including them fails to converge or the majority of the absolute correlation parameters is estimated to be close to 1, we shall drop them. Furthermore, if a model does not converge, we shall try different optimizers such as those provided by ‘nloptwrap’, and we shall first try the optimization method ‘bobyqa’. All models will be fitted on complete data sets and all quantitative predictor variables will be z-transformed. To analyze the model outputs, we will conduct full-null model comparisons. This will be targeted against the predictors we are genuinely interested in (INT and EXT). As null model we define model (1).

(1) learned ∼ age + length + frequency +
    (1 + length + frequency + (INT + EXT) * age | child) +
    (1 + frequency + length + age * (INT + EXT) | cat) +
    (1 + age * INT | word)

To take the two different vocabulary growth scenarios into account, we add both the INT- and EXT-values as fixed effects including an interaction with age, because the way the network grows (INT or EXT) could change with age. This defines the full model (2).

(2) learned ∼ (INT + EXT) ∗ age + length + frequency +
    (1 + length + frequency + (INT + EXT) * age | child) +
    (1 + frequency + length + age * (INT + EXT) | cat) +
    (1 + age * INT | word)

To get insights into the impact of the three different phonological distance measurements (compare 18.1.), and the impact of the threshold- and weighted edges criterion (compare 18.2.), we set up the same models six times, but choose different INT- and EXT-values which are based on the different phonological distance measurements and the different word connection criteria. We then compare the models by means of Akaike weights and evidence ratios. Furthermore, we shall compare each full model with the null model using a likelihood ratio chi squared test (LRT), R-function drop1. In case a full-null model comparison reveals significance, we shall first utilize an LRT to test the significance of the interactions. If both are significant, we shall plot the model together with the data to infer about the patterns of the effects. In case interaction is not significant, we shall remove it to infer about the respective main effect. In case the full-null model comparison does not reveal significance, we shall conclude that we do not find evidence that the respected INT-/EXT-measure affected the probability to learn words.


### Transformations
We will log-transform the frequency of words and also all the INT and EXT measures, and after that z-transform all covariates (i.e., quantitative predictors).

### Inference criteria
See 20. Statistical models.

### Data exclusion
32 of the 731 words were deleted from the data frame because they would have distorted the results. The following words/expressions have been deleted, because they consist of multiple words, but we want to investigate the learning of single words:

_ristet brød, barnets navn, barnevaktens navn, navn på kjæledyr, «kommer og tar deg» lek, gå på do, god natt, ha det, klappe kake, snurre rundt, sååå stor, vær så snill, forte seg, gjøre seg ferdig, holde øye med, høre etter, følge etter, kle på, lage mat, late som, rive av, se på, skynde seg, slå seg, være glad i, sitter fast, deg selv, meg selv, seg selv, i stedet for, ved siden av, en annen_

### Missing data
The time between two observations of the same child differs both within a child and between children. For example, if for some children their vocabulary is provided every two months and for others every four months, in the second case one could speak of missing data. The model, however, will account for missing data, because we added age of the children as a fixed effect and a by-child random slope. For a few words, we also miss the information of frequency. After restructuring the data, the missing percentage lies at 0.009%, which is a small proportion. Therefore, we expect it to have no influence on the model.

### Exploratory analysis (optional)
In addition to the INT- and EXT-growth hypotheses, we retain the option to test further vocabulary growth scenarios.


