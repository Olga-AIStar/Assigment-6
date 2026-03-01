Order of COde execution:
    - Run part D
    - Run part A 
    - Run part B


**D1. Split (same split used for both models)**
------------------------------------------------------------------------------------------
                      Summary of Dataset Splits                       
------------------------------------------------------------------------------------------
Split                | Var Name             |       Sentenses |          Tokens
------------------------------------------------------------------------------------------
Training set         | train_docs           |           3,698 |          77,918
Validation set       | val_docs             |             462 |          10,264
Test set             | test_docs            |             463 |           9,656
------------------------------------------------------------------------------------------

min frequency for vocab inclusion: 3
Number of unique tokens in training set: 11412
Number of total tokens in training set: 77918
Vocabulary size: 3528


**A1. Train a Trigram Language Model**


* Which model you used - All 3 
    - MLE , Laplace, Lidstone  
     
* Which smoothing method (if any)  
    - Laplace Smoothing Method: Add-1 Smoothing. This method adds 1 to the count of every possible n-gram in the vocabulary, ensuring that no n-gram has a probability of exactly zero.
    - Lidstone - adds a custom value γ (gamma), usually between 0 and 1. I used 0.1

Laplace vs Lidstone : Lidstone is helpful because adding a full 1 (Laplace) to every possible n-gram can sometimes "over-smooth" the model, stealing too much probability from words you actually saw to give to words you didn't.

 
* Why smoothing is necessary:

    In a standard MLE (Maximum Likelihood Estimation) model, if the model encounters a sequence of words it hasn't seen during training (like "is a pizza" if "pizza" wasn't in the training data), it assigns it a probability of 0.

    This is problematic because:

        The "Black Swan" Problem: Just because a sequence didn't appear in your specific training set doesn't mean it is impossible in the real world.

        Product of Probabilities: Since sentence probability is calculated by multiplying n-gram probabilities together, a single zero-probability n-gram will make the entire sentence probability zero, effectively "breaking" the model's ability to evaluate new text.

**A2. Evaluate with Perplexity**

Gotten results:
    MLE test perplexity inf
    MLE val perplexity inf

    Laplace test perplexity 854.2574158853209
    Laplace val perplexity 903.2755675070545

    Lidstone test perplexity 538.9648181678579
    Lidstone val perplexity 566.6499158954604

### Perplexity : 
- the lower the number is better
- A perfect model (predicting the exact word every time) would have a perplexity of 1.
- A typical n-gram model usually lands between 50 and 500, depending on the text, therefor best model is Lidstone

#### Factors That Affect Perplexity
- N-Gram size : increasing n-gram usually decreases perplexity
- The Smoothing Method: smoothing choice directly changes the perplexity result. **Laplace (Add-1)** often gives higher (worse) perplexity than **Lidstone (Add-0.01)** because adding a full 1 to every unseen word "steals" too much probability from the likely words.
- Vocabulary Size and <UNK> Tokens: This is the "Perplexity Paradox." If you have a very small vocabulary and turn almost every word into <UNK>, your perplexity will look unnaturally low. Why? Because it’s very easy for a model to predict the <UNK> token if it appears everywhere. Always compare models using the exact same vocabulary.
- Data Domain Match: If to train a model on medical journals and test it on Twitter posts, the perplexity will be massive. The "surprise" comes from the fact that the word distributions are completely different. 


**A4. Text Generation**

Generate 3 short text samples (at least 30 tokens each).

Briefly comment:

* Are they grammatical? 

    MLE: Mostly ungrammatical fragments (Sample 2 is a "word salad"). Because MLE relies strictly on seen patterns, it often gets stuck in loops or abrupt endings.

    Laplace: Poor. It tends to produce "stop-word soup" (e.g., "...who will and started the to last..."). This happens because Laplace smoothing over-assigns probability to very common words like "the" and "to."

    Lidstone: Surprisingly good, particularly Sample 1. It maintains local syntactic structures better than the others, likely because the smoothing parameter (γ) is less aggressive than Laplace's.



* Are they coherent?  
    MLE/Laplace: Not coherent. While they might string together 2–3 words that make sense , the overall meaning vanishes quickly.

    Lidstone: Highest relative coherence. 

* What limitations do you observe?

    The "Zero Probability" Trap (MLE): MLE can only generate what it has seen exactly. 

    Short-Term Memory: All three models suffer from the n−1 limitation. Since they only look at the previous 2 words (in a trigram model), they cannot maintain a topic from the beginning of a sentence to the end.



#  Part B

- Your training loss plot 
    - see output in jupyter notebook

- Validation perplexity per epoch (printed)
    Epoch 01 | train loss: 3.5964 | val ppl: 238.54 | duration: 27.72s 
    Epoch 02 | train loss: 1.5139 | val ppl: 828.30 | duration: 26.74s 
    Epoch 03 | train loss: 0.8680 | val ppl: 2070.84 | duration: 26.50s 
    Epoch 04 | train loss: 0.6404 | val ppl: 3875.72 | duration: 26.67s 
    Epoch 05 | train loss: 0.5362 | val ppl: 6209.02 | duration: 25.97s 


- Final test perplexity
    Test perplexity: 6016.147406757837

- 3 generated samples (30+ tokens each) with brief comments
    sample 1 <bos> he said he <unk> <unk> from the steel strike <eos>
    sample 2 <bos> <unk> <unk> of texas tech against north <unk> approved the south <unk> and other large cities get money which cotten felt could better be spent providing water for rural texas <eos>
    sample 3 <bos> their first three <unk> of <unk> <unk> establishment of which is to <unk> his firm passes on <unk> with gold and they are accused needed but just <unk> rapidly nearing <unk> committee by barnett mills of an <unk> later <eos>


    1. Are they grammatical?

    Sample 1: grammatical. This is a simple structure that the model likely saw. 
    Sample 2: It manages a complex clausal structure
    Sample 3: Grammaticaly wrong.

    2. Observed Limitations
        a lot of <unk> which leads to context lost 





