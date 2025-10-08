# C147/247 Final Project

**In this project, we implemented 4 different models, selected the optimal hyper-parameters for each of them, trained them and compared their performances with the baseline model.**

## Setup

We used exactly the same environment as mentioned in the original project readme.

```shell
conda env create -f environment.yml
conda activate emg2qwerty
pip install -e .
```

## Data

We used the "single_user" dataset to train and evaluate all our models.

## Training

To train and evaluate our models or baseline model, simply run the following commands:

- CNN(Baseline):

```shell
python -m emg2qwerty.train
```

- BiLSTM:

```shell
python -m emg2qwerty.train \
  model=tds_lstm_ctc
```

- BiLSTM + CNN:

```shell
python -m emg2qwerty.train \
  model=tds_conv_lstm_ctc
```

- Transformer:

```shell
python -m emg2qwerty.train \
  model=tds_transformer_ctc \
  optimizer=adamW
```

- Transformer + CNN:

```shell
python -m emg2qwerty.train \
  model=tds_conv_transformer_ctc \
  optimizer=adamW
```

## Our Best Model

The best model that we obtain is stored as **our_best_model/best.ckpt**. To test it, run the following command:

```shell
python -m emg2qwerty.train \
  model=tds_lstm_ctc \
  checkpoint="our_best_model/best.ckpt" \
  train=False
```

By training our BiLSTM model with default hyper-parameters that we set, hopefully you can obtain the same result.

## Authors

This project was collaboratively developed by the following contributors:

| Name                | UID                       |  Contact                 |
|---------------------|---------------------------|--------------------------|
| **LiWei Tan**       | 206530851                 | liweitan0731@g.ucla.edu  |
| **TianXiang Xing**  | 006530550                 | andrewxing43@g.ucla.edu  |
| **Junrui Zhu**      | 606530444                 | zhujr24@g.ucla.edu       |
| **ZiHeng Li**       | 906529910                 | liziheng316@gmail.com    |
---

