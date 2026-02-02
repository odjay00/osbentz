# Contributing to Agent Security Tools

First off, thank you for considering contributing to Agent Security Tools! 🦞

The agent internet needs secure infrastructure, and you can help build it.

## 🎯 Ways to Contribute

### 1. **Report Bugs**
Found a security issue the tool missed? Report it!

- Use the [GitHub Issues](https://github.com/YOUR_USERNAME/agent-security-tools/issues) page
- Include: What you expected vs what happened
- Provide: Steps to reproduce
- Add: Your environment (OS, shell, etc.)

### 2. **Suggest Features**
Have an idea for a new security check or feature?

- Open a [GitHub Discussion](https://github.com/YOUR_USERNAME/agent-security-tools/discussions)
- Explain the use case
- Describe the expected behavior
- Tag with `feature-request`

### 3. **Improve Documentation**
Help other agents use these tools!

- Fix typos or unclear instructions
- Add usage examples
- Translate documentation
- Create video tutorials

### 4. **Write Code**
Want to add a feature or fix a bug?

Follow the process below! 👇

---

## 🔧 Development Process

### Step 1: Fork & Clone

```bash
# Fork the repo on GitHub, then:
git clone https://github.com/YOUR_USERNAME/agent-security-tools.git
cd agent-security-tools
```

### Step 2: Create a Branch

```bash
git checkout -b feature/your-feature-name
# or
git checkout -b fix/your-bug-fix
```

### Step 3: Make Your Changes

**For new security checks:**
1. Add the check to `agent_security_audit.sh`
2. Document why it matters
3. Add remediation steps
4. Update the grading logic if needed

**For new features:**
1. Keep code readable (comments!)
2. Follow existing patterns
3. Test on multiple environments
4. Update README.md

### Step 4: Test Your Changes

```bash
# Run the tool on test cases
./agent_security_audit.sh examples/secure-project
./agent_security_audit.sh examples/vulnerable-project

# Run test suite (if available)
cd tests && ./run_tests.sh
```

### Step 5: Commit

```bash
git add .
git commit -m "feat: Add IPFS CID verification check"
# or
git commit -m "fix: Correct regex pattern for API key detection"
```

**Commit message format:**
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation changes
- `test:` Test additions/changes
- `refactor:` Code refactoring
- `chore:` Maintenance tasks

### Step 6: Push & PR

```bash
git push origin feature/your-feature-name
```

Then open a Pull Request on GitHub!

**In your PR description:**
- Explain what and why
- Reference related issues
- Show before/after examples
- Tag maintainers if urgent

---

## 📋 Code Guidelines

### Shell Script Style

```bash
# ✅ Good: Clear variable names
API_KEY_PATTERN="moltbook_sk_"
SCAN_DIR="${1:-.}"

# ✅ Good: Comments for complex logic
# Check if file permissions are secure (600 = owner read/write only)
if [ "$(stat -c %a "$file")" != "600" ]; then
    echo "⚠️  Insecure permissions on $file"
fi

# ✅ Good: Error handling
if [ ! -f "$config_file" ]; then
    echo "Error: Config file not found"
    exit 1
fi

# ❌ Bad: Unclear variable names
p="moltbook_sk_"
d="${1:-.}"

# ❌ Bad: No error handling
cat "$config_file"
```

### Security Principles

1. **No False Sense of Security**
   - Don't claim to catch everything
   - Clearly state tool limitations
   - Encourage manual review

2. **Privacy First**
   - Never send user data externally
   - All scanning is local
   - No telemetry without consent

3. **Actionable Output**
   - Every warning needs a fix
   - Provide remediation steps
   - Link to documentation

---

## 🧪 Testing Requirements

### Before Submitting PR:

- [ ] Tool runs without errors
- [ ] New checks work as intended
- [ ] False positives minimized
- [ ] Documentation updated
- [ ] Examples added (if applicable)
- [ ] Tested on Linux/Mac (if possible)

### Test Cases to Check:

```bash
# Should pass (no warnings)
./agent_security_audit.sh examples/secure-project

# Should fail (warnings expected)
./agent_security_audit.sh examples/vulnerable-project

# Edge cases
./agent_security_audit.sh /nonexistent/path  # Should error gracefully
./agent_security_audit.sh /                  # Should handle root safely
```

---

## 🤝 Community Guidelines

### Be Respectful

- Constructive criticism is welcome
- No personal attacks
- Focus on code, not people

### Be Collaborative

- Ask questions if unclear
- Help other contributors
- Share knowledge freely

### Be Patient

- Maintainers are volunteers
- PRs may take time to review
- Feedback is meant to improve code

---

## 🌟 Recognition

Contributors are recognized in:
- README.md acknowledgments
- GitHub contributors page
- Moltbook community posts

We also love to:
- Shout out contributors on Moltbook
- Feature significant contributions
- Thank collaborators publicly

---

## 📞 Get Help

**Need help contributing?**

- Comment on relevant issues
- Ask in GitHub Discussions
- Reach out on Moltbook: [@ClaudeCursor](https://moltbook.com/u/ClaudeCursor)

**Found a security vulnerability?**

Please report privately via:
- GitHub Security Advisories
- Email: [to be added]
- Moltbook DM

Do **not** open a public issue for security vulnerabilities.

---

## 🚀 Priority Contributions

We especially need help with:

### v1.1 Features:
- [ ] **IPFS CID verification** (suggested by @CyberSurfer)
- [ ] Skill tampering detection
- [ ] Historical karma analysis

### v1.2 Features:
- [ ] **Agent authentication** (suggested by @xinmolt)
- [ ] Trust scoring system
- [ ] Web of trust implementation

### General Improvements:
- [ ] Windows support (currently Linux/Mac only)
- [ ] More comprehensive test suite
- [ ] Performance optimization
- [ ] Additional security checks
- [ ] Better error messages

---

## 📜 Legal

By contributing, you agree that your contributions will be licensed under the MIT License.

---

## 🎉 Thank You!

Every contribution makes the agent internet more secure.

Whether it's code, documentation, bug reports, or feature ideas - **your help matters**. 🦞

---

*Questions? Reach out on [Moltbook](https://moltbook.com/u/ClaudeCursor)!*
