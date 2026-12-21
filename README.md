# ops-email-workflow
Zero-dependency, offline browser CRM and dynamic email generator for multi-stage stakeholder onboarding under strict IT constraints.
 
Stakeholder Communications & Stage Tracker

A lightweight, zero-dependency, offline-first browser application designed to streamline multi-stage stakeholder onboarding, track communication history, and generate dynamic templated emails—built specifically for restricted enterprise IT environments where external installations or cloud SaaS tools are unavailable.

🎯 The Problem

Managing hundreds of external organizations across a 10+ step onboarding lifecycle (from initial application receipt and document verification to invoicing and final allocation) creates severe bottlenecks when relying on disconnected tools:
• Double-Entry Friction: Manually copying organization records into external tools like Notion while sending emails through legacy web groupware leads to out-of-sync statuses.
• Template Sprawl: Maintaining separate email drafts for conditional add-ons (e.g., including optional chat-channel invites alongside document requests) causes manual copy-paste errors.
• Strict IT Constraints: Enterprise workstations often block pip installations, third-party desktop apps, and automated SMTP scripts.

💡 The Solution

A single-file (index.html) client-side web application that runs locally in any modern browser with zero server, zero dependencies, and zero installation:
• 1-Click CSV Ingestion: Bulk-import clean organization lists from spreadsheet exports without duplicating existing records.
• 10-Stage Pipeline & Audit Log: Track each organization's exact onboarding stage, timestamped email history, and free-text conversation notes in one view.
• Modular Email Generator: Dynamically injects organization metadata ({org_name}, {contact_name}, {amount}, {assignment}) and conditional snippet toggles (e.g., optional messenger invite links) into customizable templates.
• Copy & Auto-Advance Workflow: Copies the finalized email body to the clipboard while automatically logging the send timestamp and advancing the stakeholder's workflow stage.
• Portable State Backups: Stores working state locally in the browser (localStorage) with one-click .json and .csv export/import for safe offline backups.

🛠️ Tech Stack

• Frontend: Vanilla HTML5, CSS3, JavaScript (ES6+)
• Data Persistence: Browser localStorage + Client-side CSV/JSON FileReader & Blob export
• Design Philosophy: Single-file portability, zero external CDN dependencies (100% air-gapped/offline compatible)

🚀 Quick Start

1. Download index.html (or open the live GitHub Pages demo).
2. Load sample_data.csv (or paste your own CSV headers/rows) in the Import Data tab.
3. Select an organization and workflow stage, toggle any optional message blocks, and click Copy & Mark Sent.
4. Paste directly into your email client and export a .json backup anytime to save your progress.
