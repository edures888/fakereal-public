Attempt for [FakeReal 2025 Kaggle](https://www.kaggle.com/competitions/fake-or-real-the-impostor-hunt)

---

Achieved rank 32/994 with pairwise accuracy of 0.921 with simple Siamese Net (bi-encoder) approach with Binary Cross Entropy loss on preference logits (predicting Text 1 as Real vs Text 2 as Real).
Additional loss components:
- Contrastive margin loss: Enforces fixed embedding distance between fake-real pairs
- NT-Xent (InfoNCE) loss: Pulling in-batch positive/real samples together and pushing negative/fake ones away

Synthetic data generation efforts did not offer better test performance.
Explored:
- (Model) Teacher Student Pseudo-label learning
- (Data) Synthetic data generation using texts of similar content: [SciNews](https://huggingface.co/datasets/dongqi-me/SciNews) and [WIESP2022-NER](https://huggingface.co/datasets/adsabs/WIESP2022-NER)
  - Paraphrasing using 7B decoder language models (including Contrastive decoding for diversity)
  - Paraphrasing using lightweight encoder-decoder models e.g. Google's T5

The files included are the salvaged files available on Kaggle, excluding those lost on local WSL.