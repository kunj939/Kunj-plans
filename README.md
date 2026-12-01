# Mission 1Cr v2
Mobile-first offline roadmap tracker. No dependencies or build step.

Deploy: upload this directory to a GitHub repository and import into Vercel (Other framework, root output, no build command), or run `npx vercel --prod` in this directory. For local testing use `python -m http.server 8000` and open localhost:8000. HTTPS is required for service workers except localhost.

Android: open deployed URL in Chrome > Install app / Add to Home screen. This is a PWA, not a compiled APK. PWABuilder can package the deployed PWA separately.

Use New topic to create a module in any of the four phases. Enter one subtask per line. Expand a topic to add subtasks, edit its name/timeline/subtask list, or delete it. Unchanged subtask text preserves completion when editing; renamed subtasks start unchecked. Export JSON backs up all custom topics and completion state. Import v2 replaces current roadmap after confirmation; v1 imports merge completion. Existing v1 progress migrates automatically on the same origin. LocalStorage is device/browser-specific; clearing site data removes it. No cloud sync. Use synthetic or non-confidential content.
