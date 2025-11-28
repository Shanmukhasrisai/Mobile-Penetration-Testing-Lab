# Mobile Penetration Testing Lab

A comprehensive collection of Android and iOS penetration testing tools and documentation for mobile security assessments.

## Overview

This repository provides a centralized resource for mobile application security testing, covering both Android and iOS platforms. Whether you're a security researcher, penetration tester, or mobile developer, you'll find tools, methodologies, and documentation to help assess mobile application security.

## Table of Contents

- [Android Penetration Testing](#android-penetration-testing)
  - [Android Tools](#android-tools)
  - [Android Testing Methodology](#android-testing-methodology)
- [iOS Penetration Testing](#ios-penetration-testing)
  - [iOS Tools](#ios-tools)
  - [iOS Testing Methodology](#ios-testing-methodology)
- [General Mobile Security Resources](#general-mobile-security-resources)
- [Setup and Installation](#setup-and-installation)
- [Contributing](#contributing)
- [Legal Disclaimer](#legal-disclaimer)

## Android Penetration Testing

### Android Tools

#### Static Analysis Tools

1. **APKTool**
   - Purpose: Reverse engineering Android APK files
   - Features: Decompile, modify, and recompile APK files
   - Installation: `apt-get install apktool`

2. **JADX**
   - Purpose: Dex to Java decompiler
   - Features: View Android source code, search functionality
   - Repository: [skylot/jadx](https://github.com/skylot/jadx)

3. **MobSF (Mobile Security Framework)**
   - Purpose: Automated mobile app security testing framework
   - Features: Static and dynamic analysis, supports both Android and iOS
   - Repository: [MobSF/Mobile-Security-Framework-MobSF](https://github.com/MobSF/Mobile-Security-Framework-MobSF)

4. **Androguard**
   - Purpose: Reverse engineering and malware analysis
   - Features: Python-based analysis of Android applications
   - Installation: `pip install androguard`

#### Dynamic Analysis Tools

1. **Frida**
   - Purpose: Dynamic instrumentation toolkit
   - Features: Hook functions, modify runtime behavior, intercept API calls
   - Website: [frida.re](https://frida.re)
   - Installation: `pip install frida-tools`

2. **Objection**
   - Purpose: Runtime mobile exploration toolkit (built on Frida)
   - Features: Bypass SSL pinning, dump keychain, explore app internals
   - Installation: `pip install objection`

3. **Drozer**
   - Purpose: Android security assessment framework
   - Features: Test for IPC vulnerabilities, content provider issues
   - Repository: [WithSecureLabs/drozer](https://github.com/WithSecureLabs/drozer)

4. **Burp Suite Mobile Assistant**
   - Purpose: Network traffic interception and analysis
   - Features: Proxy configuration, SSL certificate installation

#### Emulators and Devices

1. **Genymotion**
   - Purpose: Fast Android emulator
   - Features: Various device configurations, Google Play support

2. **Android Studio Emulator**
   - Purpose: Official Android emulator
   - Features: Hardware acceleration, snapshot support

3. **Rooted Physical Devices**
   - Recommended for comprehensive testing
   - Tools: Magisk, SuperSU

### Android Testing Methodology

1. **Information Gathering**
   - Extract APK from device
   - Decompile and analyze AndroidManifest.xml
   - Review permissions and exported components

2. **Static Analysis**
   - Code review for hardcoded secrets
   - Check for insecure data storage
   - Analyze cryptographic implementations
   - Review WebView configurations

3. **Dynamic Analysis**
   - Monitor network traffic (HTTP/HTTPS)
   - Test authentication mechanisms
   - Bypass SSL pinning
   - Test IPC mechanisms (Intents, Content Providers, Broadcast Receivers)
   - Analyze runtime behavior

4. **Security Testing Areas**
   - Data storage (SharedPreferences, SQLite, files)
   - Network communication security
   - Authentication and session management
   - Cryptography implementation
   - Code obfuscation and tamper detection
   - Deep linking vulnerabilities

## iOS Penetration Testing

### iOS Tools

#### Static Analysis Tools

1. **Hopper Disassembler**
   - Purpose: iOS binary analysis and disassembly
   - Features: ARM/ARM64 support, decompiler

2. **class-dump**
   - Purpose: Extract class information from Mach-O files
   - Features: Generate header files from iOS binaries
   - Repository: [nygard/class-dump](https://github.com/nygard/class-dump)

3. **MobSF (Mobile Security Framework)**
   - Purpose: Automated iOS security testing
   - Features: IPA analysis, plist examination, binary analysis

4. **iRET (iOS Reverse Engineering Toolkit)**
   - Purpose: Comprehensive iOS analysis toolkit
   - Features: Binary analysis, class dumping, runtime manipulation

#### Dynamic Analysis Tools

1. **Frida**
   - Purpose: Dynamic instrumentation for iOS
   - Features: Runtime hooking, method tracing, SSL unpinning
   - Installation: `pip install frida-tools`

2. **Objection**
   - Purpose: Runtime mobile exploration for iOS
   - Features: Keychain dumping, file system access, SSL bypass
   - Installation: `pip install objection`

3. **Burp Suite**
   - Purpose: HTTP/HTTPS proxy for traffic analysis
   - Features: Request interception, modification, scanning

4. **Cycript**
   - Purpose: Runtime manipulation and exploration
   - Features: JavaScript/Objective-C hybrid scripting

5. **Clutch**
   - Purpose: Decrypt iOS applications
   - Features: Remove FairPlay DRM from App Store apps

#### Jailbreak Tools

1. **Checkra1n**
   - Purpose: Semi-tethered jailbreak (iOS 12-14)
   - Type: Hardware-based exploit

2. **Unc0ver**
   - Purpose: Semi-untethered jailbreak
   - Supports: Various iOS versions

3. **Palera1n**
   - Purpose: Jailbreak for newer iOS versions
   - Type: checkm8 exploit-based

### iOS Testing Methodology

1. **Pre-requisites**
   - Jailbroken iOS device (recommended)
   - Install OpenSSH, Cydia Substrate
   - Configure proxy settings

2. **Information Gathering**
   - Extract IPA file
   - Analyze Info.plist
   - Review app entitlements and capabilities
   - Examine URL schemes

3. **Static Analysis**
   - Binary analysis with Hopper/IDA
   - Search for hardcoded credentials
   - Review encryption implementations
   - Check for anti-jailbreak detection
   - Analyze keychain usage

4. **Dynamic Analysis**
   - Monitor network traffic
   - Test SSL/TLS implementation
   - Bypass certificate pinning
   - Hook critical functions with Frida
   - Analyze local data storage
   - Test biometric authentication bypass

5. **Security Testing Areas**
   - Keychain storage security
   - Secure file storage (Data Protection API)
   - Network security (ATS compliance)
   - Authentication and authorization
   - Cryptographic implementations
   - Runtime protections (anti-debugging, anti-tampering)
   - WebView security

## General Mobile Security Resources

### Testing Frameworks and Standards

1. **OWASP Mobile Security Testing Guide (MSTG)**
   - Comprehensive guide for mobile app security testing
   - Link: [OWASP MSTG](https://github.com/OWASP/owasp-mstg)

2. **OWASP Mobile Application Security Verification Standard (MASVS)**
   - Security requirements and verification standards
   - Link: [OWASP MASVS](https://github.com/OWASP/owasp-masvs)

3. **NIST Mobile Application Security Guidelines**
   - Federal guidelines for mobile security

### Network Analysis Tools

1. **Burp Suite Professional**
   - Industry-standard web application security testing

2. **OWASP ZAP**
   - Free alternative to Burp Suite

3. **mitmproxy**
   - Open-source HTTPS proxy
   - Installation: `pip install mitmproxy`

4. **Wireshark**
   - Network protocol analyzer

### Useful Resources

- **PayloadsAllTheThings - Mobile**
  - Collection of mobile testing payloads
  
- **HackTricks - Mobile Pentesting**
  - Mobile hacking techniques and methodologies
  
- **APKLab**
  - VS Code extension for APK reverse engineering

## Setup and Installation

### Prerequisites

```bash
# Install Python 3.x
sudo apt update
sudo apt install python3 python3-pip

# Install Java (required for Android tools)
sudo apt install default-jdk

# Install ADB
sudo apt install android-tools-adb android-tools-fastboot
```

### Installing Core Tools

```bash
# Frida and Objection
pip3 install frida-tools objection

# APKTool
sudo apt install apktool

# Androguard
pip3 install androguard

# MobSF (Docker installation recommended)
docker pull opensecurity/mobile-security-framework-mobsf
docker run -it -p 8000:8000 opensecurity/mobile-security-framework-mobsf:latest
```

### Setting Up Testing Environment

1. **Configure Proxy**
   - Install Burp Suite CA certificate on device
   - Configure device proxy settings (usually 192.168.x.x:8080)

2. **Android Setup**
   - Enable USB Debugging
   - Install Frida Server on device/emulator
   - Root device (if testing requires)

3. **iOS Setup**
   - Jailbreak device
   - Install OpenSSH via Cydia
   - Install Frida on iOS device
   - Configure proxy certificate

## Contributing

Contributions are welcome! Please feel free to submit pull requests with:

- New tools and techniques
- Updated installation instructions
- Additional testing methodologies
- Bug fixes and improvements

### How to Contribute

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/NewTool`)
3. Commit your changes (`git commit -m 'Add new tool documentation'`)
4. Push to the branch (`git push origin feature/NewTool`)
5. Open a Pull Request

## Legal Disclaimer

⚠️ **IMPORTANT**: This repository is intended for educational and authorized security testing purposes only.

- Only test applications you own or have explicit written permission to test
- Unauthorized access to computer systems is illegal
- The authors are not responsible for misuse of this information
- Always comply with local laws and regulations
- Follow responsible disclosure practices when finding vulnerabilities

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Contact and Support

For questions or suggestions:
- Open an issue in this repository
- Follow security best practices when reporting vulnerabilities

## Acknowledgments

- OWASP Mobile Security Project
- Frida Project Contributors
- MobSF Development Team
- The mobile security research community

---

**Last Updated**: November 2025
**Maintainer**: Security Research Team
