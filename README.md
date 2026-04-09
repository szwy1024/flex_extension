# Flex/Lex Syntax Support

A lightweight, highly accurate syntax highlighting extension for Flex/Lex (`.l`) files in Visual Studio Code. 

Perfectly tailored for compiler construction projects, this extension elegantly handles the classic "sandwich" structure of Flex files, seamlessly blending Flex directives with native C/C++ code blocks.

## Features

- **Accurate Directive Highlighting:** Perfectly recognizes Flex-specific keywords and directives such as `%option`, `%{`, `%}`, and `%%`.
- **Regex & Pattern Support:** Highlights token definitions, regular expressions, and character classes clearly.
- **Native C/C++ Injection:** Intelligently leverages your existing VS Code C/C++ themes. Any code written inside `%{ ... %}` blocks or user action sections will be highlighted exactly like standard C++ code, maintaining perfect visual consistency with your chosen theme.
- **Theme Friendly:** Uses standard TextMate scopes to ensure compatibility with most popular light and dark themes (including Visual Studio Light/Dark).

## Usage

Simply open any `.l` or `.flex` file. The extension will automatically activate and provide syntax highlighting.

## Requirements

No special requirements or additional dependencies. Just ensure you are using a modern version of Visual Studio Code.

## Known Issues

Currently optimized for C/C++ integration. Support for other target languages (like Java or Python) within user action blocks may fall back to basic text coloring.

## Release Notes

### 0.0.1
- Initial release.
- Added foundational TextMate grammar for Flex/Lex.
- Implemented C/C++ scope injection for `%{%}` blocks and user functions.