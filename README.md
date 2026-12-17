![Cryptography Playground · Explore cryptography in the browser](./docs/assets/readme-masthead.svg)

An educational playground for experimenting with classical ciphers and modern cryptography basics.

---

# In-Browser Cryptography Playground

This project is an interactive, in-browser cryptography playground that allows users to experiment with classic and modern cryptography basics. It's designed for students, enthusiasts, and educators who want to learn and teach cryptography in a hands-on way.

## Features

*   **Classical Ciphers**: Caesar and Vigenère ciphers with real-time encryption and decryption.
*   **Hashing Tool**: SHA-256 and MD5 hashing with a real-time avalanche effect visualization.
*   **Symmetric Encryption**: AES encryption and decryption with session-based key generation.
*   **Brute Force Tool**: A brute-force tool to crack the Caesar cipher, with a progress bar and confetti on success.
*   **Modern UI**: A clean and intuitive user interface with a tab-based layout, theme switcher, and smooth animations.
*   **Explanatory Guidance**: Tooltips and an "About" section with a disclaimer.
*   **Accessibility**: ARIA attributes and keyboard navigation support.

## Setup

From the repository root, start a local-only server:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open <http://127.0.0.1:8000> in your browser. No build step or package installation is needed. A loopback address provides a [secure context](https://www.w3.org/TR/secure-contexts/), which the browser needs for Web Crypto operations.

## Technical Highlights

*   **Client-Side Cryptography**: All cryptographic operations are performed in the browser using the WebCrypto API. No data is sent to a server.
*   **Real-Time Updates**: The UI updates in real-time as you type, providing instant feedback.
*   **Educational Focus**: The project is designed to be an educational tool, with clear explanations and visualizations.

## Security Disclaimer

This project is for educational purposes only. The cryptographic functions provided here are not guaranteed to be secure. Do not use them to protect sensitive data.
