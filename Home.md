# Project Wiki: Tokens Studio for Figma

## Overview
Tokens Studio for Figma is a powerful plugin designed to enhance Figma workflows by enabling the use of design tokens. It allows users to define and manage tokens for properties not natively supported in Figma, such as `borderRadius` or `spacing`, and maintain consistency across designs. It also provides features for creating atomic typography and color decisions, defining aliases, and applying tokens to achieve a unified design system.

---

## Technical Information

### Features

#### Design Token Management
- Define tokens for unsupported Figma properties.
- Create granular color and typography tokens.
- Use aliases to reuse design decisions.

#### Automation in Figma
- Apply spacing tokens for Auto Layout properties.
- Store and update hidden token information on layers.

#### Syncing and Version Control
- Store tokens in JSON.
- Sync with providers like GitHub.

#### Customization
- Use atomic type decisions and theme sets for managing styles.
- Options to either apply tokens directly or only manage styles.

### How It Works
- **Applying Tokens**: Hidden metadata is stored on layers to link design properties with tokens. Any changes in tokens are automatically updated across layers.
- **Style Updates**: Updates styles based on local definitions, applying raw values if styles are remote.

### Development Details
- **Dependencies**: Install with `yarn --frozen-lockfile --immutable`.
- **Build**: Use `yarn start` for watch mode or `yarn build` for one-time builds.
- **Integration**: Import the plugin to Figma via the `manifest.json` file.

---

## General Characteristics

### Documentation
- Comprehensive resources, including a [Quick Start Guide](https://docs.tokens.studio).
- Advanced use cases and instructions for syncing styles.

### Community and Contributions
- Engage with the community via the [Slack Channel](https://tokens.studio/slack).
- Contribute by creating branches and submitting pull requests with detailed information.

### Known Issues
- **Error**: *Cannot read property document of undefined*
  - **Solution**: Clear Figma's cache.
  - **Steps for Mac**:
    1. Quit the Figma app.
    2. Open Terminal and run:
       ```bash
       rm -rf "$HOME/Library/Application Support/Figma/"{Desktop,DesktopProfile}
       ```
    3. Restart the app.

### Future Plans
- Regular updates and improvements shared via the [Product Roadmap](https://github.com/orgs/tokens-studio/projects/34/views/6).

---

## Getting Started
To begin using Tokens Studio for Figma:
1. Install dependencies.
2. Set up and build the plugin.
3. Explore the plugin features through Figma’s interface.

For more information, visit the [documentation site](https://docs.tokens.studio).
