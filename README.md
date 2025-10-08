# CipherCanvas - Visual Encryption Playground

A modern, interactive web application for experimenting with various encryption algorithms. Built with React.js, Tailwind CSS, Zustand, and Framer Motion.

![CipherCanvas](https://img.shields.io/badge/CipherCanvas-Visual%20Encryption-cyan)
![React](https://img.shields.io/badge/React-18.2.0-blue)
![Tailwind](https://img.shields.io/badge/Tailwind-3.3.2-cyan)
![Zustand](https://img.shields.io/badge/Zustand-4.4.1-orange)

## 🚀 Features

- **Multiple Cipher Algorithms**: Caesar, ROT13, Base64, XOR, and Custom ciphers
- **Visual Layer Management**: Stack multiple encryption layers with visual feedback
- **Real-time Processing**: Instant encryption and decryption as you type
- **Export & Save**: Export results and save configurations locally
- **Offline Ready**: Works completely offline, no internet required
- **Responsive Design**: Works perfectly on desktop, tablet, and mobile
- **Dark/Light Mode**: Toggle between themes
- **Persistent Storage**: Automatically saves your work to localStorage

## 🎯 Supported Ciphers

1. **Caesar Cipher** - Shifts each letter by a specified number of positions
2. **ROT13** - A special case of Caesar cipher with a fixed shift of 13
3. **Base64** - Encodes text using Base64 encoding
4. **XOR Cipher** - XORs each character with a repeating key
5. **Custom Cipher** - Define your own character substitution mappings

## 🛠️ Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd ciphercanvas
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

4. Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

## 📦 Build for Production

```bash
npm run build
```

This builds the app for production to the `build` folder.

## 🚀 Deploy to Vercel

1. Install Vercel CLI:
```bash
npm i -g vercel
```

2. Deploy:
```bash
vercel deploy
```

## 🎨 Tech Stack

- **Frontend**: React.js 18.2.0
- **Styling**: Tailwind CSS 3.3.2
- **State Management**: Zustand 4.4.1
- **Animations**: Framer Motion 10.16.4
- **File Export**: FileSaver.js 2.0.5
- **Canvas Graphics**: Konva.js 9.2.0 (optional)

## 🔧 Project Structure

```
src/
├── components/
│   ├── CipherInput.jsx      # Text input component
│   ├── CipherOutput.jsx     # Text output component
│   ├── CipherLayerCard.jsx  # Individual cipher layer
│   └── CipherManager.jsx    # Layer management interface
├── logic/
│   ├── caesar.js           # Caesar cipher implementation
│   ├── rot13.js            # ROT13 cipher implementation
│   ├── base64.js           # Base64 encoding/decoding
│   ├── xor.js              # XOR cipher implementation
│   └── customCipher.js     # Custom cipher implementation
├── store/
│   └── cipherStore.js      # Zustand state management
├── App.jsx                 # Main application component
├── main.jsx               # Application entry point
├── index.css              # Global styles and Tailwind imports
└── utils.js               # Utility functions
```

## 🎮 How to Use

1. **Enter Text**: Type or paste your text in the input area
2. **Add Cipher Layers**: Click "Add Layer" and select a cipher algorithm
3. **Configure Keys**: Set encryption keys for ciphers that require them
4. **Encrypt/Decrypt**: Use the encrypt/decrypt buttons to process your text
5. **Layer Management**: Toggle, reorder, or remove cipher layers as needed
6. **Export Results**: Save your encrypted text or cipher configuration

## 🔐 Cipher Examples

### Caesar Cipher
- **Input**: "Hello World"
- **Key**: 3
- **Output**: "Khoor Zruog"

### ROT13
- **Input**: "Hello World"
- **Output**: "Uryyb Jbeyq"

### Base64
- **Input**: "Hello World"
- **Output**: "SGVsbG8gV29ybGQ="

### XOR Cipher
- **Input**: "Hello World"
- **Key**: "secret"
- **Output**: "?*??%c?%??*"

## 🎨 Customization

### Adding New Ciphers

1. Create a new cipher file in `src/logic/`
2. Implement encrypt and decrypt functions
3. Export a cipher object with metadata
4. Add to `availableCiphers` in `cipherStore.js`

Example:
```javascript
export const myCipher = {
  name: 'My Cipher',
  encrypt: (text, key) => { /* implementation */ },
  decrypt: (text, key) => { /* implementation */ },
  requiresKey: true,
  keyLabel: 'Key',
  keyType: 'text',
  defaultKey: 'default',
  description: 'My custom cipher algorithm'
};
```

### Styling

The app uses Tailwind CSS with custom cyber-themed classes:
- `cyber-border` - Glowing border effect
- `cyber-button` - Styled button with hover effects
- `cyber-input` - Input field with cyber styling
- `glow-text` - Text with glow effect

## 🔒 Security Note

This application is designed for educational and experimental purposes. The cipher implementations are not intended for securing sensitive data in production environments.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 🐛 Bug Reports

If you find a bug, please open an issue with a detailed description and steps to reproduce.

---

Built with ❤️ using React.js and modern web technologies.
