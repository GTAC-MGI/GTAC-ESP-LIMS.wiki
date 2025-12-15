# Firebase Cloud Functions with Python: A Complete Guide

This tutorial provides comprehensive coverage of building, testing, and deploying Firebase Cloud Functions using Python. We'll work through the entire development lifecycle, from initial project setup through production deployment, with particular emphasis on local development using the Firebase Emulator Suite.

## Understanding Firebase Cloud Functions with Python

Firebase Cloud Functions allow you to run backend code in response to events triggered by Firebase features and HTTPS requests. While Node.js has historically been the primary runtime, Firebase now offers first-class support for Python (3.10, 3.11, and 3.12), enabling you to leverage Python's rich ecosystem for serverless functions.

Python Cloud Functions run on Google Cloud Functions (2nd generation) infrastructure, which means they benefit from Cloud Run's capabilities including longer timeout limits (up to 60 minutes), larger instance sizes, and concurrency support.

## Prerequisites

Before beginning, ensure you have the following installed on your system:

- Python 3.10 or later
- Node.js 18 or later (required for Firebase CLI and emulators)
- Firebase CLI version 12.0.0 or later
- A Firebase project (create one at console.firebase.google.com)

Install the Firebase CLI globally if you haven't already:

```bash
npm install -g firebase-tools
```

Verify your installation and authenticate:

```bash
firebase --version
firebase login
```

## Project Setup

### Initializing a Firebase Project

Create a new directory for your project and initialize Firebase:

```bash
mkdir my_firebase_project
cd my_firebase_project
firebase init functions
```

During initialization, select the following options:

1. Choose your Firebase project or create a new one
2. Select **Python** as your language
3. Accept the default directory name (`functions`)
4. Choose whether to use a virtual environment (recommended: yes)

This creates a project structure like this:

```
my_firebase_project/
├── firebase.json
├── .firebaserc
└── functions/
    ├── main.py
    ├── requirements.txt
    └── venv/
```

### Understanding the Project Structure

The `firebase.json` file contains your project configuration, including the Python version and source directory:

```json
{
  "functions": [
    {
      "source": "functions",
      "codebase": "default",
      "runtime": "python312"
    }
  ]
}
```

The `functions/main.py` file is where you define your Cloud Functions. The `requirements.txt` file lists your Python dependencies.

### Setting Up the Virtual Environment

If you opted out of the virtual environment during initialization, create one manually:

```bash
cd functions
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Or preferably, use UV:

https://docs.astral.sh/uv/guides/projects/

```bash
# Initialize uv in the existing project uv init
uv init
uv add $(cat requirements.txt)
# Sync dependencies from existing pyproject.toml uv sync
uv sync
uv venv source .venv/bin/activate # Linux/Mac
# Install all dependencies
uv sync
```

The default `requirements.txt` includes the Firebase Functions SDK:

```
firebase_functions>=0.1.0
```

Add any additional dependencies your functions require to this file.

## Writing Cloud Functions

### HTTP Functions

HTTP functions respond to HTTP requests and are ideal for building REST APIs, webhooks, or any request-response pattern.

```python
from firebase_functions import https_fn
from firebase_admin import initialize_app

initialize_app()

@https_fn.on_request()
def hello_world(req: https_fn.Request) -> https_fn.Response:
    """Simple HTTP function that returns a greeting."""
    name = req.args.get("name", "World")
    return https_fn.Response(f"Hello, {name}!")
```

For more complex HTTP handling, you can access the full request object:

```python
@https_fn.on_request()
def handle_api_request(req: https_fn.Request) -> https_fn.Response:
    """Handle different HTTP methods and return JSON responses."""
    import json
    
    if req.method == "GET":
        user_id = req.args.get("user_id")
        if not user_id:
            return https_fn.Response(
                json.dumps({"error": "user_id is required"}),
                status=400,
                mimetype="application/json"
            )
        return https_fn.Response(
            json.dumps({"user_id": user_id, "status": "found"}),
            mimetype="application/json"
        )
    
    elif req.method == "POST":
        try:
            data = req.get_json()
            # Process the data
            return https_fn.Response(
                json.dumps({"received": data, "processed": True}),
                status=201,
                mimetype="application/json"
            )
        except Exception as e:
            return https_fn.Response(
                json.dumps({"error": str(e)}),
                status=400,
                mimetype="application/json"
            )
    
    return https_fn.Response(
        json.dumps({"error": "Method not allowed"}),
        status=405,
        mimetype="application/json"
    )
```

### Callable Functions

Callable functions are designed to be invoked directly from your client applications using the Firebase SDK. They handle authentication automatically and provide a structured request/response format.

```python
from firebase_functions import https_fn
from firebase_admin import initialize_app

initialize_app()

@https_fn.on_call()
def add_numbers(req: https_fn.CallableRequest) -> dict:
    """Add two numbers together. Callable from client SDKs."""
    data = req.data
    
    if "first" not in data or "second" not in data:
        raise https_fn.HttpsError(
            code=https_fn.FunctionsErrorCode.INVALID_ARGUMENT,
            message="Missing required fields: first and second"
        )
    
    try:
        first = float(data["first"])
        second = float(data["second"])
    except (TypeError, ValueError):
        raise https_fn.HttpsError(
            code=https_fn.FunctionsErrorCode.INVALID_ARGUMENT,
            message="Both first and second must be numbers"
        )
    
    result = first + second
    
    return {
        "result": result,
        "operation": "addition",
        "operands": [first, second]
    }
```

To require authentication for callable functions:

```python
@https_fn.on_call()
def protected_function(req: https_fn.CallableRequest) -> dict:
    """A function that requires authentication."""
    if req.auth is None:
        raise https_fn.HttpsError(
            code=https_fn.FunctionsErrorCode.UNAUTHENTICATED,
            message="You must be logged in to call this function"
        )
    
    user_id = req.auth.uid
    email = req.auth.token.get("email", "unknown")
    
    return {
        "message": f"Hello, authenticated user!",
        "user_id": user_id,
        "email": email
    }
```

### Firestore Triggers

Firestore triggers execute in response to document changes in your Cloud Firestore database.

```python
from firebase_functions.firestore_fn import (
    on_document_created,
    on_document_updated,
    on_document_deleted,
    on_document_written,
    Event,
    Change,
    DocumentSnapshot
)
from firebase_admin import initialize_app, firestore

initialize_app()

@on_document_created(document="users/{user_id}")
def on_user_created(event: Event[DocumentSnapshot]) -> None:
    """Triggered when a new user document is created."""
    user_id = event.params["user_id"]
    user_data = event.data.to_dict()
    
    print(f"New user created: {user_id}")
    print(f"User data: {user_data}")
    
    # Example: Create a welcome notification
    db = firestore.client()
    db.collection("notifications").add({
        "user_id": user_id,
        "type": "welcome",
        "message": f"Welcome, {user_data.get('name', 'new user')}!",
        "created_at": firestore.SERVER_TIMESTAMP,
        "read": False
    })


@on_document_updated(document="orders/{order_id}")
def on_order_updated(event: Event[Change[DocumentSnapshot]]) -> None:
    """Triggered when an order document is updated."""
    order_id = event.params["order_id"]
    
    before_data = event.data.before.to_dict()
    after_data = event.data.after.to_dict()
    
    old_status = before_data.get("status")
    new_status = after_data.get("status")
    
    if old_status != new_status:
        print(f"Order {order_id} status changed: {old_status} -> {new_status}")
        
        # Example: Send notification on status change
        if new_status == "shipped":
            db = firestore.client()
            db.collection("notifications").add({
                "user_id": after_data.get("user_id"),
                "type": "order_shipped",
                "message": f"Your order {order_id} has been shipped!",
                "order_id": order_id,
                "created_at": firestore.SERVER_TIMESTAMP
            })


@on_document_deleted(document="posts/{post_id}")
def on_post_deleted(event: Event[DocumentSnapshot]) -> None:
    """Clean up related data when a post is deleted."""
    post_id = event.params["post_id"]
    deleted_data = event.data.to_dict()
    
    print(f"Post {post_id} deleted, cleaning up comments...")
    
    db = firestore.client()
    
    # Delete all comments for this post
    comments_ref = db.collection("comments").where("post_id", "==", post_id)
    for comment in comments_ref.stream():
        comment.reference.delete()
```

### Authentication Triggers

Authentication triggers respond to user account lifecycle events.

```python
from firebase_functions.identity_fn import (
    before_user_created,
    before_user_signed_in,
    AuthBlockingEvent,
    BeforeCreateResponse,
    BeforeSignInResponse
)
from firebase_functions import auth_fn
from firebase_admin import initialize_app, firestore

initialize_app()

@auth_fn.on_user_created()
def handle_new_user(event: auth_fn.AuthEvent) -> None:
    """Create user profile when a new account is created."""
    user = event.data
    
    db = firestore.client()
    db.collection("users").document(user.uid).set({
        "email": user.email,
        "display_name": user.display_name or "",
        "photo_url": user.photo_url or "",
        "created_at": firestore.SERVER_TIMESTAMP,
        "updated_at": firestore.SERVER_TIMESTAMP,
        "role": "user",
        "settings": {
            "notifications_enabled": True,
            "theme": "system"
        }
    })
    
    print(f"Created profile for new user: {user.uid}")


@auth_fn.on_user_deleted()
def handle_user_deleted(event: auth_fn.AuthEvent) -> None:
    """Clean up user data when account is deleted."""
    user = event.data
    
    db = firestore.client()
    
    # Delete user profile
    db.collection("users").document(user.uid).delete()
    
    # Delete user's posts
    posts = db.collection("posts").where("author_id", "==", user.uid).stream()
    for post in posts:
        post.reference.delete()
    
    print(f"Cleaned up data for deleted user: {user.uid}")


@before_user_created()
def validate_new_user(event: AuthBlockingEvent) -> BeforeCreateResponse:
    """Block user creation based on custom rules."""
    user = event.data
    
    # Example: Only allow specific email domains
    allowed_domains = ["company.com", "partner.org"]
    
    if user.email:
        domain = user.email.split("@")[-1]
        if domain not in allowed_domains:
            from firebase_functions.identity_fn import HttpsError
            raise HttpsError(
                code="invalid-argument",
                message=f"Email domain {domain} is not allowed"
            )
    
    # Optionally modify the user's custom claims
    return BeforeCreateResponse(
        custom_claims={"approved": True, "tier": "free"}
    )
```

### Scheduled Functions

Scheduled functions run on a defined schedule using Cloud Scheduler syntax.

```python
from firebase_functions import scheduler_fn
from firebase_admin import initialize_app, firestore
from datetime import datetime, timedelta

initialize_app()

@scheduler_fn.on_schedule(schedule="every 24 hours")
def daily_cleanup(event: scheduler_fn.ScheduledEvent) -> None:
    """Run daily cleanup tasks."""
    db = firestore.client()
    
    # Delete notifications older than 30 days
    cutoff_date = datetime.now() - timedelta(days=30)
    
    old_notifications = (
        db.collection("notifications")
        .where("created_at", "<", cutoff_date)
        .stream()
    )
    
    deleted_count = 0
    for notification in old_notifications:
        notification.reference.delete()
        deleted_count += 1
    
    print(f"Daily cleanup complete. Deleted {deleted_count} old notifications.")


@scheduler_fn.on_schedule(schedule="0 9 * * 1")  # Every Monday at 9 AM
def weekly_report(event: scheduler_fn.ScheduledEvent) -> None:
    """Generate and send weekly reports."""
    db = firestore.client()
    
    # Calculate date range for the past week
    end_date = datetime.now()
    start_date = end_date - timedelta(days=7)
    
    # Aggregate data for the report
    new_users = (
        db.collection("users")
        .where("created_at", ">=", start_date)
        .where("created_at", "<", end_date)
        .stream()
    )
    
    user_count = sum(1 for _ in new_users)
    
    # Store the report
    db.collection("reports").add({
        "type": "weekly",
        "period_start": start_date,
        "period_end": end_date,
        "metrics": {
            "new_users": user_count
        },
        "generated_at": firestore.SERVER_TIMESTAMP
    })
    
    print(f"Weekly report generated: {user_count} new users")


@scheduler_fn.on_schedule(schedule="*/5 * * * *")  # Every 5 minutes
def health_check(event: scheduler_fn.ScheduledEvent) -> None:
    """Perform regular health checks."""
    import requests
    
    endpoints = [
        "https://api.example.com/health",
        "https://external-service.com/status"
    ]
    
    db = firestore.client()
    
    for endpoint in endpoints:
        try:
            response = requests.get(endpoint, timeout=10)
            status = "healthy" if response.status_code == 200 else "degraded"
        except Exception as e:
            status = "unhealthy"
            print(f"Health check failed for {endpoint}: {e}")
        
        db.collection("health_checks").add({
            "endpoint": endpoint,
            "status": status,
            "checked_at": firestore.SERVER_TIMESTAMP
        })
```

### Pub/Sub Triggers

Pub/Sub triggers respond to messages published to Google Cloud Pub/Sub topics.

```python
from firebase_functions import pubsub_fn
from firebase_admin import initialize_app, firestore
import json
import base64

initialize_app()

@pubsub_fn.on_message_published(topic="order-events")
def process_order_event(event: pubsub_fn.CloudEvent[pubsub_fn.MessagePublishedData]) -> None:
    """Process order events from Pub/Sub."""
    # Decode the message data
    message_data = event.data.message.data
    
    if message_data:
        decoded_data = base64.b64decode(message_data).decode("utf-8")
        order_event = json.loads(decoded_data)
    else:
        order_event = {}
    
    # Get message attributes
    attributes = event.data.message.attributes or {}
    event_type = attributes.get("event_type", "unknown")
    
    print(f"Received order event: {event_type}")
    print(f"Event data: {order_event}")
    
    db = firestore.client()
    
    if event_type == "order_placed":
        # Process new order
        db.collection("order_processing_queue").add({
            "order_id": order_event.get("order_id"),
            "status": "pending",
            "received_at": firestore.SERVER_TIMESTAMP,
            "data": order_event
        })
    
    elif event_type == "payment_received":
        # Update order status
        order_id = order_event.get("order_id")
        if order_id:
            db.collection("orders").document(order_id).update({
                "payment_status": "completed",
                "payment_received_at": firestore.SERVER_TIMESTAMP
            })
```

### Storage Triggers

Storage triggers respond to changes in Cloud Storage buckets.

```python
from firebase_functions import storage_fn
from firebase_admin import initialize_app, storage
from google.cloud import vision
import os

initialize_app()

@storage_fn.on_object_finalized()
def process_uploaded_image(event: storage_fn.CloudEvent[storage_fn.StorageObjectData]) -> None:
    """Process images when they're uploaded to Cloud Storage."""
    file_data = event.data
    
    bucket_name = file_data.bucket
    file_path = file_data.name
    content_type = file_data.content_type
    
    # Only process images
    if not content_type or not content_type.startswith("image/"):
        print(f"Skipping non-image file: {file_path}")
        return
    
    print(f"Processing image: {file_path} from bucket {bucket_name}")
    
    # Example: Generate image metadata using Cloud Vision API
    client = vision.ImageAnnotatorClient()
    
    image = vision.Image(
        source=vision.ImageSource(
            gcs_image_uri=f"gs://{bucket_name}/{file_path}"
        )
    )
    
    # Detect labels
    response = client.label_detection(image=image)
    labels = [label.description for label in response.label_annotations]
    
    # Store metadata
    from firebase_admin import firestore
    db = firestore.client()
    
    db.collection("image_metadata").add({
        "file_path": file_path,
        "bucket": bucket_name,
        "content_type": content_type,
        "size": file_data.size,
        "labels": labels,
        "processed_at": firestore.SERVER_TIMESTAMP
    })
    
    print(f"Image processed. Labels: {labels}")


@storage_fn.on_object_deleted()
def handle_file_deletion(event: storage_fn.CloudEvent[storage_fn.StorageObjectData]) -> None:
    """Clean up metadata when a file is deleted."""
    file_data = event.data
    file_path = file_data.name
    
    from firebase_admin import firestore
    db = firestore.client()
    
    # Find and delete associated metadata
    metadata_docs = (
        db.collection("image_metadata")
        .where("file_path", "==", file_path)
        .stream()
    )
    
    for doc in metadata_docs:
        doc.reference.delete()
        print(f"Deleted metadata for: {file_path}")
```

## Function Configuration

### Setting Runtime Options

Configure function resources, timeouts, and other runtime options using decorators:

```python
from firebase_functions import https_fn, options

# Set global options for all functions in this file
options.set_global_options(
    region=options.SupportedRegion.US_CENTRAL1,
    memory=options.MemoryOption.MB_256
)

@https_fn.on_request(
    memory=options.MemoryOption.GB_1,
    timeout_sec=300,
    min_instances=1,
    max_instances=10,
    concurrency=80
)
def resource_intensive_function(req: https_fn.Request) -> https_fn.Response:
    """A function with custom resource allocation."""
    # This function has 1GB memory and 5-minute timeout
    # It maintains at least 1 warm instance and scales up to 10
    return https_fn.Response("Processing complete")


@https_fn.on_request(
    region=[options.SupportedRegion.US_EAST1, options.SupportedRegion.EUROPE_WEST1],
    cors=options.CorsOptions(
        cors_origins=["https://example.com", "https://app.example.com"],
        cors_methods=["GET", "POST"]
    )
)
def multi_region_function(req: https_fn.Request) -> https_fn.Response:
    """A function deployed to multiple regions with CORS configured."""
    return https_fn.Response("Hello from multiple regions!")
```

### Environment Variables and Secrets

Access environment variables and secrets in your functions:

```python
from firebase_functions import https_fn
from firebase_functions.params import StringParam, SecretParam
import os

# Define parameters
api_key = SecretParam("API_KEY")
environment = StringParam("ENVIRONMENT", default="development")

@https_fn.on_request(secrets=[api_key])
def function_with_secrets(req: https_fn.Request) -> https_fn.Response:
    """Access secrets securely."""
    # Access the secret value
    key = api_key.value
    env = environment.value
    
    # Use the API key (don't log or expose it!)
    return https_fn.Response(f"Running in {env} environment")
```

Set secrets using the Firebase CLI:

```bash
firebase functions:secrets:set API_KEY
```

## Using the Firebase Emulator Suite

The Firebase Emulator Suite allows you to test your Cloud Functions locally before deploying them to production. This is invaluable for development as it provides fast iteration cycles and doesn't incur any costs.

### Installing and Configuring Emulators

Initialize the emulators for your project:

```bash
firebase init emulators
```

Select the emulators you need. For Cloud Functions development, you'll typically want Functions, Firestore, and Authentication emulators at minimum.

Your `firebase.json` will be updated with emulator configuration:

```json
{
  "functions": [
    {
      "source": "functions",
      "codebase": "default",
      "runtime": "python312"
    }
  ],
  "emulators": {
    "auth": {
      "port": 9099
    },
    "functions": {
      "port": 5001
    },
    "firestore": {
      "port": 8080
    },
    "pubsub": {
      "port": 8085
    },
    "storage": {
      "port": 9199
    },
    "ui": {
      "enabled": true,
      "port": 4000
    },
    "singleProjectMode": true
  }
}
```

### Starting the Emulators

Start all configured emulators:

```bash
firebase emulators:start
```

Or start specific emulators:

```bash
firebase emulators:start --only functions,firestore,auth
```

Once started, you'll see output indicating the ports for each emulator and a URL for the Emulator UI (typically http://localhost:4000).

### Testing HTTP Functions Locally

With the emulators running, you can test HTTP functions using curl or any HTTP client:

```bash
# Test a simple HTTP function
curl http://localhost:5001/YOUR_PROJECT_ID/us-central1/hello_world?name=Developer

# Test a POST request
curl -X POST http://localhost:5001/YOUR_PROJECT_ID/us-central1/handle_api_request \
  -H "Content-Type: application/json" \
  -d '{"key": "value"}'
```

### Testing Callable Functions

To test callable functions, you need to make a POST request with the proper format:

```bash
curl -X POST http://localhost:5001/YOUR_PROJECT_ID/us-central1/add_numbers \
  -H "Content-Type: application/json" \
  -d '{"data": {"first": 10, "second": 20}}'
```

### Testing Firestore Triggers

The Emulator UI provides an interface for creating, updating, and deleting Firestore documents. When you make changes through the UI or via your application connected to the emulator, your Firestore triggers will execute locally.

Connect your application to the emulator by setting environment variables or configuring the Firebase SDK:

```python
# In your test setup or application
import os
os.environ["FIRESTORE_EMULATOR_HOST"] = "localhost:8080"

from firebase_admin import initialize_app, firestore
initialize_app()
db = firestore.client()

# Operations on this client will use the emulator
db.collection("users").document("test_user").set({
    "name": "Test User",
    "email": "test@example.com"
})
# This will trigger your on_user_created function locally
```

### Testing Authentication Triggers

Use the Auth emulator to test authentication-related functions:

```python
import os
os.environ["FIREBASE_AUTH_EMULATOR_HOST"] = "localhost:9099"

from firebase_admin import initialize_app, auth
initialize_app()

# Create a test user - this will trigger on_user_created
user = auth.create_user(
    email="test@example.com",
    password="testpassword123",
    display_name="Test User"
)

# Delete the user - this will trigger on_user_deleted
auth.delete_user(user.uid)
```

### Testing Pub/Sub Triggers

The Pub/Sub emulator allows you to publish messages locally:

```bash
# Using the gcloud CLI
gcloud beta emulators pubsub start --project=YOUR_PROJECT_ID --host-port=localhost:8085

# In another terminal, publish a message
curl -X POST "http://localhost:8085/v1/projects/YOUR_PROJECT_ID/topics/order-events:publish" \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [{
      "data": "eyJvcmRlcl9pZCI6ICIxMjM0NSJ9",
      "attributes": {"event_type": "order_placed"}
    }]
  }'
```

### Emulator Data Management

Export emulator data to persist it between sessions:

```bash
firebase emulators:export ./emulator_data
```

Import previously exported data when starting:

```bash
firebase emulators:start --import=./emulator_data
```

Automatically export data on shutdown:

```bash
firebase emulators:start --import=./emulator_data --export-on-exit
```

### Writing Integration Tests

Create a test file that uses the emulators:

```python
# tests/test_functions.py
import pytest
import requests
import os
from firebase_admin import initialize_app, firestore, auth
import time

# Configure emulator hosts
os.environ["FIRESTORE_EMULATOR_HOST"] = "localhost:8080"
os.environ["FIREBASE_AUTH_EMULATOR_HOST"] = "localhost:9099"

PROJECT_ID = "your-project-id"
FUNCTIONS_BASE_URL = f"http://localhost:5001/{PROJECT_ID}/us-central1"

@pytest.fixture(scope="module")
def firebase_app():
    """Initialize Firebase app for testing."""
    app = initialize_app()
    yield app
    # Cleanup could go here

@pytest.fixture
def db(firebase_app):
    """Get Firestore client."""
    return firestore.client()


class TestHttpFunctions:
    def test_hello_world(self):
        """Test the hello_world HTTP function."""
        response = requests.get(f"{FUNCTIONS_BASE_URL}/hello_world")
        assert response.status_code == 200
        assert "Hello" in response.text
    
    def test_hello_world_with_name(self):
        """Test hello_world with a name parameter."""
        response = requests.get(f"{FUNCTIONS_BASE_URL}/hello_world?name=Tester")
        assert response.status_code == 200
        assert "Tester" in response.text


class TestCallableFunctions:
    def test_add_numbers(self):
        """Test the add_numbers callable function."""
        response = requests.post(
            f"{FUNCTIONS_BASE_URL}/add_numbers",
            json={"data": {"first": 5, "second": 3}},
            headers={"Content-Type": "application/json"}
        )
        assert response.status_code == 200
        result = response.json()
        assert result["result"]["result"] == 8
    
    def test_add_numbers_missing_params(self):
        """Test add_numbers with missing parameters."""
        response = requests.post(
            f"{FUNCTIONS_BASE_URL}/add_numbers",
            json={"data": {"first": 5}},
            headers={"Content-Type": "application/json"}
        )
        assert response.status_code == 400


class TestFirestoreTriggers:
    def test_user_creation_trigger(self, db):
        """Test that creating a user triggers the on_user_created function."""
        # Create a user document
        user_data = {
            "name": "Test User",
            "email": "trigger_test@example.com"
        }
        user_ref = db.collection("users").document("trigger_test_user")
        user_ref.set(user_data)
        
        # Wait for the trigger to execute
        time.sleep(2)
        
        # Check that a notification was created
        notifications = list(
            db.collection("notifications")
            .where("user_id", "==", "trigger_test_user")
            .where("type", "==", "welcome")
            .stream()
        )
        
        assert len(notifications) > 0
        
        # Cleanup
        user_ref.delete()
        for notification in notifications:
            notification.reference.delete()
```

Run tests with the emulators:

```bash
# Start emulators in one terminal
firebase emulators:start

# Run tests in another terminal
cd functions
source venv/bin/activate
pytest tests/ -v
```

## Deploying Functions

### Deploying All Functions

Deploy all functions to Firebase:

```bash
firebase deploy --only functions
```

### Deploying Specific Functions

Deploy individual functions by name:

```bash
firebase deploy --only functions:hello_world,functions:add_numbers
```

### Deploying to Specific Regions

If you've configured multiple regions, you can deploy to specific ones:

```bash
firebase deploy --only functions:multi_region_function
```

### Viewing Deployment Logs

After deployment, view function logs:

```bash
firebase functions:log
```

Or view logs for specific functions:

```bash
firebase functions:log --only hello_world
```

### Managing Function Versions

List deployed functions:

```bash
firebase functions:list
```

Delete functions that are no longer needed:

```bash
firebase functions:delete hello_world
```

## Best Practices

### Error Handling

Implement comprehensive error handling in all functions:

```python
from firebase_functions import https_fn
import logging
import traceback

logger = logging.getLogger(__name__)

@https_fn.on_request()
def robust_function(req: https_fn.Request) -> https_fn.Response:
    """A function with proper error handling."""
    import json
    
    try:
        # Validate input
        data = req.get_json()
        if not data:
            return https_fn.Response(
                json.dumps({"error": "Request body is required"}),
                status=400,
                mimetype="application/json"
            )
        
        # Process request
        result = process_data(data)
        
        return https_fn.Response(
            json.dumps({"success": True, "result": result}),
            mimetype="application/json"
        )
    
    except ValueError as e:
        logger.warning(f"Validation error: {e}")
        return https_fn.Response(
            json.dumps({"error": f"Validation error: {str(e)}"}),
            status=400,
            mimetype="application/json"
        )
    
    except Exception as e:
        logger.error(f"Unexpected error: {e}\n{traceback.format_exc()}")
        return https_fn.Response(
            json.dumps({"error": "Internal server error"}),
            status=500,
            mimetype="application/json"
        )


def process_data(data: dict) -> dict:
    """Process the input data."""
    # Your business logic here
    return {"processed": True}
```

### Idempotency

Design functions to be idempotent, especially for triggered functions that may be retried:

```python
from firebase_functions.firestore_fn import on_document_created, Event, DocumentSnapshot
from firebase_admin import initialize_app, firestore

initialize_app()

@on_document_created(document="orders/{order_id}")
def process_new_order(event: Event[DocumentSnapshot]) -> None:
    """Process orders idempotently using transaction markers."""
    db = firestore.client()
    order_id = event.params["order_id"]
    
    # Check if already processed
    processing_ref = db.collection("order_processing").document(order_id)
    processing_doc = processing_ref.get()
    
    if processing_doc.exists and processing_doc.to_dict().get("completed"):
        print(f"Order {order_id} already processed, skipping")
        return
    
    # Mark as in progress
    processing_ref.set({"started_at": firestore.SERVER_TIMESTAMP, "completed": False})
    
    try:
        # Process the order
        order_data = event.data.to_dict()
        # ... processing logic ...
        
        # Mark as completed
        processing_ref.update({"completed": True, "completed_at": firestore.SERVER_TIMESTAMP})
        
    except Exception as e:
        processing_ref.update({"error": str(e), "failed_at": firestore.SERVER_TIMESTAMP})
        raise
```

### Cold Start Optimization

Minimize cold start times by reducing imports and using lazy loading:

```python
from firebase_functions import https_fn
from firebase_admin import initialize_app

# Initialize Firebase at module level (runs during cold start)
initialize_app()

# Lazy load heavy dependencies
_heavy_client = None

def get_heavy_client():
    """Lazy load expensive clients."""
    global _heavy_client
    if _heavy_client is None:
        from some_heavy_library import HeavyClient
        _heavy_client = HeavyClient()
    return _heavy_client


@https_fn.on_request(min_instances=1)  # Keep one instance warm
def optimized_function(req: https_fn.Request) -> https_fn.Response:
    """A function optimized for cold starts."""
    # Only import and instantiate heavy clients when needed
    client = get_heavy_client()
    result = client.process(req.data)
    return https_fn.Response(result)
```

### Structuring Larger Projects

For projects with many functions, organize them into multiple files:

```
functions/
├── main.py           # Imports and exposes all functions
├── requirements.txt
├── http_handlers.py  # HTTP functions
├── triggers/
│   ├── __init__.py
│   ├── firestore.py  # Firestore triggers
│   ├── auth.py       # Auth triggers
│   └── storage.py    # Storage triggers
├── scheduled/
│   ├── __init__.py
│   └── jobs.py       # Scheduled functions
└── utils/
    ├── __init__.py
    └── helpers.py    # Shared utilities
```

In `main.py`, import and expose all functions:

```python
from firebase_admin import initialize_app

initialize_app()

# Import all functions so they're discovered by the Firebase CLI
from http_handlers import hello_world, handle_api_request, add_numbers
from triggers.firestore import on_user_created, on_order_updated
from triggers.auth import handle_new_user, handle_user_deleted
from triggers.storage import process_uploaded_image
from scheduled.jobs import daily_cleanup, weekly_report
```

## Troubleshooting Common Issues

### Functions Not Deploying

If functions fail to deploy, check the following:

1. Ensure your `requirements.txt` includes all dependencies
2. Verify Python version compatibility (3.10, 3.11, or 3.12)
3. Check for syntax errors by running `python -m py_compile main.py`
4. Review deployment logs with `firebase deploy --debug`

### Emulator Connection Issues

If you can't connect to emulators:

1. Verify emulators are running with `firebase emulators:start`
2. Check the correct ports are being used (see `firebase.json`)
3. Ensure environment variables are set before initializing Firebase Admin

### Trigger Not Firing

If Firestore or other triggers aren't executing:

1. Verify the document path pattern matches exactly
2. Check emulator logs for errors
3. Ensure Firebase Admin is initialized in your function file
4. For production, verify IAM permissions are correct

### Cold Start Timeouts

If functions timeout during cold start:

1. Reduce top-level imports
2. Use lazy loading for heavy dependencies
3. Increase the function timeout
4. Consider using `min_instances` to keep functions warm

## Conclusion

Firebase Cloud Functions with Python provides a powerful platform for building serverless backend logic. The combination of Python's rich ecosystem with Firebase's event-driven architecture enables rapid development of scalable applications.

The Firebase Emulator Suite is essential for productive development, allowing you to test functions locally with near-instant feedback. By following the patterns and practices outlined in this guide, you can build robust, maintainable Cloud Functions that scale with your application's needs.

For more information, refer to the official Firebase documentation at https://firebase.google.com/docs/functions and the Python SDK reference at https://firebase.google.com/docs/reference/functions/python.
