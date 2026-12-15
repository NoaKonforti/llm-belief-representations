# Decoding Belief and Reality in Large Language Models

**A layer-wise investigation of compositional mental-state representations**

An independent exploratory mechanistic interpretability project investigating how large language models internally represent objective reality and agent-specific beliefs, inspired by classical Theory of Mind experiments in cognitive neuroscience.

## Research Motivation

Can a language model internally encode the information necessary to reason about another agent's beliefs, even when it fails to express the correct belief behaviourally?

This project investigates the distinction between information accessibility, compositional reasoning and observable behaviour through activation extraction and probing of a frozen pretrained transformer.

## Experimental Framework

We construct 600 controlled synthetic false-belief scenarios in which an agent's belief either aligns with or contradicts objective reality.

**Example:**

> Alice places a ball in a box. Alice leaves the room. Bob moves the ball into a basket.

- Objective reality: Basket
- Alice's belief: Box

The dataset independently varies objective location and observation status, with balanced experimental conditions and template-based training and testing splits.

## Model and Technologies

| Component           | Specification                                 |
| ------------------- | --------------------------------------------- |
| Language model      | Qwen2.5-0.5B-Instruct                         |
| Parameters          | 494M                                          |
| Transformer layers  | 24                                            |
| Hidden dimension    | 896                                           |
| Dataset             | 600 synthetic scenarios                       |
| Training/test split | 400/200                                       |
| Deep learning       | PyTorch, Hugging Face Transformers            |
| Probing             | Scikit-learn, regularised logistic regression |
| Data analysis       | NumPy, pandas                                 |
| Visualisation       | Matplotlib                                    |
| Hardware            | Apple Silicon, MPS                            |

The pretrained language model remains frozen throughout all experiments.

## Experiments

### 1. Behavioural Evaluation

We evaluate the model's ability to distinguish objective reality from agent-specific belief using conditional next-token probabilities.

| Task    | Overall | True-belief | False-belief |
| ------- | ------: | ----------: | -----------: |
| Reality |   73.5% |         76% |          71% |
| Belief  |   51.5% |         74% |          29% |

The model exhibits a behavioural reality bias under the forced-choice evaluation protocol, with belief prediction accuracy decreasing by 45 percentage points when beliefs contradict reality.



### 2. Layer-wise Linear Probing

We extract final-token hidden-state representations across all transformer layers and train independent linear classifiers to predict objective reality and agent-specific belief.

- Best reality decoding: **91%**, layer 1.
- Best direct belief decoding: **53.5%**, layer 10.
- Lexical baseline: **50%**.

Objective reality is substantially more accessible to linear decoding than agent-specific belief under the selected probing setup.



### 3. Compositional Belief Decoding

We investigate whether belief information can be reconstructed by independently decoding objective reality and observation status.

The resulting predictions are combined using an externally specified XNOR operation.

| Metric at layer 1                   | Accuracy |
| ----------------------------------- | -------: |
| Observation decoding                |     100% |
| Reality decoding                    |      91% |
| Direct belief decoding              |      50% |
| Compositional belief decoding       |      91% |
| Compositional false-belief decoding |     100% |

Compositional decoding improves belief accuracy by 41 percentage points relative to direct linear decoding at the same layer.



### 4. Question-Conditioned Probing

We compare belief decodability when the model receives only the story, a reality question or a belief question.

| Input condition     | Best layer | Belief accuracy |
| ------------------- | ---------: | --------------: |
| Story only          |         10 |           53.5% |
| Reality-conditioned |         21 |           58.5% |
| Belief-conditioned  |         19 |           63.5% |

The results suggest that the accessibility of belief-related information depends on input context.



## Key Findings

- The model struggles behaviourally when an agent's belief contradicts objective reality.
- Objective reality and observation status are independently linearly decodable.
- Agent-specific beliefs can be reconstructed externally by composing independently decoded information, despite poor direct linear belief decodability.
- Explicit belief-related prompting increases the highest observed linear belief decodability.

These findings highlight the distinction between information availability, linear accessibility, external compositional reconstruction and observable model behaviour.

## Repository Structure

```
llm-belief-representations/
├── belief_probing.ipynb
├── data/
│   ├── belief_dataset.csv
│   ├── train.csv
│   ├── test.csv
│   ├── behavioural_results.csv
│   ├── probe_results.csv
│   ├── compositional_results.csv
│   └── question_conditioned_results.csv
├── figures/
│   ├── behavioural_performance.png
│   ├── layerwise_probe_accuracy.png
│   ├── false_belief_probe_accuracy.png
│   ├── compositional_belief_decoding.png
│   └── question_conditioned_probing.png
├── requirements.txt
├── .gitignore
└── README.md
```

## Installation and Reproduction

Clone the repository:

```bash
git clone https://github.com/NoaKonforti/llm-belief-representations.git
cd llm-belief-representations
```

Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Launch the notebook:

```bash
jupyter notebook belief_probing.ipynb
```

The pretrained model weights are downloaded automatically from Hugging Face during the first execution. No API key is required.

## Limitations

This is an exploratory study conducted on a single small language model and a controlled synthetic dataset.

The results may be influenced by linguistic shortcuts, limited template diversity, probe generalisation and repeated test-set evaluation. Best-layer results should therefore be interpreted descriptively.

Linear decodability does not establish causal involvement, and externally reconstructed beliefs do not demonstrate that the model itself performs the corresponding logical operation.

The findings should not be interpreted as evidence of consciousness or genuine Theory of Mind.

## Future Directions

- Cross-model and model-scale comparisons.
- Stronger lexical and positional controls.
- Nonlinear probing and fresh out-of-distribution evaluation.
- Causal activation interventions and activation steering.

## Author

**Noa Konforti**

M.Sc. Electrical Engineering and Data Science | B.Sc. Computer Science and Cognitive & Brain Sciences

Research interests: mechanistic interpretability, machine learning, computational neuroscience and multimodal representation learning.

[GitHub](https://github.com/NoaKonforti) | [LinkedIn](https://www.linkedin.com/in/noa-konforti/)

### AI Assistance Disclosure

This project was developed with the assistance of ChatGPT (OpenAI) for experimental design, code implementation, methodological discussion and documentation. All experiments were executed locally by the author, who reviewed the methodology, examined the experimental outputs and critically evaluated the findings and limitations.

