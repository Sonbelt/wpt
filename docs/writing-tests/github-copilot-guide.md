# Using GitHub Copilot with Web Platform Tests

GitHub Copilot and GitHub Copilot Chat can significantly enhance your productivity when contributing to the Web Platform Tests (WPT) project. This guide explains how to effectively use these AI-powered coding assistants.

## GitHub Copilot Coding Agent in VS Code

**Yes, you can absolutely use GitHub Copilot Coding Agent in VS Code!** Here's how to get started:

### Prerequisites

1. **GitHub Copilot Subscription**: You need an active GitHub Copilot subscription (individual, business, or enterprise)
2. **VS Code**: Install [Visual Studio Code](https://code.visualstudio.com/)
3. **GitHub Copilot Extension**: Install the [GitHub Copilot extension](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot) from the VS Code marketplace
4. **GitHub Copilot Chat Extension**: Install the [GitHub Copilot Chat extension](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat) for interactive AI assistance

### Setup for WPT Development

1. **Clone the repository**:
   ```bash
   git clone https://github.com/web-platform-tests/wpt.git
   cd wpt
   ```

2. **Open in VS Code**:
   ```bash
   code .
   ```

3. **Sign in to GitHub**: Use `Ctrl+Shift+P` (or `Cmd+Shift+P` on macOS) and run "GitHub Copilot: Sign In"

## Using Copilot for Test Development

### Writing Test Files

GitHub Copilot excels at helping you write tests when you provide clear context:

```javascript
// Copilot can help complete test structures like this:
test(() => {
  // Type a comment describing what you want to test
  // and Copilot will suggest implementation
}, "Test description for fetch API");
```

### Test Patterns Copilot Recognizes

Copilot is particularly good at:

- **testharness.js patterns**: Recognizes `test()`, `async_test()`, `promise_test()`
- **Assertion patterns**: Suggests appropriate `assert_*` functions
- **RefTest patterns**: Helps with HTML structure and CSS for reference tests
- **WebDriver tests**: Assists with Python pytest patterns

### Effective Prompting

Use descriptive comments to guide Copilot:

```javascript
// Test that fetch() throws TypeError when called with invalid URL
// Test that CSS grid container with auto-fit creates correct number of tracks
// Test that WebRTC connection handles ICE candidate gathering correctly
```

## Using Copilot Chat for WPT Development

Open Copilot Chat (`Ctrl+Shift+I` or click the chat icon) and try these prompts:

### Understanding WPT Structure
```
@workspace How is this web platform tests repository organized?
```

### Writing Specific Tests
```
Help me write a testharness.js test for the CSS Grid auto-fit functionality
```

### Debugging Tests
```
This test is failing: [paste your test code]. What might be wrong?
```

### Code Review
```
Review this test for WPT best practices: [paste your test]
```

## Best Practices for AI-Assisted Test Development

### 1. Understand WPT Conventions First
- Read the [general guidelines](general-guidelines.md) before relying on AI suggestions
- Copilot suggestions should align with WPT coding standards

### 2. Verify AI-Generated Tests
- Always run `./wpt lint` on AI-generated code
- Test the actual functionality, don't just trust the syntax
- Ensure tests follow the [test type guidelines](index.md#test-type)

### 3. Context-Aware Prompting
- Include relevant specifications in your prompts
- Reference existing similar tests in the repository
- Be specific about browser compatibility requirements

### 4. Use Chat for Complex Scenarios
- Ask Copilot Chat to explain web platform specifications
- Get help with cross-browser compatibility considerations
- Request assistance with test infrastructure setup

## Common Use Cases

### 1. Converting Manual Tests to Automated
```
@workspace I have this manual test: [description]. Help me convert it to a testharness.js automated test.
```

### 2. Writing RefTests
```
Help me write a reftest that verifies CSS flexbox gap property works correctly
```

### 3. WebDriver Test Development
```python
# Copilot can help complete WebDriver patterns:
def test_element_interaction(session):
    # Comment about what interaction you want to test
    # Copilot will suggest WebDriver commands
```

### 4. Test Data Generation
```
Generate test data for testing unicode normalization in different scripts
```

## Limitations and Considerations

### What Copilot Does Well
- Boilerplate test structure
- Common assertion patterns
- Cross-referencing similar tests in the codebase
- Explaining web platform specifications

### What to Verify Manually
- **Specification compliance**: Ensure tests actually verify the spec
- **Edge cases**: AI might miss important corner cases
- **Cross-browser behavior**: Verify tests work across different browsers
- **Performance implications**: Check that tests are efficient

### Security Considerations
- Review any network-related test code carefully
- Ensure tests don't inadvertently test implementation details instead of specifications
- Verify that tests don't expose sensitive information

## Integration with WPT Workflow

### Pre-commit Workflow
1. Write tests with Copilot assistance
2. Run `./wpt lint` to check formatting and style
3. Test locally with `./wpt serve` and `./wpt run`
4. Use Copilot Chat to troubleshoot any issues

### Code Review
- Mention in PR descriptions when AI assistance was used
- Be prepared to explain AI-generated code during review
- Use Copilot Chat to help address reviewer feedback

## Advanced Features

### Custom Instructions
Set up custom instructions for Copilot to follow WPT conventions:
- Always use 2-space indentation
- Follow testharness.js naming conventions
- Include appropriate test metadata

### Workspace Context
Copilot understands the WPT repository structure and can:
- Reference existing test patterns
- Suggest appropriate test locations
- Recommend similar tests for reference

## Getting Help

If you encounter issues with GitHub Copilot while working on WPT:

1. **WPT-specific questions**: Ask in the [#testing IRC channel](http://irc.w3.org/?channels=testing)
2. **Copilot technical issues**: Check the [GitHub Copilot documentation](https://docs.github.com/en/copilot)
3. **VS Code integration**: See the [VS Code GitHub Copilot docs](https://code.visualstudio.com/docs/editor/github-copilot)

Remember: GitHub Copilot is a powerful assistant, but understanding web platform specifications and WPT conventions remains essential for writing high-quality tests.