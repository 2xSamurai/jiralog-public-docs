# JIRALog

JIRALog is a lightweight desktop application that helps Jira users track and log time quickly without keeping the Jira website open.

Built with:

- Tauri v2
- React
- TypeScript
- Atlassian OAuth 2.0

## Features

- Secure Jira OAuth login
- Fast issue search
- Quick time logging
- System tray integration
- Deep-link OAuth callback handling
- Local credential storage using the operating system's secure credential store

## Supported Platforms

- macOS
- Windows (experimental)

## Privacy

JIRALog does not operate any backend servers.

Authentication is performed directly with Atlassian using OAuth 2.0.

Access tokens and refresh tokens are stored locally on the user's device using the operating system's secure credential storage:

- macOS Keychain
- Windows Credential Manager

## Support

For questions or issues, contact:

[Deepak Vijayan](mailto:deepakkvijayan@gmail.com)

## License

Copyright © Deepak Vijayan.

All rights reserved.
