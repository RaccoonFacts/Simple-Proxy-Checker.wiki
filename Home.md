# ProxyChecker Wiki

## Welcome
Welcome to the ProxyChecker Wiki! This documentation covers everything you need to know about ProxyChecker v1.0, a C# Windows Forms application designed to test proxy server connectivity. Whether you're a user looking to validate proxies or a developer interested in contributing, this wiki has you covered.

- **Current Version**: 1.0 (Released March 11, 2025)
- **Repository**: [Link to your GitHub repo]
- **License**: MIT (or specify your chosen license)

## Navigation
- [Getting Started](#getting-started)
- [User Guide](#user-guide)
- [Technical Details](#technical-details)
- [FAQ](#faq)
- [Changelog](#changelog)

---

# Getting Started

## Overview
ProxyChecker is a tool that checks the validity of proxy servers by attempting to connect to `http://www.google.com` through each proxy. It features a simple UI with input fields, result lists, a progress bar, and a copy-to-clipboard function.

## Prerequisites
- **OS**: Windows (due to Windows Forms).
- **.NET Framework**: Version 4.8 (or the version your project targets).
- **Visual Studio**: 2019 or later (for building from source).

## Installation
1. **Download**:
   - Grab the pre-built executable from the [Releases page](link-to-releases) or clone the repository:
     ```bash
     git clone https://github.com/yourusername/ProxyChecker.git



# User Guide

## Interface Overview
- **Proxy List Input**: A text box with placeholder text (`8.211.200.183:8080`) where you enter proxies.
- **Check Button**: Starts the proxy testing process.
- **Working Proxies**: Displays proxies that successfully connect.
- **Bad Proxies**: Displays proxies that fail to connect.
- **Progress Bar**: Shows the progress of the checking process.
- **Copy Button**: Copies the working proxies list to the clipboard.

## Example Workflow
1. Input:
2. Click "Check".
3. Results might look like:
- **Working Proxies**: `8.211.200.183:8080`
- **Bad Proxies**:
4. Click "Copy" to save `8.211.200.183:8080` to your clipboard.

## Tips
- Use `Enter` or new lines to separate proxies.
- The app skips empty lines or invalid formats.
- Tests timeout after 5 seconds per proxy to avoid hangs.

---

# Technical Details

## Architecture
- **Language**: C#.
- **Framework**: .NET Framework with Windows Forms.
- **Core Logic**: Uses `HttpClient` to test proxy connectivity.

## Key Methods
- **`TestProxyAsync(string proxy)`**:
  - Takes a proxy (`IP:Port`), configures an `HttpClient` with it, and attempts a GET request to `http://www.google.com`.
  - Returns `true` if successful, `false` on failure (timeout, invalid format, etc.).
- **`checkBtn_Click`**:
  - Splits the input list, tests each proxy asynchronously, updates the UI with results, and manages the progress bar.
- **`copyBtn_Click`**:
  - Copies the contents of the "Working Proxies" text box to the clipboard.
- **Placeholder Logic**:
  - `RemovePlaceholder` and `SetPlaceholder` handle the input box’s placeholder text behavior.

## Dependencies
- `System.Net.Http`: For HTTP requests.
- `System.Windows.Forms`: For the UI.

## Limitations
- Only tests HTTP connectivity to Google.
- No support for HTTPS proxies or authenticated proxies.
- Windows-only due to Windows Forms.

---

# FAQ

## Why does a proxy fail the test?
It might be offline, blocked by Google, incorrectly formatted, or timing out (5-second limit).

## Can I test HTTPS proxies?
Not currently; this version only tests HTTP connectivity to `http://www.google.com`.

## How do I build a release?
In Visual Studio, switch to "Release" mode, build the solution, and find the executable in `bin/Release`.

## Is this tool safe to use?
Yes, but be cautious with proxy sources, as they could log your traffic. The app itself doesn’t store or transmit data beyond the test.

---

# Changelog

## v1.0 (March 11, 2025)
- Initial release with basic proxy checking, UI, and clipboard functionality.

---