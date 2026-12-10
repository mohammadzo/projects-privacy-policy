# Privacy Policy for Acquia Service Cloud Extension

**Last Updated**: December 10, 2026

**Version**: 2.19.1

## Overview

The Acquia Service Cloud Extension ("Extension") is an internal productivity tool designed exclusively for Acquia employees to enhance their experience with the Acquia Service Cloud platform. This extension is distributed only to Acquia employees through private Chrome Web Store channels and provides advanced functionality, performance monitoring, time tracking, and improved user interface capabilities for internal support operations.

## Data Collection and Usage

### Information We Collect

This internal employee extension collects the following types of data:

**Authentication Information:**

- Toggl API tokens (when employees opt to use timer integration features)
- Acquia Cloud API credentials (when employees configure the Support Helper Dashboard)
- Used to authenticate the employee's configured integrations

**User Activity Data:**

- Detection of when employees view Acquia Service Cloud case pages (to enable timer functionality)
- Monitoring of page navigation within Acquia Service Cloud (for intelligent link management)
- Timer start/stop events for time tracking on client cases
- Logout event detection for security compliance and timer cleanup
- This monitoring is limited to Acquia Service Cloud domains only

**Website Content:**

- Case information, including numbers, priority, description, feed updates, and Account name and ID (for timer descriptions, AI prompt preparation, and other features)
- Page structure information (to apply themes and visual enhancements)
- DOM elements (for debugging and performance monitoring)
- Page content for automated refresh and interface improvements
- Content access is restricted to Acquia Service Cloud domains only

**Local Storage Data:**

- User interface themes and customization preferences
- Extension settings and feature configurations
- Timer state for session persistence across page reloads
- Employee preferences for link grabber behavior

Case content may contain personal or confidential information. The extension attempts to redact some sensitive information from AI prompts, but redaction is not guaranteed to remove all such information.

### How We Use Information

The extension processes information for internal productivity enhancement and communicates with configured services as described below:

**Core Functionality:**

- Enhance the Acquia Service Cloud user interface for support staff
- Provide performance monitoring tools for internal development
- Apply themes and visual improvements for better employee experience
- Enable intelligent tab management to reduce clutter during support workflows

**Timer Integration (Optional):**

- Track time spent on client cases when employees enable Toggl integration
- Automatically populate timer descriptions with case information
- Provide accurate time tracking for billing and productivity analysis
- Sync with employee's personal Toggl workspace for time management

**AI Prompt Preparation (Optional):**

- Prepare Case data locally and copy it to the clipboard when an employee selects a prompt
- Include the Case Account name and 18-character Account ID when available
- Employees should review the copied content before pasting it into an AI service, in accordance with Acquia policy

**Data Processing Principles:**

- Case data for AI prompts is prepared locally; pasting it into an AI service shares it with that service
- Optional integrations communicate with Toggl and Acquia Cloud APIs
- Extension operates with minimal required permissions
- Data collection is limited to functionality essential for internal productivity

### External Service Integration

**Toggl Time Tracking API (Optional):**

- When employees choose to enable timer integration, the extension communicates with api.track.toggl.com
- API calls are made using employee-provided authentication tokens
- Data transmitted includes case numbers and timer information for time tracking
- Employees have full control over this integration and can disable it at any time

**Acquia Cloud API (Optional):**

- When configured, the Support Helper Dashboard uses employee-provided credentials to request Acquia Cloud resource information

**AI and Other Services:**

- When an employee pastes a copied prompt into an AI service, that service receives the pasted information and handles it under its own policies
- Links opened by employees, including monitoring and Jira links, are subject to the destination services' policies

## Data Sharing and Transfer

**Internal Use Only:**

- This extension is designed exclusively for internal Acquia employee use
- Data may be shared with configured services as described above, or when an employee pastes copied information into an AI service
- No data is sold, rented, or traded with any external entities

**Limited Use Compliance:**

- Data is used solely for the extension's single purpose of enhancing Acquia Service Cloud productivity
- No data is used for advertising, marketing, or any purpose unrelated to internal productivity
- Data transfers support configured integrations and employee-initiated sharing
- Access to data shared with external services is governed by those services' policies

## Permissions Used

The extension requests the following permissions for internal productivity functionality:

- **`activeTab`**: Access currently active Acquia Service Cloud tab when employees interact with extension
- **`tabs`**: Manage multiple Service Cloud tabs for intelligent link redirection and case management
- **`scripting`**: Inject productivity enhancement scripts and themes into Service Cloud pages
- **`storage`**: Store credentials, preferences, settings, and feature state using Chrome's local or sync storage
- **`alarms`**: Provide timer reminders and periodic maintenance for optimal performance
- **`declarativeNetRequest`**: Support Acquia Cloud API authentication
- **`webNavigation`** (optional): Enhanced link management for better tab organization
- **Host permissions**: Access supported Salesforce domains, the Toggl API, and Acquia authentication and Cloud API services

All permissions are used exclusively for internal employee productivity enhancement and follow the principle of least privilege.

## Data Security and Encryption

**Local Data Protection:**

- The extension uses Chrome's local and sync storage APIs for settings, credentials, and feature data
- Toggl configuration and prompt settings use Chrome sync storage and may synchronize through the employee's Chrome account
- Timer state and configurations are protected using browser-level security

**Network Security:**

- Toggl and Acquia Cloud API communications use HTTPS for data in transit
- Information pasted into an AI service is handled by that service

**Access Controls:**

- Extension is distributed only through private Chrome Web Store channels to verified Acquia employees
- No unauthorized access to extension functionality
- Employee-controlled optional features with explicit consent requirements

## Data Retention and User Control

**Data Retention:**

- Extension settings and preferences are stored in Chrome local or sync storage until cleared or removed
- Timer state data is retained only as long as needed for session persistence
- Toggl API tokens are stored until employees remove them or uninstall the extension
- Acquia Cloud API credentials are stored until employees remove them or uninstall the extension
- Uninstalling the extension removes all associated local data immediately
- Information already shared with another service is subject to that service's retention practices

**Employee Rights and Controls:**

- Full control over all optional features (timer integration, enhanced link management)
- Ability to disable specific extension permissions through Chrome's extension settings
- Access to locally stored extension data through Chrome's developer tools
- Right to delete all extension data by uninstalling the extension
- Control over Toggl integration and associated data sharing

**Data Modification and Deletion:**

- Employees can modify or delete extension settings at any time through the options interface
- Employees can remove their Toggl configuration through the extension's settings
- Chrome's extension management provides additional data control options
- Complete data removal is achieved through extension uninstallation

## Limited Use Disclosure

This extension complies with Chrome Web Store Limited Use requirements:

**Single Purpose:** This internal tool serves the single purpose of enhancing Acquia employee productivity within Service Cloud environments.

**Minimal Data Use:** Data collection is limited to what is necessary for core productivity features and is used only for the intended functionality.

**No Advertising:** No data is used for advertising, marketing, or any commercial purposes outside of internal productivity enhancement.

**Secure Handling:** Toggl and Acquia Cloud API requests use HTTPS, and extension data is stored using Chrome storage APIs.

**Employee Consent:** Optional features requiring additional data access (like Toggl integration) require explicit employee consent and can be disabled at any time.

## Changes to Privacy Policy

We may update this privacy policy to reflect changes in our practices, new features, or for legal and regulatory compliance. Acquia employees will be notified of any material changes through:

- Extension update notifications in Chrome
- Internal Acquia communication channels
- Updated version information in the extension interface
- Prominent disclosure for any changes affecting data collection or usage

Continued use of the extension after policy updates constitutes acceptance of the revised privacy policy.

## Contact Information

For questions about this privacy policy or the extension:

- **Developer**: Acquia Service Cloud Development Team (Internal)
- **Internal Support**: Contact through Acquia's internal support channels
- **Repository**: https://github.com/mohammadzo/service-cloud-chrome-extension
- **Issues**: For technical issues, use internal Acquia development channels

## Legal Compliance

This internal employee extension complies with:

- Chrome Web Store Developer Program Policies and Limited Use requirements
- Chrome Extension Manifest V3 security and privacy requirements
- Acquia's internal data protection and security policies
- Data minimization principles and employee privacy protection
- GDPR and applicable privacy regulations for employee data

## Employee Privacy Rights

As an internal Acquia tool, employees have additional rights under organizational policies:

- Right to know what data is collected and how it's used
- Right to access their locally stored extension data
- Right to modify or delete extension data at any time
- Right to disable or uninstall the extension without affecting employment
- Right to report privacy concerns through internal Acquia channels
- Protection under Acquia's employee privacy policies and procedures

---

_This privacy policy applies exclusively to the internal Acquia Service Cloud Extension and does not cover the privacy practices of the Acquia Service Cloud platform, Toggl services, or other Acquia systems and tools._
