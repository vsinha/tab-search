# Tab Search Extension - Development Guide

## Build/Test/Lint Commands
```bash
npm run lint:eslint      # Run ESLint on all source files
npm run test             # Run Mocha tests (single test: npm test -- --grep "test name")
npm run start:firefox    # Dev build with watch for Firefox
npm run start:chrome     # Dev build with watch for Chrome
npm run build:firefox    # Production build for Firefox
npm run build:chrome     # Production build for Chrome
npm run watch:firefox    # Run extension in Firefox browser
```

## Code Style Guidelines
- **Module System**: ES6 import/export, prefer named exports
- **State Management**: Redux with redux-webext for cross-page state
- **Testing**: Mocha + Chai, test files as `*.spec.js` alongside source
- **Linting**: Airbnb ESLint config with custom rules (see .eslintrc.yaml)
- **File Structure**: Feature-based organization under `src/core/`

## Import Conventions
```javascript
// External dependencies first
import browser from 'webextension-polyfill';
import { createStore } from 'redux';
// Internal modules after
import { ACTION_TYPES } from '../actions/types';
import reducer from '../reducers';
```

## Key Patterns
- Redux actions in `actions.js`, reducers in `reducers/`
- Browser API calls wrapped with polyfill
- Keyboard shortcuts defined in `core/keyboard/`
- Fuzzy search with Fuse.js in popup search
- CSS modules for styling, Photon design system