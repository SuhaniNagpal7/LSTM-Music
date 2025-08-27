# LSTM Music

A deep learning project that generates original music using Long Short-Term Memory (LSTM) neural networks trained on a collection of MIDI files from video game soundtracks.

## 🎵 Project Overview

This project implements an LSTM-based music generation system that learns patterns from MIDI files and creates new musical compositions. The model is trained on a diverse dataset of 82 MIDI files, primarily consisting of piano arrangements from popular video game soundtracks including Final Fantasy, Kingdom Hearts, Zelda, and other classic games.

## 🏗️ Architecture

### Model Structure
The neural network uses a sophisticated LSTM architecture with the following layers:

- **Input Layer**: Accepts sequences of 100 notes/chords
- **LSTM Layer 1**: 512 units with return sequences
- **Dropout Layer**: 30% dropout for regularization
- **LSTM Layer 2**: 512 units with return sequences  
- **Dropout Layer**: 30% dropout for regularization
- **LSTM Layer 3**: 512 units (final LSTM layer)
- **Dense Layer**: 256 units
- **Dropout Layer**: 30% dropout for regularization
- **Output Layer**: Dense layer with softmax activation (326 classes)

**Total Parameters**: 5,466,182 trainable parameters

### Training Details
- **Sequence Length**: 100 notes/chords
- **Vocabulary Size**: 326 unique musical elements
- **Training Patterns**: 45,872 sequences
- **Loss Function**: Categorical Crossentropy
- **Optimizer**: RMSprop
- **Batch Size**: 512
- **Epochs**: 50 (with early stopping)

## 📊 Dataset

The training dataset contains **82 MIDI files** with a total of **45,972 notes/chords**:

### Genre Distribution
- **Final Fantasy Series**: Battle themes, character themes, world themes
- **Kingdom Hearts**: Dearly Beloved, Traverse Town
- **Zelda Series**: Overworld themes
- **Other RPGs**: Various piano arrangements

### Musical Elements
- **Single Notes**: Individual piano notes (e.g., 'C4', 'F#5')
- **Chords**: Multi-note combinations (e.g., '4+9', '5+9')
- **Instruments**: Primarily piano-focused arrangements

## 🚀 Installation & Setup

### Prerequisites
- Python 3.7+
- Jupyter Notebook
- Sufficient RAM (8GB+ recommended for training)

### Dependencies
Install the required packages:

```bash
pip install -r requirements.txt
```

### Required Packages
```
music21      # MIDI file processing and music analysis
numpy        # Numerical computations
keras        # Deep learning framework
glob         # File pattern matching
```

## 📖 Usage

### 1. Data Processing
The notebook automatically processes all MIDI files in the `midi_songs/` directory:

```python
# Extract notes and chords from MIDI files
notes = []
for file in glob.glob("midi_songs/*.mid"):
    midi = converter.parse(file)
    # Process notes and chords...
```

### 2. Model Training
The model is trained using the processed sequences:

```python
# Training configuration
model.fit(normalised_network_input, network_output, 
          epochs=100, batch_size=512, 
          callbacks=[checkpoint])
```

**Note**: Training is computationally intensive and may take several hours depending on your hardware.

### 3. Music Generation
Generate new music using the trained model:

```python
# Generate 200 notes
prediction_output = []
for note_index in range(200):
    # Predict next note/chord
    prediction = model.predict(prediction_input)
    # Add to output sequence
```

### 4. Output
The generated music is saved as a MIDI file:

```python
# Convert predictions to MIDI
midi_stream = stream.Stream(output_notes)
midi_stream.write('midi', fp='test_output.mid')
```

## 🎼 Musical Features

### Input Processing
- **Note Extraction**: Individual notes are extracted as pitch names (e.g., 'C4', 'F#5')
- **Chord Processing**: Chords are represented as concatenated note indices (e.g., '4+9')
- **Sequence Creation**: Sliding window approach with 100-note sequences

### Output Generation
- **Note Prediction**: Model predicts the next note/chord in the sequence
- **Chord Reconstruction**: Predicted chord indices are converted back to musical notes
- **MIDI Export**: Generated music is exported as playable MIDI files

## 🔧 Customization

### Training Parameters
- **Sequence Length**: Modify `sequence_length` variable (default: 100)
- **Model Architecture**: Adjust LSTM units and layers in the model definition
- **Training Duration**: Change epochs and batch size for different training regimes

### Dataset
- **Add MIDI Files**: Place new MIDI files in the `midi_songs/` directory
- **Genre Focus**: Use genre-specific datasets for targeted music generation
- **Instrument Types**: Modify instrument extraction for different instrument types

## 📈 Performance

### Training Metrics
- **Final Loss**: 0.1883 (achieved at epoch 50)
- **Model Size**: ~42MB (saved weights)
- **Training Time**: Several hours on CPU, faster on GPU

### Generation Quality
- **Coherence**: Generated sequences maintain musical structure
- **Variety**: Model produces diverse musical patterns
- **Length**: Configurable output length (default: 200 notes)

## 🎯 Use Cases

- **Music Composition**: Generate original musical pieces
- **Creative Inspiration**: Use as a starting point for composers
- **Educational Tool**: Study music theory and composition patterns
- **Game Development**: Create background music for games
- **Research**: Explore AI-generated music and creativity

## 🔮 Future Enhancements

- **Multi-instrument Support**: Extend beyond piano to full orchestras
- **Style Transfer**: Generate music in specific composer styles
- **Real-time Generation**: Interactive music generation
- **Web Interface**: User-friendly web application
- **Advanced Architectures**: Implement attention mechanisms and transformers

## 📚 Technical Details

### Data Preprocessing
1. **MIDI Parsing**: Extract notes and chords using music21
2. **Normalization**: Convert musical elements to numerical indices
3. **Sequence Creation**: Create training sequences with sliding windows
4. **One-hot Encoding**: Convert target notes to categorical format

### Model Training
1. **Architecture Setup**: Define LSTM layers with dropout regularization
2. **Compilation**: Configure loss function and optimizer
3. **Checkpointing**: Save best models during training
4. **Early Stopping**: Prevent overfitting with validation monitoring

### Music Generation
1. **Seed Selection**: Choose random starting sequence
2. **Iterative Prediction**: Generate notes one at a time
3. **Post-processing**: Convert predictions back to musical notation
4. **MIDI Export**: Create playable output files

