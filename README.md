# butter-fingers
A python library to generate highly realistic typos (fuzz-testing)

## Install

```sh
pip install git+https://github.com/alexyorke/butter-fingers
```

## Usage

```python
from butterfingers.butterfingers import butterfinger

print(butterfinger("The quick brown fox jumps over the lazy dog", prob=0.1))
```

`prob` (default `0.1`) controls how often a letter is swapped for a nearby key on a QWERTY keyboard. Capitalization is kept. The output is random, so it differs from run to run.

## Cited in

- [NL-Augmenter: A Framework for Task-Sensitive Natural Language Augmentation](https://aclanthology.org/2023.nejlt-1.5/) (NEJLT 2023, [arXiv:2112.02721](https://arxiv.org/abs/2112.02721))
- [The GEM Benchmark: Natural Language Generation, its Evaluation and Metrics](https://arxiv.org/abs/2102.01672) (arXiv:2102.01672)
- [Evaluating Robustness of Open Dialogue Summarization Models in the Presence of Naturally Occurring Variations](https://aclanthology.org/2024.nlp4convai-1.4/) (NLP4ConvAI 2024)
- [Robustness Evaluation of the German Extractive Question Answering Task](https://aclanthology.org/2025.coling-main.121/) (COLING 2025)

## Roadmap

Implement the following features:

- change probability that a typo will be made given that one has been
- account for hands shifting on keys (and that the user doesn't look up)
- add support for multiple types of keyboards (i.e dvorak)
- sticky shift key (user presses shift too early/late or for too long)
- probability user will notice typo and correct it
- add features to change how the user types based on how far away their hands are and what keys each hand presses (touch typing or other)
- add support for user pressing two keys at once
- increase probability of typo if the user is typing something all on one line (like typewriter) or decrease it
- change probability if the user has to switch between many different words (for example typing was then zebra since their hand is covering "a" and is hard to see the "z")
