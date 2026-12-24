<div align="center">

# ThinkPad101

**Write. Code. Think.**

A fast, focused Windows notepad that feels at home with your first thought and your next line of code.

[**Download for Windows**](https://github.com/Ahmed76239/Think-Pad-101/releases/download/1.4.3/ThinkPad101_Setup.exe) · [ZIP package](https://github.com/Ahmed76239/Think-Pad-101/releases/download/1.4.3/Source_ThinkPad101_v1.4.3_Win64.zip) · [Official website](https://thinkpad-101.web.app/) · [Releases](https://github.com/Ahmed76239/Think-Pad-101/releases)

**Version 1.4.3** · Windows 10 / 11 · x64 · Native C++20

</div>

---

## Overview

ThinkPad101 is a lightweight, native Windows text and source-code editor that combines the simplicity of a traditional notepad with practical tools for writing, organizing ideas and programming.

It is built in C++20 using Win32 and Windows RichEdit, rather than a browser engine. The application is designed to work locally, with a customizable interface and a focused editing experience.

## Download and installation

| Package | Details | Download |
|:--|:--|:--|
| Windows installer | Recommended. Includes the application, file icons, uninstaller and an offline C/C++ compiler. | [ThinkPad101_Setup.exe](https://github.com/Ahmed76239/Think-Pad-101/releases/download/1.4.3/ThinkPad101_Setup.exe) |
| ZIP package | Alternative release archive. See the contents before choosing a build or portable workflow. | [Download ZIP](https://github.com/Ahmed76239/Think-Pad-101/releases/download/1.4.3/Source_ThinkPad101_v1.4.3_Win64.zip) |

The full installer is approximately **70 MB** and installs the necessary C/C++ toolchain automatically. Visual Studio is **not required** to compile ordinary C/C++ programs when using the installed edition.

> **About the ZIP:** A portable ZIP contains the editor executable and supporting files. A complete source archive contains `ThinkPad101.sln`, `src/`, and `resources/`. Check the archive contents before attempting to build. The portable editor alone does not contain the bundled compiler.

### System requirements

- Windows 10 or Windows 11, 64-bit.
- Approximately 450 MB of available disk space for the installed editor and private compiler toolchain, plus space for setup and temporary build files.
- Administrator approval for installation into Program Files and optional machine-wide PATH integration.

### Getting started

1. Download **ThinkPad101_Setup.exe** from the official GitHub release.
2. Run the installer and choose your installation preferences.
3. Launch ThinkPad101 from the Start menu or desktop shortcut.
4. If desired, choose ThinkPad101 as your default editor for specific extensions in Windows Settings.

By default, the application installs into `C:\Program Files\ThinkPad101`. The installer is unsigned, so Windows may display an unknown-publisher warning. Download from the official release and verify the file before running it.

**Installer SHA-256 (version 1.4.3):**

```text
b94bae939c75c661d62cc0af39fb4935c67c102eccfb1f69a2fa9a53c600d38c
```

## Features

### Three workspaces, one editor

| Workspace | Purpose |
|:--|:--|
| **Write** | Notes, drafts, stories, headings and simple writing markup. |
| **Studio** | Organize work with companion notes, bookmarks, snippets and local snapshots. |
| **Code** | Source editing, syntax highlighting, auto-indent, autocomplete and console execution. |

### Everyday editing

- Multiple document tabs with reordering, renaming and independent editing.
- Split-screen editing for two documents at once.
- Find, replace, go to line, line numbers, word wrap and document overview.
- Unicode text encodings and selectable line endings.
- Local recovery snapshots for unsaved edits.
- Focus mode and a collapsible toolbar for more writing space.

### Programming tools

- Lightweight syntax highlighting, automatic indentation, bracket and quote matching.
- Optional autocomplete and automatic pairs.
- Basic brace-based code folding.
- Integrated command for running supported languages in a Windows console.
- Build and export C/C++ programs as independent executables.

The editor is not a full IDE or language server. The bundled C/C++ toolchain is **LLVM-MinGW / Clang 23.1.8**. Python, JavaScript, PHP and SQL execution require their corresponding separately installed local runtimes or command-line tools.

### Supported file formats

| Writing | Web | Programming | Structured data |
|:--|:--|:--|:--|
| Plain text (`.txt`) | HTML (`.html`) | C++ (`.cpp`) | JSON (`.json`) |
| Markdown (`.md`) | CSS (`.css`) | C (`.c`) | XML (`.xml`) |
| | JavaScript (`.js`) | Python (`.py`) | SQL (`.sql`) |
| | PHP (`.php`) | | |

Each of the 12 supported formats has its own custom icon in the editor. Windows Explorer icons become available when ThinkPad101 is selected as the default application for the relevant extensions. Existing file contents remain unchanged.

### Appearance

Choose between three interface palettes:

- **Black & Blue**
- **Black & Gray**
- **Blue & White**

Fonts, editor zoom, accents, indentation and additional settings can be customized or reset to their defaults.

## Run and build your code

For C and C++, the full installer contains an offline compiler, headers, libraries and linker. It does not require Visual Studio or global compiler PATH configuration.

1. Create or open a C/C++ source file.
2. Switch to Code mode if necessary.
3. Press **F5** to compile and run the program in a console.
4. Press **F7** to build and save an executable to a location of your choice.

Example C++ program:

```cpp
#include <iostream>

int main() {
    std::cout << "Hello from ThinkPad101!" << std::endl;
    return 0;
}
```

With the bundled compiler, exported C/C++ executables use a statically linked C++ runtime and can run independently on supported Windows systems. Third-party libraries used by your own programs may have additional requirements.

> Code runs with your Windows user permissions. ThinkPad101 does not provide a security sandbox. Only execute code you trust.

## Keyboard shortcuts

| Shortcut | Action |
|:--|:--|
| `Ctrl + N` | New document |
| `Ctrl + O` | Open file |
| `Ctrl + S` | Save document |
| `Ctrl + Tab` | Switch document tabs |
| `Ctrl + Alt + 2` | Toggle split-screen editing |
| `Ctrl + Shift + U` | Show or hide editing tools |
| `Ctrl + Shift + F` | Focus mode |
| `Ctrl + Space` | Show code suggestions in Code mode |
| `F5` | Compile / run supported code |
| `F7` | Build and export a C/C++ executable |

## Build from source

For developers working with the complete source archive:

1. Install **Visual Studio Community 2026**, including the **Desktop development with C++** workload and a Windows 10/11 SDK.
2. Extract the complete project source archive.
3. Open `ThinkPad101.sln`.
4. Select **Release | x64** and build the solution.
5. Launch `bin\Release\ThinkPad101.exe`.

From Developer PowerShell:

```powershell
msbuild ThinkPad101.sln /p:Configuration=Release /p:Platform=x64 /m
```

The source project also includes an optional Inno Setup installer recipe with instructions for preparing the verified LLVM-MinGW toolchain. Building the editor and packaging the full installer are separate steps.

## Uninstall

ThinkPad101 can be removed using **Settings → Apps → Installed apps**, **Control Panel → Programs and Features**, or the ThinkPad101 uninstall shortcut.

The uninstaller removes the installed application, its private compiler toolchain, its shortcuts and its own PATH registration. User documents and personal editor settings are preserved. If ThinkPad101 was your default editor, Windows may ask you to choose another application.

## Developer

Developed by **Ahmed Hussain**.

- [Official ThinkPad101 website](https://thinkpad-101.web.app/)
- [Developer website](https://ahmed-hussain-cvp.web.app/)
- [GitHub profile](https://github.com/Ahmed76239)
- [LinkedIn](https://www.linkedin.com/in/ahmed-hussain-953b7935b/)

Feedback and reproducible bug reports are welcome through the [repository issues](https://github.com/Ahmed76239/Think-Pad-101/issues).

## Credits

ThinkPad101 uses native Windows APIs and is built with Microsoft Visual Studio. The full installer includes the [LLVM-MinGW toolchain](https://github.com/mstorsjo/llvm-mingw/releases/tag/20261215) and is packaged with [Inno Setup](https://jrsoftware.org/isinfo.php). Third-party components retain their respective license notices.

Copyright © 2026 Ahmed Hussain.

---

<div align="center">

**ThinkPad101** · Write. Code. Think.

</div>
