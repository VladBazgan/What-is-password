# What Is Password

**Generate. Copy. Stay secure.**

## 🚀 Try It Online

[![Try It Online](https://img.shields.io/badge/TRY_IT_ONLINE-Launch_Application-2ea44f?style=for-the-badge&logo=github)](https://vladbazgan.github.io/What-is-password/)

**[Open What Is Password](https://vladbazgan.github.io/What-is-password/)**

[Download the latest release](https://github.com/VladBazgan/What-is-password/releases/latest)

---

![Version](https://img.shields.io/badge/version-1.2.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Online-success)
![Privacy](https://img.shields.io/badge/privacy-first-purple)
![Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen)
![Price](https://img.shields.io/badge/price-free-brightgreen)
![Open Source](https://img.shields.io/badge/open-source-orange)
![Security](https://img.shields.io/badge/security-Web%20Crypto-blue)
![Dictionary](https://img.shields.io/badge/dictionary-370105%20words-blue)

## 📖 About

What Is Password is a free, open-source password generation, developer tools and security analysis application that runs directly in your browser.

Built with HTML, CSS and Vanilla JavaScript in a single HTML file, with no external application dependencies.

Our goal is to make password security simple, accessible and private for everyone.

No accounts. No advertisements. No subscriptions.

## ✨ Features

### 🎯 Smart Generation Modes

Available for passwords, PINs and passphrases.

#### Recommended Mode

- Purpose-based generation presets.
- Recommended password lengths.
- Recommended PIN configurations.
- Recommended passphrase configurations.
- Automatic configuration based on the intended use.
- Easy access to manual customization.

#### Manual Mode

- Full control over generation settings.
- Custom lengths and configurations.
- Advanced customization options.
- No mandatory presets.

### 🔑 Password Generator

- Generate passwords from 8 to 256 characters.
- Quick length presets: 8, 16, 32, 64, 128 and 256.
- Uppercase and lowercase letters.
- Numbers and special symbols.
- Custom character support.
- Custom character exclusion.
- Ambiguous character exclusion.
- Pronounceable password generation.
- Purpose-based password presets.
- Recommended and Manual modes.
- Password strength indicator.
- Password entropy estimation.
- Cryptographically secure random generation.

### 🔢 PIN Generator

- Generate numeric PIN codes.
- Recommended and Manual modes.
- Purpose-based PIN presets.
- Custom PIN length.
- Quick length presets.
- Cryptographically secure random generation.
- Copy and export generated PINs.

### 📝 Passphrase Generator

- Integrated English dictionary containing 370,105 words.
- Recommended and Manual modes.
- Purpose-based passphrase presets.
- Custom word count.
- Quick word count presets.
- No duplicate words within a generated passphrase.
- Entropy estimation.
- Fully offline dictionary access.
- No external dictionary downloads required.

### 👤 Username Generator

- Generate random usernames.
- Useful for online accounts and applications.
- Local generation.
- Clipboard and export support.

### 🔐 Recovery Key Generator

- Generate random recovery keys.
- Cryptographically secure random generation.
- Local generation without external services.

Generated recovery keys are random secrets and are not automatically registered with any third-party account or recovery service.

### 🛠️ Developer Tools

#### UUID Generator

- Generate UUID version 4 identifiers.
- Useful for software development and testing.
- Local generation.

#### HEX Generator

- Generate random hexadecimal tokens.
- Useful for development and testing.
- Cryptographically secure random generation.

#### Base64 Generator

- Generate random Base64-encoded tokens.
- Useful for software development and testing.
- Local generation.

Base64 is an encoding format, not an encryption algorithm.

### 🛡️ Password Checker

- Password security score from 0 to 100.
- Five password strength levels.
- Password length analysis.
- Character diversity analysis.
- Common password detection.
- Dictionary-based analysis.
- Predictable sequence detection.
- Repeated character detection.
- Estimated password cracking time.
- Security recommendations.
- Show, hide and clear password controls.
- Local password strength analysis.

### 🌐 Compromised Password Checker

Optional online password breach checking powered by Have I Been Pwned.

- Check whether a password appears in known breach datasets.
- Uses the Pwned Passwords API.
- Uses the k-anonymity model.
- Calculates the SHA-1 hash locally.
- Sends only the first five hexadecimal characters of the hash.
- Compares matching hash suffixes locally.
- Does not transmit the original password.
- Does not transmit the complete password hash.
- No API key required.
- No account required.

An internet connection is required only for this optional online check.

A password not found in the breach database is not necessarily secure or uncompromised.

### 🎨 User Interface

- Modern and responsive design.
- Compact layout with reduced scrolling.
- Improved navigation.
- Dedicated Password, PIN, Passphrase, Tools and Check sections.
- Light theme.
- Dark theme.
- System theme.
- English language support.
- Romanian language support.
- Smooth animations.
- Desktop and mobile support.
- About section.
- Automatic copyright year updates.

### 📥 Export and Clipboard

- Copy generated passwords to the clipboard.
- Download generated passwords as TXT files.
- Download generated passwords as CSV files.
- No account required.

### 🌍 Availability

- Completely free.
- Open source.
- No advertisements.
- No subscriptions.
- No registration required.
- Online and offline generation.
- No installation required.
- No external application dependencies.
- Optional online breach checking.

## 🚀 Getting Started

### Online

1. Visit the [official website](https://vladbazgan.github.io/What-is-password/).
2. Select Password, PIN, Passphrase, Tools or Check.
3. Choose Recommended or Manual mode where available.
4. Customize your settings.
5. Generate or analyze your password.
6. Copy or download your generated result.

### Offline

1. Download `index.html` from the repository or the latest release.
2. Open the HTML file in your web browser.
3. Start using the application.

No installation or additional files are required.

The English dictionary is embedded directly into the HTML file.

All generators and local security analysis features can be used without an internet connection.

The optional compromised password checker requires internet access and may require a compatible browser context.

## 🔒 Security and Privacy

Passwords are generated locally using the Web Crypto API (`crypto.getRandomValues()`).

Privacy is a core principle of What Is Password.

- No plaintext passwords transmitted to external servers.
- No tracking scripts inside the application.
- No password collection.
- No persistent password storage.
- No external APIs required for local generation.
- No external application dependencies.
- Local password strength analysis.
- Cryptographically secure random generation.
- No account or personal information required.
- Optional online breach checking.

### Optional Online Breach Checking

What Is Password integrates the Pwned Passwords API provided by Have I Been Pwned.

The verification process works as follows:

1. The password is hashed locally using SHA-1.
2. Only the first five hexadecimal characters of the hash are sent to the Pwned Passwords API.
3. The API returns matching hash suffixes.
4. The application compares the results locally.
5. The result is displayed to the user.

Neither the original password nor its complete hash is sent to the external service.

The external service may receive standard connection information, including the user's IP address.

SHA-1 is used for compatibility with the Pwned Passwords API, not as a recommended password storage algorithm.

For maximum privacy, use the application offline and avoid the optional online check.

### Important Security Notes

- Copied passwords may remain in your system clipboard history.
- Exported TXT and CSV files contain passwords in plain text.
- Password strength, entropy and cracking time indicators provide estimates, not guarantees of security.
- Actual cracking time depends on hardware, attack methods, hashing algorithms and other factors.
- Pronounceable passwords may have lower entropy than fully random passwords of the same length.
- A password not found in a breach database is not guaranteed to be safe.
- Random recovery keys are not automatically associated with external accounts.
- GitHub Pages may collect standard hosting and access information.
- Have I Been Pwned may receive standard connection information during optional online checks.
- For maximum privacy, download and use the application offline.
- Always use a unique password for each account.
- Enable multi-factor authentication whenever possible.
- Never share your passwords with other people.
- Use a trusted password manager to store your passwords securely.

## 🛠️ Technologies

- HTML5
- CSS3
- Vanilla JavaScript
- Web Crypto API
- Clipboard API
- Local Storage API
- Fetch API
- Pwned Passwords API (optional)
- GitHub Pages

## 📁 Project Structure

    What-is-password/
    ├── index.html
    ├── README.md
    └── LICENSE

- `index.html` - Complete application, including the English dictionary.
- `README.md` - Project documentation.
- `LICENSE` - MIT License.

## 📚 Third-Party Resources

### English Dictionary

This project uses an English word list from
[dwyl/english-words](https://github.com/dwyl/english-words),
released into the public domain under The Unlicense.

- Dictionary: [words_alpha.txt](https://github.com/dwyl/english-words/blob/master/words_alpha.txt)
- Total words: 370,105
- Dictionary license: [The Unlicense](https://unlicense.org/)
- Integration: Embedded directly into the HTML file.

### Have I Been Pwned

Optional compromised password checking is powered by the Pwned Passwords API.

- Provider: [Have I Been Pwned](https://haveibeenpwned.com/)
- API documentation: [Pwned Passwords API](https://haveibeenpwned.com/API/v3#PwnedPasswords)
- Terms of use: [Terms of Use](https://haveibeenpwned.com/TermsOfUse)
- Privacy model: k-anonymity.
- Integration: Optional online service.

What Is Password is an independent open-source project and is not affiliated with or endorsed by Have I Been Pwned.

The What Is Password application is licensed under the MIT License. Third-party resources and services remain subject to their respective licenses and terms.

## 🌐 Official Website and Hosting

What Is Password is hosted using GitHub Pages.

- Official website: https://vladbazgan.github.io/What-is-password/
- Hosting provider: GitHub Pages.
- HTTPS support.
- Free public access.
- No installation required.

## 🔄 Updates

The project aims to receive weekly updates, including:

- New features.
- Bug fixes.
- Security improvements.
- Performance improvements.
- User interface improvements.
- Accessibility improvements.
- Community suggestions.

Update frequency may vary depending on development progress.

## 📋 Version History

### v1.2.0 - Smart Generation & Advanced Security Update

- Added Recommended and Manual generation modes.
- Added purpose-based password presets.
- Added purpose-based PIN presets.
- Added purpose-based passphrase presets.
- Added username generator.
- Added recovery key generator.
- Added UUID v4 generator.
- Added HEX token generator.
- Added Base64 token generator.
- Added pronounceable password generation.
- Added custom character exclusion.
- Added estimated password cracking time.
- Added optional compromised password checking.
- Integrated the Have I Been Pwned Pwned Passwords API.
- Added a dedicated developer tools section.
- Improved navigation.
- Introduced a more compact user interface.
- Reduced unnecessary scrolling.
- Preserved offline generation and the integrated English dictionary.

### v1.1.0 - The Security & Features Update

- Redesigned user interface.
- Added PIN generator.
- Added passphrase generator.
- Integrated 370,105 English words.
- Added advanced password security analysis.
- Increased maximum password length to 256 characters.
- Added quick length presets.
- Added TXT and CSV downloads.
- Added English and Romanian translations.
- Added Light, Dark and System themes.
- Added About section.
- Added automatic copyright year updates.
- Launched the official GitHub Pages website.

### v1.0.0 - Initial Release

- Secure password generation.
- Password lengths from 8 to 128 characters.
- Customizable character categories.
- Password strength and entropy indicators.
- Clipboard support.
- Responsive dark interface.
- Desktop and mobile support.
- Offline functionality.
- MIT License.

## 🤝 Contributing

Contributions are welcome!

You can contribute by:

- Reporting bugs.
- Suggesting new features.
- Improving security.
- Improving performance.
- Improving translations.
- Improving accessibility.
- Improving documentation.
- Creating pull requests.

Never include real passwords, recovery keys, tokens or sensitive information in issue reports.

[Report an issue](https://github.com/VladBazgan/What-is-password/issues)

[Submit a pull request](https://github.com/VladBazgan/What-is-password/pulls)

## ⭐ Support the Project

What Is Password is completely free and open source.

If you find this project useful, you can support it by:

- Giving the repository a star.
- Sharing the application with others.
- Reporting bugs.
- Suggesting new features.
- Contributing to development.

Every contribution helps improve the project.

## 📄 License

This project is licensed under the [MIT License](LICENSE).

The integrated English dictionary is distributed under The Unlicense.

External services are subject to their respective terms of use.

Copyright (c) 2026 Vlad Bazgan.

## 👨‍💻 Developer

Developed by [VladBazgan](https://github.com/VladBazgan).

## 📌 Current Version

**1.2.0**

[View all releases](https://github.com/VladBazgan/What-is-password/releases)

---

**Free. Open Source. Privacy First.**

**Generate. Copy. Stay secure.**

Made with ❤️ by Vlad Bazgan.
