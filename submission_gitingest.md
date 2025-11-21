Advanced Time Series Forecasting with Attention-Based Transformers

Submitted By: Sanjay C


---

1. Introduction

In this project, I worked on forecasting monthly sunspot values using two models:

1. LSTM model – used as the baseline


2. Transformer model – the advanced model required by the project



The goal was to understand how Transformers work for time-series forecasting and compare their performance with a simple LSTM.


---

2. Dataset Used

I used the Monthly Sunspots Dataset, which contains the number of sunspots recorded every month.

Columns: Month, Sunspots

Source: Public dataset from Jason Brownlee’s repository

The column used for training: Sunspots


Sunspots naturally follow 11-year cycles, so it is a good dataset to test time-series models.


---

3. Preprocessing Steps

To prepare the data:

Loaded the CSV file

Selected only the Sunspots column

Scaled values between 0 and 1

Created sequences of 24 previous months to predict next 1 month

Split the dataset into:

70% training

15% validation

15% testing



This made the data ready for training both LSTM and Transformer models.


---

4. Models Implemented

4.1 LSTM Model (Baseline)

1 LSTM layer with 64 hidden units

Fully connected layer for output

Worked well for short time-series patterns


4.2 Transformer Model

I built a custom Transformer encoder from scratch using PyTorch:

Input projection

Positional encoding

2 self-attention layers

Multi-head attention (4 heads)

Feed forward network

Output layer


The Transformer is able to learn long-term dependencies using self-attention.


---

5. Training Details

Optimizer: Adam

Learning Rate: 0.001

Loss: MSE

Batch Size: 32

LSTM trained for 40 epochs

Transformer trained for 60 epochs

Gradient clipping was used to prevent exploding gradients


Both models were trained using training data and validated using validation data.


---

6. Evaluation Results

LSTM Results

MAE: 13.3269

RMSE: 17.9809


Transformer Results

MAE: 15.3358

RMSE: 20.3661



---

7. Result Interpretation

In my results, the LSTM model performed better than the Transformer.
This happened mainly because:

The dataset is small, and Transformers usually need more data.

LSTMs perform well on small sequential datasets.


Even though the Transformer did not beat the LSTM, it still:

Learned the overall pattern

Produced similar wave-like predictions

Generated attention scores showing what time steps were more important



---

8. Forecast Visualization

The forecast plot shows the actual sunspot values and the Transformer’s predictions.

(Attach your forecast.png here)


---

9. Attention Heatmap

The attention heatmap shows which past time steps the Transformer focused on while predicting the next value.

(Attach your attention_heatmap.png here)


---

10. Challenges Faced

Some issues I faced:

Column name mismatch (‘Sunspots’ vs ‘SUNACTIVITY’)

Transformer attention tensor conversion error

Dataset download issues

Transformer giving higher error than LSTM


I solved all these step-by-step and made the model work correctly.


---

11. Conclusion

Through this project, I learned:

How to prepare a time-series dataset

How LSTM and Transformer models work

How attention helps understand model decisions

How to compare forecasting models using MAE and RMSE

How to fix common errors in deep learning projects


This project helped me understand both LSTM and Transformer models better and gave me confidence in handling time-series forecasting tasks.