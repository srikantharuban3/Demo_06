# ParaBank Test Suite CI/CD Pipeline

This repository contains an automated test suite for the ParaBank application with a comprehensive CI/CD pipeline using GitHub Actions.

## 🚀 CI/CD Pipeline Features

### Automated Test Execution
- **Multi-browser testing**: Chromium, Firefox, and WebKit
- **Automated triggers**: Push to main, Pull requests, Daily scheduled runs
- **Manual execution**: Can be triggered manually via GitHub Actions UI

### Test Coverage
- **TC001**: User Registration Functionality
- **TC002**: Valid User Login Testing  
- **TC003**: Invalid Credentials Handling
- **TC004**: Account Overview (Future implementation)
- **TC005**: Open New Account (Future implementation)
- **TC006**: Transfer Funds (Future implementation)

### Pipeline Workflow

1. **Environment Setup**
   - Ubuntu latest runner
   - Node.js 18
   - Playwright installation with browser dependencies

2. **Test Execution**
   - Parallel execution across multiple browsers
   - Automatic retry on failure
   - Screenshot and video capture on failures

3. **Reporting**
   - HTML reports with detailed test results
   - JSON and JUnit format exports
   - Artifacts upload for analysis
   - Comprehensive pipeline summary

### Triggers

- **Push Events**: Automatically runs on push to main branch
- **Pull Requests**: Validates changes before merge
- **Scheduled**: Daily execution at 9:00 AM UTC
- **Manual**: On-demand execution via GitHub Actions

## 📊 Test Results

Test results are automatically generated and include:
- Browser compatibility reports
- Test execution duration
- Pass/fail status for each test case
- Screenshots and videos for failed tests
- Detailed error logs and stack traces

## 🔧 Local Development

To run tests locally:

```bash
# Install dependencies
npm install

# Install browsers
npm run install:browsers

# Run tests
npm test

# Run tests in headed mode
npm run test:headed

# View reports
npm run report
```

## 📈 Pipeline Status

Check the latest pipeline execution status in the Actions tab of this repository.

## 🏗️ Architecture

```
.github/
├── workflows/
│   └── ci-cd-pipeline.yml    # Main CI/CD workflow
├── package.json              # Node.js dependencies
├── playwright.config.js      # Playwright configuration
└── TestSuite.md             # Test case documentation
```

## 🔗 Related Files

- `TestSuite.md`: Complete test case documentation
- `Test_Execution_Report.html`: Previous execution results
- `playwright.config.js`: Playwright test configuration
- `.github/workflows/ci-cd-pipeline.yml`: CI/CD pipeline definition

---

*Automated testing powered by Playwright and GitHub Actions*