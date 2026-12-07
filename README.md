# Shakespeare LSTM Text Generator
<a href="https://colab.research.google.com/github/hariomlohardev/shakespeare-LSTM/blob/main/gen.ipynb" target="_parent"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a>

A character-level LSTM neural network trained on the works of William Shakespeare. It is an part of My learning 

<p align="center">
  <img src="img/banner.jpg" width="100%" alt="Training loss curve">
</p>

## Demo

**Seed:** `ROMEO:`

**Generated output:**
```
ROMEO:
Now a fellow, as then, if he then are earn the seizmment compexarate poison what have lover it full of speak a great deast firsacted them pivented and and gentleman!

CLEOPATRA:
There's
mowther: he be it begg'd
Have his turn's fair, and did such theh good this have I know not, sir.

CRESSIDA:
That would a way contriat was your converous shall not do might see.

CLAUDIO:
We, if you have loyals that the state
the saye
To do me their brow'd him of eartheself to bear our drils. Then begin to all.
```

## Features

- Character-level text generation with an LSTM (simplest possible)
- It works but generate Gibberish (only sometimes)


## Model Architecture

| Layer | Details |
|-------|---------|
| Embedding | (63 ,128) |
| Emb Dropout | p=0.2 |
| LSTM | 128, 128 |
| LayerNorm | 128, |
| Dropout | p=0.2 |
| Dense (Softmax) | 63 |

**Hyperparameters:**
- Sequence length: 16
- Batch size: 128
- Epochs: 15
- Optimizer: Adam, lr=1e-2 , wd = 1e-3
- Loss: Mean Cross-Entropy



## Installation

```bash
git clone https://github.com/hariomlohardev/shakespeare-LSTM.git
cd shakespeare-LSTM
pip install -r requirements.txt
```

## Usage

**Generating Text:**
#### You can use Google colab by  <a href="https://colab.research.google.com/github/hariomlohardev/shakespeare-LSTM/blob/main/gen.ipynb" target="_parent"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a>




## Author

**Hariom Lohar**

- GitHub: [@hariomlohardev](https://github.com/hariomlohardev)
- LinkedIn: Hariom Lohar(https://linkedin.com/in/hariomlohar)
- Email: hariomlohar.new@gmail.com
- Portfolio: [hariomlohardev.github.io](https://hariomlohardev.github.io/)

Feel free to open an issue or reach out if you have questions or suggestions!
