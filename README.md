Grapheme-to-Phoneme (G2P) conversion is a core component of Text-to-Speech (TTS) synthesis, yet French presents a particularly difficult case due to its opaque orthography, pervasive silent
letters, context-dependent liaison phenomena, and morphologically conditioned phonological alternations. This paper investigates the application of Learning Classifier Systems of the XCS family
to French G2P and introduces Graph-XCS, a graph-aware extension that injects linguistic structural dependencies into the rule discovery process. Whereas Standard XCS encodes grapheme sequences
as independent, locally scoped states, Graph-XCS constructs a heterogeneous graph over sub-word units, phonemes, and their morphological and phonetic transitions, thereby supplying contextual priors to the XCS rule-matching mechanism. Using the Lexique382 dataset, we compare the two systems under identical reward regimes and generalization pressures. Experimental evaluation, reported
in terms of Phoneme Error Rate (PER) and Word Error Rate (WER), indicates that Graph-XCS consistently outperforms Standard XCS, with the largest gains observed on out-of-vocabulary (OOV)
items, where morphological and sub-word graph structure compensates for missing lexical evidence. The results suggest that integrating graph-based linguistic knowledge into reinforcement learning
classifiers is a promising route toward more accurate and generalizable G2P for morphologically rich languages.

Keywords: Grapheme-to-Phoneme, XCS, Graph-XCS, Reinforcement Learning, French, Lexique382, Phoneme Error Rate, Word Error Rate.
