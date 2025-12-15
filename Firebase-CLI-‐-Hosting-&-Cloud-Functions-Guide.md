# Firebase CLI Guide: Python Functions & Hosting

A comprehensive guide to using the Firebase CLI for Firebase Functions (Python) and Firebase Hosting.

## Table of Contents

- [Installation & Setup](#installation--setup)
- [Project Initialization](#project-initialization)
- [Firebase Functions (Python)](#firebase-functions-python)
- [Firebase Hosting](#firebase-hosting)
- [Deployment Workflows](#deployment-workflows)
- [Environment Configuration](#environment-configuration)
- [Local Development & Testing](#local-development--testing)
- [Common Commands Reference](#common-commands-reference)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

## Installation & Setup

### Installing Firebase CLI

```bash
# Install globally via npm
npm install -g firebase-tools

# Verify installation
firebase --version
```

### Python Requirements

Firebase Functions for Python requires Python 3.10 or later:

```bash
# Check Python version
python3 --version

# Install virtualenv (recommended)
pip install virtualenv
```

### Authentication

```bash
# Login to Firebase (opens browser for authentication)
firebase login

# Login with CI token (for automation)
firebase login:ci

# Logout
firebase logout

# Check current user
firebase login:list
```

### Selecting a Project

```bash
# List all your Firebase projects
firebase projects:list

# Use a specific project
firebase use <project-id>

# Add a project alias (useful for multi-environment setups)
firebase use --add

# Switch between aliases
firebase use production
firebase use staging
```

## Project Initialization

### Initialize a New Firebase Project

```bash
# Initialize in current directory
firebase init

# Initialize specific features
firebase init functions
firebase init hosting
firebase init functions,hosting
```

During initialization:
1. Select Firebase features to set up
2. Choose **Python** as your Cloud Functions language
3. Choose or create a Firebase project
4. Configure feature-specific settings

### Project Structure After Initialization

```
my-firebase-app/
├── .firebaserc           # Project aliases and settings
├── firebase.json         # Firebase configuration
├── .gitignore
├── functions/            # Cloud Functions directory
│   ├── main.py          # Main functions file
│   ├── requirements.txt # Python dependencies
│   └── venv/            # Virtual environment (local only)
└── public/              # Hosting directory (or build/, dist/, etc.)
    ├── index.html
    └── 404.html
```

## Firebase Functions (Python)

### Basic Function Structure

Firebase Functions for Python use decorators to define functions in `functions/main.py`:

```python
from firebase_functions import https_fn, options
from firebase_admin import initialize_app

initialize_app()

# HTTP triggered function
@https_fn.on_request()
def hello_world(req: https_fn.Request) -> https_fn.Response:
    return https_fn.Response("Hello from Firebase!")

# Callable function (for client SDK)
@https_fn.on_call()
def add_message(req: https_fn.CallableRequest) -> dict:
    text = req.data.get("text")
    return {"result": f"Message added: {text}"}

# Background function (triggered by events)
from firebase_functions import identity_fn

@identity_fn.on_user_created()
def on_user_create(event: identity_fn.AuthEvent) -> None:
    user = event.data
    print(f"User created: {user.email}")
```

### Function Configuration

Configure runtime options using the `options` parameter:

```python
from firebase_functions import https_fn, options

@https_fn.on_request(
    timeout_sec=300,
    memory=options.MemoryOption.GB_1,
    max_instances=10,
    min_instances=1
)
def heavy_computation(req: https_fn.Request) -> https_fn.Response:
    # Your code here
    return https_fn.Response("Done")
```

### CORS Configuration

```python
from firebase_functions import https_fn
from flask import Flask, jsonify
import flask_cors

app = Flask(__name__)
flask_cors.CORS(app, origins=["https://your-domain.com"])

@app.route('/api/data', methods=['GET'])
def get_data():
    return jsonify({"message": "Hello"})

@https_fn.on_request()
def api(req: https_fn.Request) -> https_fn.Response:
    with app.request_context(req.environ):
        return app.full_dispatch_request()
```

### Environment-Specific Functions

```python
import os

@https_fn.on_request()
def send_email(req: https_fn.Request) -> https_fn.Response:
    project_id = os.environ.get('GCLOUD_PROJECT')
    is_production = project_id == 'my-prod-project'
    
    if is_production:
        # Send real email
        pass
    else:
        # Log to console for testing
        print(f"Would send email: {req.get_json()}")
    
    return https_fn.Response("OK")
```

### Working with Functions

```bash
# Deploy all functions
firebase deploy --only functions

# Deploy specific function
firebase deploy --only functions:hello_world

# Deploy multiple specific functions
firebase deploy --only functions:hello_world,functions:add_message

# Delete a function
firebase functions:delete hello_world

# View function logs
firebase functions:log

# View logs for specific function
firebase functions:log --only hello_world

# Stream logs in real-time
firebase functions:log --open
```

### Function Dependencies

Manage dependencies in `functions/requirements.txt`:

```txt
firebase-functions>=0.4.0
firebase-admin>=6.0.0
flask>=3.0.0
flask-cors>=4.0.0
requests>=2.31.0
python-dotenv>=1.0.0
```

Install dependencies:

```bash
cd functions

# Create virtual environment
python3 -m venv venv

# Activate virtual environment
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Working with Firestore

```python
from firebase_functions import https_fn, firestore_fn
from firebase_admin import firestore

@firestore_fn.on_document_created(document="users/{user_id}")
def on_user_created(event: firestore_fn.Event[firestore_fn.DocumentSnapshot]) -> None:
    """Triggered when a new user document is created."""
    snapshot = event.data
    user_data = snapshot.to_dict()
    print(f"New user created: {user_data.get('email')}")
    
    # Update another collection
    db = firestore.client()
    db.collection('stats').document('users').update({
        'total_users': firestore.Increment(1)
    })

@https_fn.on_request()
def get_user(req: https_fn.Request) -> https_fn.Response:
    """HTTP endpoint to get user data."""
    user_id = req.args.get('id')
    
    if not user_id:
        return https_fn.Response("Missing user ID", status=400)
    
    db = firestore.client()
    user_doc = db.collection('users').document(user_id).get()
    
    if not user_doc.exists:
        return https_fn.Response("User not found", status=404)
    
    return https_fn.Response(
        response=str(user_doc.to_dict()),
        status=200,
        headers={"Content-Type": "application/json"}
    )
```

### Scheduled Functions

```python
from firebase_functions import scheduler_fn

@scheduler_fn.on_schedule(schedule="every 24 hours")
def daily_cleanup(event: scheduler_fn.ScheduledEvent) -> None:
    """Runs daily cleanup tasks."""
    print("Running daily cleanup...")
    
    db = firestore.client()
    # Delete old records
    cutoff = datetime.now() - timedelta(days=30)
    old_docs = db.collection('logs').where('created_at', '<', cutoff).stream()
    
    for doc in old_docs:
        doc.reference.delete()
    
    print("Cleanup complete")

@scheduler_fn.on_schedule(schedule="0 9 * * MON")
def weekly_report(event: scheduler_fn.ScheduledEvent) -> None:
    """Runs every Monday at 9 AM."""
    print("Generating weekly report...")
    # Your report logic here
```

### Storage Triggers

```python
from firebase_functions import storage_fn
from firebase_admin import storage

@storage_fn.on_object_finalized()
def on_file_upload(event: storage_fn.CloudEvent[storage_fn.StorageObjectData]) -> None:
    """Triggered when a file is uploaded to Storage."""
    file_data = event.data
    bucket_name = file_data.bucket
    file_path = file_data.name
    
    print(f"File uploaded: {file_path}")
    
    # Process the file
    bucket = storage.bucket(bucket_name)
    blob = bucket.blob(file_path)
    
    # Example: Generate thumbnail for images
    if file_path.endswith(('.jpg', '.png', '.jpeg')):
        print(f"Processing image: {file_path}")
        # Your image processing logic here
```

## Firebase Hosting

### Configuration

The `firebase.json` file configures your hosting setup:

```json
{
  "hosting": {
    "public": "public",
    "ignore": [
      "firebase.json",
      "**/.*",
      "**/node_modules/**"
    ],
    "rewrites": [
      {
        "source": "/api/**",
        "function": "api"
      },
      {
        "source": "**",
        "destination": "/index.html"
      }
    ],
    "headers": [
      {
        "source": "**/*.@(js|css)",
        "headers": [
          {
            "key": "Cache-Control",
            "value": "max-age=31536000"
          }
        ]
      }
    ],
    "redirects": [
      {
        "source": "/old-page",
        "destination": "/new-page",
        "type": 301
      }
    ]
  }
}
```

### Key Configuration Options

**public**: Directory to deploy (e.g., `public`, `build`, `dist`)

**ignore**: Files/patterns to exclude from deployment

**rewrites**: Route requests to functions or other paths
- Integrate functions with hosting URLs
- Implement client-side routing (SPA)

**headers**: Set HTTP headers for specific files
- Cache control
- CORS headers
- Security headers

**redirects**: HTTP redirects (301, 302)

**cleanUrls**: Remove `.html` extensions from URLs

**trailingSlash**: Add or remove trailing slashes

### Connecting Hosting to Functions

```json
{
  "hosting": {
    "public": "public",
    "rewrites": [
      {
        "source": "/api/**",
        "function": "api"
      },
      {
        "source": "**",
        "destination": "/index.html"
      }
    ]
  }
}
```

With this configuration, requests to `/api/*` route to your Cloud Function:

```python
# functions/main.py
from firebase_functions import https_fn
from flask import Flask, jsonify, request

app = Flask(__name__)

@app.route('/api/users/<user_id>', methods=['GET'])
def get_user(user_id):
    # Your logic here
    return jsonify({"id": user_id, "name": "User Name"})

@app.route('/api/users', methods=['POST'])
def create_user():
    data = request.get_json()
    # Your logic here
    return jsonify({"success": True, "data": data}), 201

@https_fn.on_request()
def api(req: https_fn.Request) -> https_fn.Response:
    """Main API endpoint that handles all /api/* routes."""
    with app.request_context(req.environ):
        return app.full_dispatch_request()
```

### Working with Hosting

```bash
# Deploy hosting only
firebase deploy --only hosting

# Serve locally before deploying
firebase serve

# Serve on specific port
firebase serve --port 8080

# Serve only hosting
firebase serve --only hosting

# Serve hosting and functions together
firebase serve --only hosting,functions

# View hosting URL
firebase hosting:channel:list
```

### Multiple Sites

Configure multiple hosting sites in the same project:

```json
{
  "hosting": [
    {
      "target": "main-site",
      "public": "public",
      "rewrites": [...]
    },
    {
      "target": "admin-site", 
      "public": "admin",
      "rewrites": [...]
    }
  ]
}
```

Set targets:

```bash
firebase target:apply hosting main-site my-main-site
firebase target:apply hosting admin-site my-admin-site

# Deploy specific site
firebase deploy --only hosting:main-site
```

## Deployment Workflows

### Basic Deployment

```bash
# Deploy everything
firebase deploy

# Deploy specific services
firebase deploy --only hosting
firebase deploy --only functions
firebase deploy --only hosting,functions

# Deploy with message
firebase deploy -m "Deployment message"
```

### Preview Channels

Preview changes before deploying to production:

```bash
# Create a preview channel
firebase hosting:channel:deploy preview-feature

# Deploy to specific channel
firebase hosting:channel:deploy feature-123

# View active channels
firebase hosting:channel:list

# Delete a channel
firebase hosting:channel:delete feature-123

# Deploy to channel with expiration
firebase hosting:channel:deploy preview --expires 7d
```

### Multi-Project Deployment

```bash
# Deploy to staging
firebase use staging
firebase deploy

# Deploy to production
firebase use production
firebase deploy

# Or deploy to specific project
firebase deploy --project my-prod-project
```

### Partial Deployments

```bash
# Deploy specific function
firebase deploy --only functions:send_email

# Deploy specific hosting target
firebase deploy --only hosting:main-site

# Skip functions that haven't changed
firebase deploy --only hosting
```

## Environment Configuration

### Firebase Configuration File

`.firebaserc` stores project configurations:

```json
{
  "projects": {
    "default": "my-dev-project",
    "staging": "my-staging-project",
    "production": "my-prod-project"
  }
}
```

### Environment Variables for Functions

Set environment configuration:

```bash
# Set config value
firebase functions:config:set api.key="abc123" api.url="https://api.example.com"

# Get all config
firebase functions:config:get

# Get specific config
firebase functions:config:get api

# Unset config
firebase functions:config:unset api.key

# Clone config from another project
firebase functions:config:clone --from production
```

Use config in Python functions:

```python
from firebase_functions import https_fn, params
import os

@https_fn.on_request()
def use_config(req: https_fn.Request) -> https_fn.Response:
    # Access via environment variables
    api_key = os.environ.get('API_KEY')
    api_url = os.environ.get('API_URL')
    
    return https_fn.Response(f"Using API: {api_url}")
```

### Environment Variables for Local Testing

Create `.env` file in functions directory:

```bash
API_KEY=abc123
API_URL=https://api.example.com
GCLOUD_PROJECT=my-dev-project
```

Load in local development:

```python
# functions/main.py
import os
from pathlib import Path

# Load .env file in development
if os.environ.get('FUNCTIONS_EMULATOR') == 'true':
    from dotenv import load_dotenv
    env_path = Path(__file__).parent / '.env'
    load_dotenv(env_path)

from firebase_functions import https_fn

@https_fn.on_request()
def use_env(req: https_fn.Request) -> https_fn.Response:
    api_key = os.environ.get('API_KEY')
    return https_fn.Response(f"API Key: {api_key}")
```

### Secrets Management

For sensitive data, use Firebase's secrets feature with the `params` module:

```python
from firebase_functions import https_fn, params

# Define a secret parameter
api_key_param = params.SecretParam('API_KEY')

@https_fn.on_request(
    secrets=[api_key_param]
)
def use_secret(req: https_fn.Request) -> https_fn.Response:
    """Function that accesses a secret."""
    api_key = api_key_param.value
    return https_fn.Response("Secret accessed successfully")
```

Set secrets via CLI:

```bash
# Create or update a secret
firebase functions:secrets:set API_KEY

# List all secrets
firebase functions:secrets:access API_KEY

# Delete a secret
firebase functions:secrets:destroy API_KEY
```

### Defining Parameters

Use parameters for configuration that can be set during deployment:

```python
from firebase_functions import https_fn, params

# String parameter with default
max_items = params.StringParam('MAX_ITEMS', default='10')

# Integer parameter
timeout_seconds = params.IntParam('TIMEOUT_SECONDS', default=30)

@https_fn.on_request()
def configurable_function(req: https_fn.Request) -> https_fn.Response:
    max_val = int(max_items.value)
    timeout = timeout_seconds.value
    
    return https_fn.Response(f"Max items: {max_val}, Timeout: {timeout}s")
```

## Local Development & Testing

### Emulator Suite

The Firebase Emulator Suite lets you run Firebase services locally:

```bash
# Initialize emulators
firebase init emulators

# Start all emulators
firebase emulators:start

# Start specific emulators
firebase emulators:start --only functions,hosting

# Start with import/export
firebase emulators:start --import=./data --export-on-exit
```

### Emulator Configuration

Configure in `firebase.json`:

```json
{
  "emulators": {
    "functions": {
      "port": 5001
    },
    "hosting": {
      "port": 5000
    },
    "firestore": {
      "port": 8080
    },
    "ui": {
      "enabled": true,
      "port": 4000
    }
  }
}
```

### Testing Functions Locally

```bash
# Run emulator with functions
firebase emulators:start --only functions

# Test HTTP function
curl http://localhost:5001/my-project/us-central1/hello_world

# View emulator UI
open http://localhost:4000
```

### Using Emulators in Python Code

Detect when running in the emulator:

```python
import os
from firebase_admin import firestore, initialize_app

# Initialize Firebase Admin
initialize_app()

# Check if running in emulator
if os.environ.get('FUNCTIONS_EMULATOR') == 'true':
    print("Running in emulator mode")
    
    # Connect to Firestore emulator
    os.environ['FIRESTORE_EMULATOR_HOST'] = 'localhost:8080'

@https_fn.on_request()
def emulator_aware_function(req: https_fn.Request) -> https_fn.Response:
    is_emulator = os.environ.get('FUNCTIONS_EMULATOR') == 'true'
    
    db = firestore.client()
    # Your logic here
    
    return https_fn.Response(f"Emulator mode: {is_emulator}")
```

### Debugging Python Functions

Use Python's built-in debugger or IDE debugging:

```python
# Add breakpoint in your code
import pdb

@https_fn.on_request()
def debug_function(req: https_fn.Request) -> https_fn.Response:
    data = req.get_json()
    
    # Set breakpoint
    pdb.set_trace()
    
    # Your logic here
    result = process_data(data)
    
    return https_fn.Response(str(result))
```

For VS Code debugging, create `.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug Firebase Functions",
      "type": "python",
      "request": "launch",
      "module": "firebase_functions",
      "args": ["emulators:start", "--only", "functions"],
      "console": "integratedTerminal",
      "justMyCode": false
    }
  ]
}
```

### Unit Testing Functions

Create `functions/test_main.py`:

```python
import unittest
from unittest.mock import Mock, patch
from firebase_functions import https_fn
from main import hello_world, add_message

class TestFunctions(unittest.TestCase):
    
    def test_hello_world(self):
        """Test the hello_world function."""
        # Create mock request
        req = Mock(spec=https_fn.Request)
        
        # Call function
        response = hello_world(req)
        
        # Assert response
        self.assertEqual(response.status_code, 200)
        self.assertIn("Hello", response.response[0].decode())
    
    def test_add_message(self):
        """Test the add_message callable function."""
        # Create mock request
        req = Mock(spec=https_fn.CallableRequest)
        req.data = {"text": "Test message"}
        
        # Call function
        result = add_message(req)
        
        # Assert result
        self.assertIn("result", result)
        self.assertIn("Test message", result["result"])
    
    @patch('main.firestore.client')
    def test_firestore_function(self, mock_firestore):
        """Test function that uses Firestore."""
        # Setup mock
        mock_db = Mock()
        mock_firestore.return_value = mock_db
        
        # Your test logic here
        pass

if __name__ == '__main__':
    unittest.main()
```

Run tests:

```bash
cd functions

# Activate virtual environment
source venv/bin/activate

# Run tests
python -m pytest test_main.py

# Or with unittest
python -m unittest test_main.py

# Run with coverage
python -m pytest --cov=main test_main.py
```

### Testing Hosting Locally

```bash
# Serve hosting files
firebase serve --only hosting

# View at http://localhost:5000
```

## Common Commands Reference

### Project Management

```bash
firebase projects:list              # List all projects
firebase use <project>              # Switch project
firebase use --add                  # Add project alias
firebase open hosting:site          # Open hosting URL in browser
```

### Deployment

```bash
firebase deploy                     # Deploy everything
firebase deploy --only <target>     # Deploy specific target
firebase deploy -m "message"        # Deploy with message
firebase deploy --force             # Force deploy without confirmation
```

### Functions

```bash
firebase functions:list             # List all functions
firebase functions:delete <name>    # Delete function
firebase functions:log              # View logs
firebase functions:log --only <fn>  # View logs for specific function
firebase functions:config:get       # Get environment config
firebase functions:config:set       # Set environment config
```

### Hosting

```bash
firebase hosting:sites:list         # List hosting sites
firebase hosting:channel:deploy     # Deploy to preview channel
firebase hosting:channel:list       # List preview channels
firebase hosting:channel:delete     # Delete preview channel
```

### Emulators

```bash
firebase emulators:start            # Start emulators
firebase emulators:start --only     # Start specific emulators
firebase emulators:export <path>    # Export emulator data
firebase emulators:start --import   # Import emulator data
```

### General

```bash
firebase login                      # Authenticate
firebase logout                     # Sign out
firebase init                       # Initialize project
firebase serve                      # Serve locally
firebase --help                     # Show help
```

## Best Practices

### Project Structure

```
my-firebase-app/
├── functions/
│   ├── src/              # Organize functions in modules
│   │   ├── __init__.py
│   │   ├── api/
│   │   │   ├── __init__.py
│   │   │   └── users.py
│   │   ├── auth/
│   │   │   ├── __init__.py
│   │   │   └── handlers.py
│   │   └── utils/
│   │       ├── __init__.py
│   │       └── helpers.py
│   ├── main.py           # Main entry point - imports from src/
│   ├── requirements.txt
│   ├── test_main.py      # Tests
│   ├── .env.example      # Example environment variables
│   └── venv/             # Virtual environment (local only)
├── public/               # or build/, dist/
├── .firebaserc
├── firebase.json
├── .gitignore
└── README.md
```

### Organize Functions into Modules

```python
# functions/src/api/users.py
from firebase_functions import https_fn
from firebase_admin import firestore

def get_user_handler(user_id: str) -> dict:
    """Get user by ID."""
    db = firestore.client()
    user_doc = db.collection('users').document(user_id).get()
    
    if not user_doc.exists:
        return None
    
    return user_doc.to_dict()

@https_fn.on_request()
def get_user(req: https_fn.Request) -> https_fn.Response:
    """HTTP endpoint to get user."""
    user_id = req.args.get('id')
    
    if not user_id:
        return https_fn.Response("Missing user ID", status=400)
    
    user = get_user_handler(user_id)
    
    if not user:
        return https_fn.Response("User not found", status=404)
    
    return https_fn.Response(str(user), status=200)

# functions/main.py
from firebase_admin import initialize_app
from src.api.users import get_user
from src.auth.handlers import on_user_create

# Initialize Firebase Admin SDK
initialize_app()

# Export functions
# Note: Functions are automatically discovered by the Firebase SDK
```

### Error Handling

```python
from firebase_functions import https_fn
import logging
import traceback

# Set up logging
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

@https_fn.on_request()
def safe_function(req: https_fn.Request) -> https_fn.Response:
    """Function with proper error handling."""
    try:
        data = req.get_json()
        
        # Validate input
        if not data or 'text' not in data:
            return https_fn.Response(
                '{"error": "Missing required field: text"}',
                status=400,
                headers={'Content-Type': 'application/json'}
            )
        
        # Process data
        result = process_data(data['text'])
        
        # Return success
        return https_fn.Response(
            f'{{"success": true, "result": "{result}"}}',
            status=200,
            headers={'Content-Type': 'application/json'}
        )
        
    except ValueError as e:
        logger.error(f"Validation error: {e}")
        return https_fn.Response(
            f'{{"error": "Invalid input: {str(e)}"}}',
            status=400,
            headers={'Content-Type': 'application/json'}
        )
        
    except Exception as e:
        logger.error(f"Unexpected error: {e}")
        logger.error(traceback.format_exc())
        return https_fn.Response(
            '{"error": "Internal server error"}',
            status=500,
            headers={'Content-Type': 'application/json'}
        )

def process_data(text: str) -> str:
    """Process text data."""
    if not text or len(text) < 3:
        raise ValueError("Text must be at least 3 characters")
    
    return text.upper()
```

### Performance Optimization

1. **Cold Start Reduction**: Initialize connections globally, use lazy loading
2. **Function Splitting**: Keep functions focused and lightweight
3. **Caching**: Use Cloud CDN for static assets, in-memory caching for data
4. **Proper Cleanup**: Use context managers and ensure resources are released

```python
from firebase_admin import initialize_app, firestore
from functools import lru_cache
import logging

# Initialize once at module level (outside function)
initialize_app()
db = firestore.client()

# Cache expensive computations
@lru_cache(maxsize=128)
def get_config_value(key: str) -> str:
    """Get configuration value with caching."""
    doc = db.collection('config').document('settings').get()
    return doc.to_dict().get(key)

@https_fn.on_request()
def optimized_function(req: https_fn.Request) -> https_fn.Response:
    """Optimized function that reuses connections."""
    # Reuses the global db connection
    users = db.collection('users').limit(10).stream()
    
    # Use cached config
    max_items = get_config_value('max_items')
    
    result = [user.to_dict() for user in users]
    
    return https_fn.Response(str(result))

# Use context managers for cleanup
@https_fn.on_request()
def with_cleanup(req: https_fn.Request) -> https_fn.Response:
    """Function with proper resource cleanup."""
    import tempfile
    
    with tempfile.NamedTemporaryFile(mode='w', delete=True) as tmp:
        # Use temporary file
        tmp.write("data")
        tmp.flush()
        # File is automatically cleaned up
    
    return https_fn.Response("Done")
```

### Security

1. **Validate Input**: Always validate and sanitize user input
2. **Use Authentication**: Verify user identity in functions
3. **Set CORS Properly**: Configure CORS headers appropriately
4. **Environment Variables**: Never commit secrets to version control
5. **Use Type Hints**: Leverage Python type hints for better code safety

```python
from firebase_functions import https_fn
from firebase_admin import auth
import re

def validate_email(email: str) -> bool:
    """Validate email format."""
    pattern = r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
    return bool(re.match(pattern, email))

@https_fn.on_call()
def secure_callable_function(req: https_fn.CallableRequest) -> dict:
    """Secure callable function with authentication."""
    # Check authentication
    if not req.auth:
        raise https_fn.HttpsError(
            code=https_fn.FunctionsErrorCode.UNAUTHENTICATED,
            message='User must be authenticated'
        )
    
    # Get user ID
    user_id = req.auth.uid
    
    # Validate input
    text = req.data.get('text')
    if not text or not isinstance(text, str):
        raise https_fn.HttpsError(
            code=https_fn.FunctionsErrorCode.INVALID_ARGUMENT,
            message='Text must be a non-empty string'
        )
    
    if len(text) > 1000:
        raise https_fn.HttpsError(
            code=https_fn.FunctionsErrorCode.INVALID_ARGUMENT,
            message='Text must be less than 1000 characters'
        )
    
    # Your logic here
    result = f"Processed for user {user_id}: {text}"
    
    return {"success": True, "result": result}

@https_fn.on_request()
def admin_only_function(req: https_fn.Request) -> https_fn.Response:
    """Function that requires admin privileges."""
    # Get ID token from Authorization header
    auth_header = req.headers.get('Authorization')
    
    if not auth_header or not auth_header.startswith('Bearer '):
        return https_fn.Response('Unauthorized', status=401)
    
    id_token = auth_header.split('Bearer ')[1]
    
    try:
        # Verify token
        decoded_token = auth.verify_id_token(id_token)
        
        # Check custom claims
        if not decoded_token.get('admin'):
            return https_fn.Response('Forbidden: Admin access required', status=403)
        
        # Your admin logic here
        return https_fn.Response('Admin action completed')
        
    except auth.InvalidIdTokenError:
        return https_fn.Response('Invalid token', status=401)
    except Exception as e:
        logging.error(f"Auth error: {e}")
        return https_fn.Response('Authentication error', status=500)
```

### CI/CD Integration

Example GitHub Actions workflow for Python functions:

```yaml
# .github/workflows/deploy.yml
name: Deploy to Firebase
on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      
      - name: Install Python dependencies
        run: |
          cd functions
          python -m pip install --upgrade pip
          pip install -r requirements.txt
      
      - name: Run tests
        run: |
          cd functions
          python -m pytest
      
      - name: Deploy to Firebase
        uses: w9jds/firebase-action@master
        with:
          args: deploy --only functions,hosting
        env:
          FIREBASE_TOKEN: ${{ secrets.FIREBASE_TOKEN }}
          GCP_SA_KEY: ${{ secrets.GCP_SA_KEY }}
```

Multi-environment deployment:

```yaml
name: Deploy to Multiple Environments
on:
  push:
    branches: [ main, staging ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      
      - name: Install dependencies
        run: |
          cd functions
          pip install -r requirements.txt
      
      - name: Deploy to Staging
        if: github.ref == 'refs/heads/staging'
        uses: w9jds/firebase-action@master
        with:
          args: deploy --only functions,hosting --project staging
        env:
          FIREBASE_TOKEN: ${{ secrets.FIREBASE_TOKEN }}
      
      - name: Deploy to Production
        if: github.ref == 'refs/heads/main'
        uses: w9jds/firebase-action@master
        with:
          args: deploy --only functions,hosting --project production
        env:
          FIREBASE_TOKEN: ${{ secrets.FIREBASE_TOKEN }}
```

### Version Control

`.gitignore` should include:

```
# Firebase
.firebase/
firebase-debug.log
firestore-debug.log
ui-debug.log

# Python
functions/venv/
functions/.env
functions/__pycache__/
functions/*.pyc
functions/.pytest_cache/
functions/.coverage
functions/htmlcov/

# Build outputs
public/bundle.js
dist/
build/

# OS
.DS_Store
Thumbs.db

# IDE
.vscode/
.idea/
*.swp
*.swo
```

Requirements file management:

```bash
# Generate requirements.txt from current environment
cd functions
pip freeze > requirements.txt

# Or use pip-tools for better dependency management
pip install pip-tools
pip-compile requirements.in

# Lock specific versions
echo "firebase-functions==0.4.0" >> requirements.txt
echo "firebase-admin==6.2.0" >> requirements.txt
```

## Troubleshooting

### Common Issues

**"Error: HTTP Error: 403"**
- Check authentication: `firebase login:list`
- Verify project access: `firebase projects:list`
- Try re-authenticating: `firebase logout && firebase login`

**"Functions deployment failed"**
- Check Python version (must be 3.10+): `python3 --version`
- Verify dependencies in `requirements.txt`
- Check function syntax and imports
- Ensure `firebase-functions` and `firebase-admin` are installed
- Review deployment logs: `firebase functions:log`

**"ModuleNotFoundError" in deployed function**
- Ensure all dependencies are listed in `requirements.txt`
- Check that package names are correct (use `pip freeze` to verify)
- Deploy again after updating requirements.txt

**"Python version mismatch"**
- Ensure Python 3.10+ is used locally
- Check that your local Python version matches the runtime
- Update virtual environment: `python3.11 -m venv venv`

**"Hosting not updating"**
- Clear CDN cache (can take a few minutes)
- Check `public` directory in `firebase.json`
- Verify files are in the correct directory
- Try hard refresh: Ctrl+Shift+R (Cmd+Shift+R on Mac)

**"Port already in use"**
- Kill existing Firebase process
- Use different port: `firebase serve --port 8080`
- Check for other processes: `lsof -i :5000`

**"Function timeout"**
- Increase timeout in function decorator: `timeout_sec=300`
- Optimize function code
- Check for blocking operations
- Ensure async operations complete properly

**"CORS errors"**
- Add CORS middleware using Flask-CORS
- Configure headers in `firebase.json`

```python
from flask import Flask
from flask_cors import CORS

app = Flask(__name__)
CORS(app, origins=['https://yourdomain.com'])

@app.route('/api/data')
def get_data():
    return {'data': 'value'}
```

**"Import errors in emulator"**
- Ensure virtual environment is activated when testing
- Install all dependencies: `pip install -r requirements.txt`
- Check Python path: `export PYTHONPATH="${PYTHONPATH}:${PWD}/functions"`

**"Function not discovered"**
- Ensure functions use proper decorators (`@https_fn.on_request()`)
- Check that `main.py` is in the functions directory
- Verify function names don't conflict with Python keywords
- Make sure functions are at module level, not nested

**"Firestore permission denied"**
```python
# Initialize admin SDK with credentials
import firebase_admin
from firebase_admin import credentials

cred = credentials.ApplicationDefault()
firebase_admin.initialize_app(cred)
```

**"Cold start timeout"**
- Reduce function size and dependencies
- Use global variables for initialization
- Consider using min_instances for critical functions:

```python
@https_fn.on_request(
    min_instances=1,  # Keep at least 1 instance warm
    max_instances=10
)
def critical_function(req: https_fn.Request) -> https_fn.Response:
    return https_fn.Response("Fast response")
```

### Getting Help

```bash
# View command help
firebase <command> --help

# Check Firebase status
firebase status

# View all logs with limit
firebase functions:log --lines 100

# Enable debug mode
firebase --debug deploy

# Check Python version in functions
cd functions
python3 --version
```

### Debug Logging in Functions

```python
import logging
from firebase_functions import https_fn

# Configure logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)
logger = logging.getLogger(__name__)

@https_fn.on_request()
def debug_function(req: https_fn.Request) -> https_fn.Response:
    logger.info(f"Request received: {req.method}")
    logger.debug(f"Request data: {req.get_json()}")
    
    try:
        result = process_request(req)
        logger.info("Request processed successfully")
        return https_fn.Response(str(result))
    except Exception as e:
        logger.error(f"Error processing request: {e}", exc_info=True)
        return https_fn.Response("Error", status=500)
```

### Useful Resources

- [Firebase Documentation](https://firebase.google.com/docs)
- [Firebase CLI Reference](https://firebase.google.com/docs/cli)
- [Cloud Functions for Python Documentation](https://firebase.google.com/docs/functions/python)
- [Hosting Documentation](https://firebase.google.com/docs/hosting)
- [Python Firebase Admin SDK](https://firebase.google.com/docs/admin/setup)
- [Firebase Extensions](https://firebase.google.com/products/extensions)

---

## Quick Start Checklist

- [ ] Install Firebase CLI: `npm install -g firebase-tools`
- [ ] Ensure Python 3.10+ is installed: `python3 --version`
- [ ] Authenticate: `firebase login`
- [ ] Initialize project: `firebase init` (select Python for Functions)
- [ ] Set up functions directory with `functions/main.py`
- [ ] Create virtual environment: `cd functions && python3 -m venv venv`
- [ ] Activate venv: `source venv/bin/activate`
- [ ] Install dependencies: `pip install -r requirements.txt`
- [ ] Configure `firebase.json` for hosting
- [ ] Test locally: `firebase emulators:start`
- [ ] Deploy: `firebase deploy`
- [ ] Set up environment config or secrets as needed
- [ ] Configure CI/CD pipeline with Python steps
- [ ] Set up multiple environments (staging, production)

---

This guide covers the essentials for working with Firebase Functions (Python) and Hosting via the CLI. For production applications, also explore Firebase Authentication, Firestore, Storage, and other Firebase services that integrate seamlessly with Functions and Hosting.
