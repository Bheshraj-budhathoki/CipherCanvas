# CipherCanvas Demo Guide

## Quick Start Demo

Follow these steps to see CipherCanvas in action:

### 1. Basic Encryption
1. Enter text: `Hello, World! This is a secret message.`
2. Click "Add Layer" and select "Caesar Cipher"
3. Set shift value to `7`
4. Click "🔒 Encrypt"
5. See the encrypted result: `Olssv, Dvysk! Aopz pz h zljyla tlzzhnl.`

### 2. Multi-Layer Encryption
1. Keep the previous text
2. Add another layer: "Base64"
3. Click "🔒 Encrypt" again
4. Now your text is encrypted with both Caesar (shift 7) and Base64

### 3. Decryption
1. Click "🔓 Decrypt" to reverse the process
2. The layers are applied in reverse order automatically

### 4. Advanced Features

#### ROT13 Example
- Input: `The quick brown fox jumps over the lazy dog`
- Add ROT13 layer
- Output: `Gur dhvpx oebja sbk whzcf bire gur ynml qbt`

#### XOR Cipher Example
- Input: `Secret Message`
- Add XOR layer with key: `mykey`
- Encrypt to see the XOR result

#### Custom Cipher Example
- Input: `HELLO`
- Add Custom layer
- Use mapping: `{"H":"X", "E":"Y", "L":"Z", "O":"W"}`
- Output: `XYZLW`

### 5. Export Features
- Use "💾 Export" to save your encrypted text
- Use "💾 Export Config" to save your cipher layer configuration
- Use "📋 Copy" to copy results to clipboard

### 6. Theme Toggle
- Click the sun/moon icon to switch between dark and light themes

### 7. Layer Management
- Toggle layers on/off with the eye icon
- Remove layers with the trash icon
- Edit cipher keys with the edit icon
- Layers process in order: top to bottom for encryption, bottom to top for decryption

## Sample Configurations

### Configuration 1: Double Caesar
```json
{
  "layers": [
    {"type": "caesar", "key": 3, "isActive": true},
    {"type": "caesar", "key": 7, "isActive": true}
  ]
}
```

### Configuration 2: Military Grade (Just for Fun!)
```json
{
  "layers": [
    {"type": "caesar", "key": 13, "isActive": true},
    {"type": "base64", "isActive": true},
    {"type": "xor", "key": "topsecret", "isActive": true},
    {"type": "base64", "isActive": true}
  ]
}
```

### Configuration 3: Simple Obfuscation
```json
{
  "layers": [
    {"type": "rot13", "isActive": true},
    {"type": "base64", "isActive": true}
  ]
}
```

## Tips & Tricks

1. **Layer Order Matters**: The order of layers affects the final result
2. **Key Management**: Remember your keys! Without them, decryption is impossible
3. **Export Configs**: Save your layer configurations for reuse
4. **Text Analysis**: Check the entropy and character count for insights
5. **Offline Usage**: The app works completely offline once loaded
6. **Mobile Friendly**: Works great on phones and tablets too

## Educational Use Cases

- **Computer Science Classes**: Demonstrate different encryption algorithms
- **Cybersecurity Training**: Show how layered encryption works
- **Math Education**: Explore modular arithmetic with Caesar cipher
- **Creative Writing**: Create puzzles and codes for stories
- **Game Development**: Generate encrypted messages for games

Enjoy exploring the world of cryptography with CipherCanvas! 🎨🔐
