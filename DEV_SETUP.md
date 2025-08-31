# Development Tools and IDE Setup

This directory contains configuration files and documentation to help contributors set up their development environment for working with Web Platform Tests.

## VS Code Setup

### Workspace Configuration
- `wpt-dev.code-workspace` - VS Code workspace file with optimized settings for WPT development
  - Pre-configured for GitHub Copilot integration
  - Built-in tasks for running `wpt lint`, `wpt serve`, and `wpt manifest`
  - Proper file associations for WPT test file types
  - Recommended extensions for web platform test development

### How to Use
1. Open VS Code
2. File → Open Workspace from File → Select `wpt-dev.code-workspace`
3. Install recommended extensions when prompted
4. Use `Ctrl+Shift+P` (or `Cmd+Shift+P`) and search for "Tasks: Run Task" to access WPT commands

## GitHub Copilot Integration

See [GitHub Copilot Guide](../docs/writing-tests/github-copilot-guide.md) for comprehensive information on using AI assistance for test development.

## Other IDEs

While this workspace is configured for VS Code, the WPT project works well with any text editor or IDE. Key considerations for any development environment:

- 2-space indentation for consistency
- Line ending preservation (important for cross-platform compatibility)
- Support for Python, JavaScript, HTML, and CSS
- Ability to run command-line tools (`wpt lint`, `wpt serve`, etc.)

## Contributing

If you have suggestions for improving the development setup or configurations for other IDEs, please feel free to contribute improvements to this workspace configuration.