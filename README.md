# WebdriverIO Mocha JavaScript Test Automation Practice

Author: MD Alim — QA Automation Engineer
LinkedIn: https://www.linkedin.com/in/md-alim/

UI test automation practice using WebdriverIO, Mocha, and JavaScript with the Page Object Model.

## What It Tests
- Login flow on the public demo site https://the-internet.herokuapp.com/login
- Secure area flash message validation after login with the site's public demo account

## Tech Stack
- WebdriverIO
- Mocha
- JavaScript
- Page Object Model (login.page.js, secure.page.js, page.js)

## Project Structure
- test/pageobjects/ — page objects
- test/specs/test.e2e.js — login test spec
- wdio.conf.js — WebdriverIO configuration

## Running Tests
```bash
npm install
npm run wdio
```

## Roadmap
- Add negative login test
- Add one more page/flow test
- Update dependencies and add CI
