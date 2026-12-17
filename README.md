<img src="https://github.com/user-attachments/assets/5799ac86-5d77-4a9e-9bdf-36d40881a449" width="600" height="300"/>

# Axeptio SDK

> **Status: LTS.** 2.5.2 is the long-term-support version of the legacy iOS SDK: it works, but known bugs are not always fixed and it gets no new features. Versions older than 2.5.2 are deprecated: upgrade at least to 2.5.2.
> For a new integration, or an app on iOS 17 or later, use the [native iOS SDK](https://github.com/axeptio/native-ios-sdk).

![License](https://img.shields.io/badge/license-MIT-blue) ![iOS version >= 15](https://img.shields.io/badge/iOS%20version-%3E%3D%2015-green) ![Platform](https://img.shields.io/badge/platform-iOS-blue) ![GitHub Stars](https://img.shields.io/github/stars/axeptio/sample-app-ios?style=social) ![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)

The Axeptio SDK for iOS allows applications to seamlessly ask for and collect user consent for data processing in compliance with privacy regulations.

## 📑 Table of Contents
1. [Supported Standards](#supported-standards)
2. [Implementation](#implementation)
3. [Install](#install)
4. [Releases](#releases)
5. [Features](#features)
6. [License](#license)
<br><br><br>
## Supported Standards
The **Axeptio CMP SDK for iOS** supports the following consent management frameworks and standards:

* IAB TCF v2.2 (Transparency and Consent Framework)
* Google Consent Mode v2
<br><br><br>
## 🚀Implementation

For detailed instructions on how to implement and configure the Axeptio SDK in your iOS application, please refer to the official [SDK implementation guide](https://github.com/axeptio/sample-app-ios).
<br><br><br>
## Install

### Swift Package Manager

```swift
.package(url: "https://github.com/axeptio/axeptio-ios-sdk.git", exact: "2.5.2")
```

### CocoaPods

CocoaPods trunk stops at 2.5.1, which is deprecated: 2.5.2 is not published there. To move to Swift Package Manager:

1. Remove `pod 'AxeptioIOSSDK'` from your Podfile, then run `pod install`.
2. In Xcode, add the Swift package `https://github.com/axeptio/axeptio-ios-sdk.git`, exact version `2.5.2`.

CocoaPods and Swift Package Manager can coexist in the same project.

For the full integration guide, see [sample-app-ios](https://github.com/axeptio/sample-app-ios).
<br><br><br>
## Releases
Latest release: **2.5.2** (LTS)

| Version | Release notes |
|---|---|
| 2.5.2 | [notes](releases/2.5.2.md) |
| 2.5.1 | [notes](releases/2.5.1.md) |
| 2.5.0 | [notes](releases/2.5.0.md) |
| 2.4.0 | [notes](releases/2.4.0.md) |
| 2.3.0 | [notes](releases/2.3.0.md) |
| 2.3.0-beta.2 | [notes](releases/2.3.0-beta.2.md) |
<br><br><br>
## Features
- Easy integration with your iOS application.

- Supports the latest consent management standards.

- Provides a user-friendly interface for obtaining consent.

- Fully customizable to meet specific application requirements.
<br><br><br>
## ⚖License
The **Axeptio SDK** is available under the **MIT License**. For more details, please refer to the [LICENSE](LICENSE) file.
