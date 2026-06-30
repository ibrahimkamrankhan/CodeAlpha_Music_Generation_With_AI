# Music Generation with AI

A deep learning sequence model built using Recurrent Neural Networks (RNNs) to synthesize and structure original musical sequences.

## Features
- **MIDI Data Tokenization:** Parses polyphonic musical constructs using `music21`.
- **LSTM Architecture:** Leverages a multi-layer Long Short-Term Memory neural network to learn long-range temporal musical dependencies.
- **MIDI Synthesis:** Generates pitch sequences and serializes them directly to a standard playable `.mid` audio file.

## Libraries Used
- `music21`
- `tensorflow`
- `numpy`
