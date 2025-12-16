# Firebase CLI Cheatsheet

## Setup & Authentication

```bash
# Install Firebase CLI
npm install -g firebase-tools

# Login to Firebase
firebase login

# Logout
firebase logout

# Initialize a new project
firebase init

# List all projects
firebase projects:list

# Switch active project
firebase use <project_id>

# Add a project alias
firebase use --add
```

---

## Firestore

### Rules & Indexes

```bash
# Deploy Firestore rules only
firebase deploy --only firestore:rules

# Deploy Firestore indexes only
firebase deploy --only firestore:indexes

# Deploy both rules and indexes
firebase deploy --only firestore
```

### Emulator

```bash
# Start Firestore emulator
firebase emulators:start --only firestore

# Start with data import
firebase emulators:start --only firestore --import=./seed-data

# Export emulator data on exit
firebase emulators:start --only firestore --export-on-exit=./seed-data
```

### Data Operations (via `firebase firestore:`)

```bash
# Delete all documents in a collection
firebase firestore:delete --all-collections

# Delete a specific collection
firebase firestore:delete <collection_path> --recursive

# Delete a specific document
firebase firestore:delete <document_path>
```

---

## Cloud Functions

### Deployment

```bash
# Deploy all functions
firebase deploy --only functions

# Deploy a specific function
firebase deploy --only functions:<function_name>

# Deploy multiple specific functions
firebase deploy --only functions:funcA,functions:funcB

# Deploy functions from a specific region
firebase deploy --only functions --region=us-central1
```

### Logs

```bash
# View function logs
firebase functions:log

# View logs for a specific function
firebase functions:log --only <function_name>

# Stream logs in real-time
firebase functions:log --follow

# Limit number of log entries
firebase functions:log --lines=50
```

### Shell & Testing

```bash
# Start functions shell for testing
firebase functions:shell

# Start all emulators including functions
firebase emulators:start --only functions

# Run functions with specific project
firebase functions:shell --project=<project_id>
```

### Management

```bash
# List deployed functions
firebase functions:list

# Delete a function
firebase functions:delete <function_name>

# Delete multiple functions
firebase functions:delete funcA funcB

# Delete without confirmation prompt
firebase functions:delete <function_name> --force
```

### Secrets (Environment Config)

```bash
# Set a secret
firebase functions:secrets:set SECRET_NAME

# List all secrets
firebase functions:secrets:access SECRET_NAME

# Destroy a secret
firebase functions:secrets:destroy SECRET_NAME
```

---

## Hosting

### Deployment

```bash
# Deploy hosting only
firebase deploy --only hosting

# Deploy to a specific site (multi-site)
firebase deploy --only hosting:<site_id>

# Deploy with a custom message
firebase deploy --only hosting -m "Deploy message"
```

### Preview Channels

```bash
# Create a preview channel
firebase hosting:channel:deploy <channel_id>

# Set channel expiration (default 7 days)
firebase hosting:channel:deploy <channel_id> --expires 3d

# List all channels
firebase hosting:channel:list

# Delete a channel
firebase hosting:channel:delete <channel_id>

# Open channel URL in browser
firebase hosting:channel:open <channel_id>
```

### Management

```bash
# Disable hosting (take site offline)
firebase hosting:disable

# Clone a version to another site
firebase hosting:clone <source_site>:<version> <target_site>

# View hosting sites
firebase hosting:sites:list

# Create a new hosting site
firebase hosting:sites:create <site_id>

# Delete a hosting site
firebase hosting:sites:delete <site_id>
```

---

## Emulators (All Services)

```bash
# Start all configured emulators
firebase emulators:start

# Start specific emulators
firebase emulators:start --only firestore,functions,hosting

# Start with Emulator UI
firebase emulators:start --ui

# Specify emulator ports
firebase emulators:start --only firestore --port=8080

# Export data when emulators stop
firebase emulators:export ./backup-directory
```

### Emulator Default Ports

| Service        | Default Port |
|----------------|--------------|
| Emulator UI    | 4000         |
| Functions      | 5001         |
| Firestore      | 8080         |
| Hosting        | 5000         |
| Pub/Sub        | 8085         |
| Auth           | 9099         |

---

## Useful Flags

| Flag                  | Description                              |
|-----------------------|------------------------------------------|
| `--project <id>`      | Specify project                          |
| `--debug`             | Enable debug logging                     |
| `--json`              | Output results as JSON                   |
| `--non-interactive`   | Disable prompts (CI/CD)                  |
| `--force`             | Skip confirmation prompts                |
| `--dry-run`           | Preview changes without deploying        |
| `-m "message"`        | Add deploy message                       |

---

## CI/CD Authentication

```bash
# Generate CI token
firebase login:ci

# Use token in CI environment
FIREBASE_TOKEN=<token> firebase deploy

# Or use service account (preferred)
export GOOGLE_APPLICATION_CREDENTIALS="path/to/service-account.json"
firebase deploy
```
