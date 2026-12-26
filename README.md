# Mozart Cipher

A browser-based musical encryption tool that transforms text into sequences of musical notes using graph traversal and harmonic relationships, with support for decryption and audio playback.

## Overview

Mozart Cipher explores an unconventional approach to encoding messages by representing text through musical note sequences.

The application maps characters to solfège syllables and uses a directed harmonic graph to generate sequences based on musical relationships. Users can select from 15 major keys, encrypt messages into musical sequences, decrypt sequences back into text, and listen to the resulting compositions.

The project combines JavaScript, graph-based algorithms, and browser audio synthesis to create an interactive experience at the intersection of music and computing.

## Features

- **Musical Encryption:** Converts text into sequences of solfège syllables, representing messages through musical notes.
- **Graph-Based Traversal:** Uses a directed graph and adjacency-list representation to navigate harmonic relationships and generate note sequences.
- **Multiple Musical Keys:** Supports 15 major keys, allowing users to generate sequences in different musical contexts.
- **Message Decryption:** Converts encoded musical note sequences back into their original text.
- **Audio Playback:** Uses Tone.js and piano samples to play generated musical sequences.
- **Interactive Interface:** Provides an accessible browser-based interface for encryption, decryption, key selection, and playback.

## How It Works

1. **Input:** The user enters a text message into the application.
2. **Character Mapping:** Characters are mapped to corresponding solfège syllables.
3. **Graph Traversal:** The application uses a directed harmonic graph to determine the musical sequence.
4. **Key Selection:** The selected musical key determines the context for generating the notes.
5. **Audio Generation:** The resulting sequence can be played using Tone.js.
6. **Decryption:** The encoded sequence can be processed in reverse to recover the original message.

## Technologies

- **JavaScript:** Core application logic, encryption, decryption, and graph traversal.
- **HTML:** Browser interface structure.
- **CSS / Tailwind CSS:** Application styling.
- **Tone.js:** Audio synthesis and playback.
- **Graph Data Structures:** Adjacency-list representation of directed harmonic relationships.

## Project Structure

```text
mozart-cipher/
├── index.html
├── app.js
├── logic.js
├── graph.js
├── audio.js
├── package.json
├── package-lock.json
└── src/
    ├── input.css
    └── output.css
```

## Getting Started

### Requirements

- A modern web browser
- Node.js and npm
- Internet connection for externally hosted audio dependencies

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/rinavlabs/mozart-cipher.git
   ```

2. Navigate to the project directory:

   ```bash
   cd mozart-cipher
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Open `index.html` in a browser or use a local development server:

   ```bash
   npx live-server
   ```

## Limitations

Mozart Cipher is an experimental musical encoding project, not a secure cryptographic system. Its note sequences should not be used to protect sensitive information.

Audio playback requires access to the externally hosted Tone.js library and piano samples.

## Future Improvements

- Expand the range of supported musical scales and modes.
- Improve the visual representation of generated note sequences.
- Add MIDI export functionality.
- Explore additional encoding methods and musical transformations.

## Acknowledgments

Developed as a final project for a Data Structures and Algorithms course in collaboration with **Justin Dai** and **Pranav Adiga**.

The project was a collaborative effort involving the design and implementation of musical encoding, graph-based algorithms, and audio playback.
