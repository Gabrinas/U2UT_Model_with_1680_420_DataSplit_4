## Model Architecture and Hyperparameters

The proposed model consists of four main components: a **Conformer Encoder**, a **GRU-based Phoneme Decoder**, a **Multi-Head Cross-Attention Module**, and an **LSTM-based Synthesizer**.

### 1. Conformer Encoder
- **Number of layers:** 4
- **Model dimension (`d_model`):** 256
- **Feed-forward dimension (`d_ff`):** 512
- **Number of attention heads:** 4
- **Convolution kernel size:** 15
- **Dropout rate:** 0.2
- **Input dimension:** 256

### 2. Phoneme Decoder (GRU)
- **Architecture:** Gated Recurrent Unit (GRU)
- **Vocabulary size:** 500
- **Model dimension (`d_model`):** 256
- **Hidden size:** 256
- **Number of layers:** 1
- **Dropout rate:** 0.2

### 3. Multi-Head Cross-Attention
- **Model dimension (`d_model`):** 256
- **Number of attention heads:** 4
- **Dropout rate:** 0.2
- **Positional encoding:** Disabled (`False`)

### 4. Synthesizer (LSTM)
- **Architecture:** Long Short-Term Memory (LSTM)
- **Model dimension (`d_model`):** 256
- **Recurrent hidden dimension (`rnn_dim`):** 256
- **Vocabulary size:** 500
- **Vocabulary type:** Yoruba units

## Training Configuration

The model is trained using the **Adam optimizer** and **Cross-Entropy Loss** with label smoothing.

- **Optimizer:** Adam
- **Learning rate:** `1e-4`
- **Loss function:** Cross-Entropy Loss (`nn.CrossEntropyLoss`)
- **Label smoothing:** 0.1
- **Padding handling:** Padding tokens excluded from loss computation using `ignore_index=pad_token`
- **Batch size:** 16
- **Sequence length:** 600

## Dataset Configuration

The dataset contains **2,100 samples**, divided into an 80:20 training and validation split.

- **Total samples:** 2,100
- **Training samples:** 1,680 (80%)
- **Validation samples:** 420 (20%)
- **Maximum sequence length:** 600
