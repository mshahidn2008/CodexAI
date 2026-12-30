# Playwright TypeScript framework

## Setup

```powershell
npm install
npx playwright install
```

The login, cart, and Samsung form tests require credentials for the practice
site. Set them in the same PowerShell session that runs the tests:

```powershell
$env:LOGIN_USERNAME = Read-Host 'Login username'
$env:LOGIN_PASSWORD = [System.Net.NetworkCredential]::new('', (Read-Host 'Login password' -AsSecureString)).Password
```

These variables apply only to the current process and its children; set them
again in a new terminal or configure them securely in your environment. Do not
commit credentials. In GitHub Actions, configure `LOGIN_USERNAME` and
`LOGIN_PASSWORD` as repository secrets (secrets are not available to workflows
triggered by pull requests from forks). In Jenkins, configure credentials with
those IDs as secret text.

## Run tests

```powershell
npm test
npm run test:headed
npm run test:ui
npm run report
npm run typecheck
```

The example test checks the Playwright website. Replace it with tests for your application. To set your application URL for a PowerShell session, run `$env:BASE_URL = "http://localhost:3000"` and update the example assertion to match your application. Tests run in Chromium, Firefox, and WebKit by default; use `npx playwright test --project=chromium` to run one browser.

## Test credentials

The login-dependent tests require non-empty `LOGIN_USERNAME` and `LOGIN_PASSWORD` environment variables.

- In GitHub, add Actions repository secrets named `LOGIN_USERNAME` and `LOGIN_PASSWORD`. The CI workflow passes them to the test step. GitHub does not provide repository secrets to workflows triggered by pull requests from forks, so those runs cannot execute the login-dependent tests successfully.
- In Jenkins, create two Secret text credentials with IDs `LOGIN_USERNAME` and `LOGIN_PASSWORD`. The Jenkinsfile binds them to the test step.

## Jenkins reports

The Jenkins pipeline runs Playwright with both HTML and JUnit reporters. After tests run, including when they fail, Jenkins publishes the HTML report and JUnit results and archives the test results. The pipeline requires the Jenkins HTML Publisher and JUnit plugins.
