# CLAUDE.md - AI Assistant Guide for Pieces OS Client SDK

**Last Updated:** 2025-11-17
**SDK Version:** 4.2.0
**Purpose:** Guide for AI assistants working with this codebase

---

## Table of Contents

1. [Codebase Overview](#codebase-overview)
2. [Architecture & Design Principles](#architecture--design-principles)
3. [Directory Structure](#directory-structure)
4. [Key Components](#key-components)
5. [Development Workflows](#development-workflows)
6. [Code Conventions](#code-conventions)
7. [Testing Guidelines](#testing-guidelines)
8. [Common Tasks](#common-tasks)
9. [Troubleshooting](#troubleshooting)
10. [Important Notes](#important-notes)

---

## Codebase Overview

### What This Repository Is

The **Pieces OS Client SDK for Python** is a comprehensive Python library that enables developers to build applications on top of Pieces OS, a locally-hosted AI-powered development assistant platform.

**Key Facts:**
- **Language:** Python 3.8+
- **Package Manager:** Poetry
- **Architecture:** Two-layer (Generated OpenAPI SDK + High-level Wrapper)
- **API Style:** REST + WebSocket
- **License:** MIT
- **Published on:** PyPI as `pieces_os_client`

### What This Repository Is NOT

- Not a standalone application (it's a library/SDK)
- Not the Pieces OS server itself (this is a client)
- Not end-user facing (it's for developers)
- Not auto-generated entirely (wrapper is hand-crafted)

---

## Architecture & Design Principles

### Two-Layer Architecture

```
┌─────────────────────────────────────────┐
│         User Application                │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│  LAYER 2: Wrapper Library (Recommended) │
│  - PiecesClient                         │
│  - Copilot, Context, LongTermMemory     │
│  - BasicAsset, BasicChat, etc.          │
│  - WebSocket handlers                   │
│  Location: src/pieces_os_client/wrapper/│
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│  LAYER 1: Generated OpenAPI Client      │
│  - 79 API modules                       │
│  - 597 Model classes                    │
│  - ApiClient, Configuration             │
│  Location: src/pieces_os_client/        │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│        Pieces OS Server                 │
│        (localhost:1000 or :5323)        │
└─────────────────────────────────────────┘
```

### Design Principles

1. **Dual Interface Philosophy**
   - **Wrapper (Layer 2):** High-level, user-friendly, recommended for most users
   - **Direct SDK (Layer 1):** Low-level, powerful, for advanced use cases
   - **Rule:** Never break the wrapper abstraction; keep layers separate

2. **Local-First**
   - Default to localhost connections
   - Auto-discovery of Pieces OS port
   - Privacy-focused design

3. **Type Safety**
   - Extensive use of Pydantic models (currently v1)
   - Type hints throughout
   - IDE-friendly autocomplete

4. **Streaming Support**
   - WebSocket-based real-time communication
   - Generator-based streaming APIs
   - Singleton WebSocket pattern to prevent duplicates

5. **Smart Defaults**
   - Sensible configuration defaults
   - Automatic cleanup (atexit handlers)
   - Auto-reconnection on failures

---

## Directory Structure

### Top-Level Layout

```
pieces-os-client-sdk-for-python/
├── .github/                    # GitHub configuration
│   ├── ISSUE_TEMPLATE/        # Bug reports, feature requests
│   └── workflows/             # CI/CD pipelines
│       └── release.yaml       # PyPI publishing automation
├── docs/                      # Auto-generated API docs (676 files)
├── src/pieces_os_client/      # Main package source
├── tests/                     # Test suite (10 modules)
├── pyproject.toml             # Poetry configuration
├── poetry.lock                # Dependency lock file
├── README.md                  # User documentation
├── LICENSE                    # MIT license
├── fixes.diff                 # Pending improvements (to be applied)
├── UPDATES.md                 # Repository status report
└── CLAUDE.md                  # This file
```

### Source Code Structure (`src/pieces_os_client/`)

```
src/pieces_os_client/
├── __init__.py                     # Package entry point
├── configuration.py                # Host/port configuration
├── api_client.py                   # Core REST client
├── exceptions.py                   # Exception classes
├── rest.py                         # HTTP request handling
│
├── api/                            # 79 API endpoint modules
│   ├── __init__.py
│   ├── asset_api.py               # Single asset operations
│   ├── assets_api.py              # Multi-asset operations
│   ├── conversation_api.py        # Chat management
│   ├── qgpt_api.py                # AI query processing
│   ├── search_api.py              # Search operations
│   ├── models_api.py              # LLM model management
│   └── ... (73 more API modules)
│
├── models/                         # 597 Pydantic model classes
│   ├── __init__.py
│   ├── asset.py                   # Asset schema
│   ├── conversation.py            # Conversation schema
│   ├── qgpt_question_input.py     # AI query schema
│   └── ... (593 more models)
│
└── wrapper/                        # High-level wrapper library
    ├── __init__.py                # Exports PiecesClient
    ├── client.py                  # Main PiecesClient class (370 lines)
    ├── copilot.py                 # Copilot interface (179 lines)
    ├── context.py                 # Context management (196 lines)
    ├── long_term_memory.py        # LTM features (177 lines)
    ├── installation.py            # Automated installer (237 lines)
    ├── version_compatibility.py   # Version checking (72 lines)
    │
    ├── basic_identifier/          # Entity wrapper classes (1,836 lines)
    │   ├── __init__.py
    │   ├── base.py               # Abstract base class
    │   ├── asset.py              # BasicAsset (408 lines)
    │   ├── chat.py               # BasicChat
    │   ├── message.py            # BasicMessage
    │   ├── user.py               # BasicUser
    │   ├── tag.py                # BasicTag
    │   ├── website.py            # BasicWebsite
    │   ├── annotation.py         # BasicAnnotation
    │   ├── anchor.py             # BasicAnchor
    │   └── range.py              # BasicRange
    │
    ├── streamed_identifiers/      # Snapshot/streaming classes
    │   ├── __init__.py
    │   ├── assets_snapshot.py    # Cached asset state
    │   ├── conversations_snapshot.py
    │   ├── anchors_snapshot.py
    │   └── ranges_snapshot.py
    │
    └── websockets/                # 9 WebSocket implementations
        ├── __init__.py
        ├── base_websocket.py     # Abstract base (178 lines)
        ├── ask_stream.py         # AI response streaming
        ├── assets_identifiers.py # Asset change notifications
        ├── conversation.py       # Chat updates
        ├── health.py             # Connection health
        ├── auth.py               # User authentication
        ├── ltm_vision.py         # LTM vision processor
        ├── anchors_identifiers.py
        └── ranges_identifiers.py
```

### Test Structure (`tests/`)

```
tests/
├── test_copilot.py                # Copilot functionality
├── test_basic_asset.py           # Asset operations (424 lines, very thorough)
├── test_basic_chat.py            # Chat management
├── test_basic_message.py         # Message handling
├── test_basic_user.py            # User operations
├── test_basic_tag.py             # Tag management
├── test_basic_annotation.py      # Annotations
├── test_basic_website.py         # Website entities
├── test_basic_context.py         # Context handling
└── test_version_compatibility.py # Version checking
```

---

## Key Components

### 1. PiecesClient (`wrapper/client.py`)

**Purpose:** Main entry point for the wrapper API

**Key Features:**
- Auto-discovers Pieces OS port (parallel scanning 39300-39334)
- Manages API connections and WebSocket lifecycle
- Provides high-level methods: `assets()`, `create_asset()`, `get_models()`
- Handles tracked application registration

**Usage Pattern:**
```python
from pieces_os_client.wrapper import PiecesClient

# Initialize (auto-discovers port)
client = PiecesClient()

# Use high-level methods
assets = client.assets()
new_id = client.create_asset(content="print('hello')")

# Always close when done
client.close()
```

**Important Methods:**
- `__init__(host=None, seeded_connector=None)` - Initialize client
- `assets()` → `AssetSnapshot` - Get all assets with caching
- `create_asset(content, metadata=None)` → `str` - Create new asset
- `get_models()` → List of models
- `close()` - Clean up connections

**Code Location:** `src/pieces_os_client/wrapper/client.py:1-370`

### 2. Copilot (`wrapper/copilot.py`)

**Purpose:** AI assistant interface for asking questions

**Key Features:**
- Streaming and blocking query modes
- Chat session management
- Context integration
- Model selection

**Usage Pattern:**
```python
# Streaming mode (recommended for UI)
for response in client.copilot.stream_question("What is OOP?"):
    if response.question:
        for answer in response.question.answers.iterable:
            print(answer.text, end="")

# Blocking mode (simpler)
response = client.copilot.question("Explain async/await")
```

**Important Methods:**
- `stream_question(question, conversation=None, regenerate=False)` - Stream AI response
- `question(question, conversation=None, regenerate=False)` - Blocking query
- `chats()` - Get all conversations
- `create_chat(name=None)` - New conversation

**Code Location:** `src/pieces_os_client/wrapper/copilot.py:1-179`

### 3. BasicAsset (`wrapper/basic_identifier/asset.py`)

**Purpose:** Wrapper for individual assets (code snippets)

**Key Features:**
- Full CRUD operations
- Multiple search modes (FTS, Neural Code Search, Fuzzy)
- Sharing via linkify
- OCR and classification
- Raw content access

**Usage Pattern:**
```python
# Get asset by ID
asset = client.get_asset(asset_id)

# Access properties
print(asset.name)
print(asset.raw_content)

# Update
asset.name = "New Name"

# Delete
asset.delete()

# Search
results = BasicAsset.search("function definition", mode="fts")
```

**Important Methods:**
- `raw_content` (property) - Get asset content as string
- `delete()` - Remove asset
- `search(query, mode="fts")` (classmethod) - Search assets
- `share()` - Create shareable link
- `ocr()` - Extract text from images
- `reclassify()` - Re-detect language/type

**Code Location:** `src/pieces_os_client/wrapper/basic_identifier/asset.py:1-408`

### 4. Context (`wrapper/context.py`)

**Purpose:** Manage copilot context for better AI responses

**Key Features:**
- Multiple context types (raw_assets, paths, assets, messages)
- Integration with Long-Term Memory
- Validation and callbacks

**Usage Pattern:**
```python
from pieces_os_client.wrapper import Context

context = Context()
context.assets.append(asset_id_1)
context.assets.append(asset_id_2)
context.paths = ["/path/to/file1.py", "/path/to/file2.py"]

# Use in copilot
response = client.copilot.question("Explain this code", context=context)
```

**Important Properties:**
- `raw_assets` - List of asset objects
- `paths` - List of file paths
- `assets` - List of asset IDs
- `messages` - List of message IDs

**Code Location:** `src/pieces_os_client/wrapper/context.py:1-196`

### 5. LongTermMemory (`wrapper/long_term_memory.py`)

**Purpose:** Control Long-Term Memory features

**Key Features:**
- Enable/pause/resume LTM
- Screen capture integration
- QR code pairing
- Chat-level controls

**Usage Pattern:**
```python
ltm = client.copilot.long_term_memory

# Enable LTM
ltm.enable()

# Pause LTM
ltm.pause()

# Resume LTM
ltm.resume()

# Get pairing QR code
qr_code = ltm.get_qrcode()
```

**Code Location:** `src/pieces_os_client/wrapper/long_term_memory.py:1-177`

### 6. WebSocket Base (`wrapper/websockets/base_websocket.py`)

**Purpose:** Abstract base for all WebSocket implementations

**Key Features:**
- Singleton pattern (one instance per type)
- Auto-reconnection on host changes
- Thread-safe operation
- Graceful cleanup

**Pattern for Extending:**
```python
from pieces_os_client.wrapper.websockets import BaseWebsocket

class MyCustomWebsocket(BaseWebsocket):
    def on_open(self, ws):
        # Called when connection opens
        pass

    def on_message(self, ws, message):
        # Called for each message
        parsed = json.loads(message)
        # Handle message

    def on_error(self, ws, error):
        # Called on error
        pass

    def on_close(self, ws, close_status_code, close_msg):
        # Called on close
        pass
```

**Code Location:** `src/pieces_os_client/wrapper/websockets/base_websocket.py:1-178`

### 7. ApiClient (`api_client.py`)

**Purpose:** Core REST API client (generated OpenAPI)

**Key Features:**
- Thread pool for concurrent requests
- Request/response serialization
- Header management
- Cookie handling

**Important:** Usually not used directly; wrapper uses it internally.

**Code Location:** `src/pieces_os_client/api_client.py`

### 8. Configuration (`configuration.py`)

**Purpose:** SDK configuration management

**Key Features:**
- Host URL configuration
- Platform-specific defaults
- SSL/TLS settings
- Authentication configuration

**Default Hosts:**
- macOS/Windows: `http://localhost:1000`
- Linux: `http://localhost:5323`

**Code Location:** `src/pieces_os_client/configuration.py`

---

## Development Workflows

### Setting Up Development Environment

```bash
# Clone the repository
git clone https://github.com/pieces-app/pieces-os-client-sdk-for-python.git
cd pieces-os-client-sdk-for-python

# Install Poetry (if not already installed)
curl -sSL https://install.python-poetry.org | python3 -

# Install dependencies
poetry install

# Activate virtual environment
poetry shell

# Run tests
poetry run pytest

# Run linter
poetry run flake8
```

### Making Changes

#### 1. For Wrapper Code (Recommended)

**Location:** `src/pieces_os_client/wrapper/`

**Guidelines:**
- Wrapper code is hand-written, not generated
- Follow existing patterns (see BasicAsset, BasicChat)
- Add comprehensive docstrings
- Include type hints
- Write unit tests in `tests/`
- Keep wrapper abstraction clean

**Example Change:**
```python
# src/pieces_os_client/wrapper/basic_identifier/asset.py

class BasicAsset(Basic):
    def new_feature(self, param: str) -> str:
        """
        Brief description of what this does.

        Args:
            param: Description of parameter

        Returns:
            Description of return value

        Raises:
            Exception: When this error occurs
        """
        # Implementation
        pass
```

#### 2. For Generated SDK Code

**Location:** `src/pieces_os_client/api/`, `src/pieces_os_client/models/`

**Important:** This code is auto-generated from OpenAPI spec

**Do NOT:**
- Manually edit generated files (changes will be overwritten)
- Add custom logic to API or model files

**Instead:**
- Propose changes to the OpenAPI spec upstream
- Use wrapper classes to add custom behavior

#### 3. For Tests

**Location:** `tests/`

**Guidelines:**
- Use pytest framework
- Mock external dependencies (no live server required)
- Test edge cases and error conditions
- Follow existing test patterns
- Aim for high coverage

**Test Template:**
```python
import unittest
from unittest.mock import MagicMock, patch
from pieces_os_client.wrapper import PiecesClient

class TestNewFeature(unittest.TestCase):
    def setUp(self):
        """Set up test fixtures."""
        self.mock_client = MagicMock(spec=PiecesClient)
        # Setup mocks

    def test_feature_success(self):
        """Test successful operation."""
        # Arrange
        expected = "expected_value"

        # Act
        result = self.mock_client.new_feature()

        # Assert
        self.assertEqual(result, expected)

    def test_feature_error(self):
        """Test error handling."""
        # Test error conditions
        pass

    def tearDown(self):
        """Clean up after tests."""
        pass
```

### Running Tests

```bash
# Run all tests
poetry run pytest

# Run specific test file
poetry run pytest tests/test_basic_asset.py

# Run with coverage
poetry run pytest --cov=src/pieces_os_client

# Run with verbose output
poetry run pytest -v

# Run specific test
poetry run pytest tests/test_basic_asset.py::TestBasicAsset::test_search
```

### Code Quality Checks

```bash
# Linting
poetry run flake8 src/pieces_os_client/wrapper/

# Type checking (if mypy is added)
poetry run mypy src/pieces_os_client/wrapper/

# Format checking (if black is added)
poetry run black --check src/pieces_os_client/wrapper/
```

### Building Package

```bash
# Build wheel and source distribution
poetry build

# Output: dist/pieces_os_client-4.2.0-py3-none-any.whl
#         dist/pieces_os_client-4.2.0.tar.gz
```

### Publishing (Automated via CI)

**Automatic on tag push:**
```bash
# Create and push tag
git tag v4.2.1
git push origin v4.2.1

# CI will automatically:
# 1. Run tests
# 2. Update version in pyproject.toml
# 3. Build package
# 4. Publish to PyPI
# 5. Create GitHub release
```

**Manual publishing (if needed):**
```bash
# Configure PyPI token
poetry config pypi-token.pypi YOUR_TOKEN

# Publish
poetry publish --build
```

---

## Code Conventions

### Python Style

- **Style Guide:** PEP 8
- **Line Length:** 120 characters (flexible)
- **Indentation:** 4 spaces
- **Quotes:** Double quotes preferred for strings
- **Imports:** Group by standard library, third-party, local

### Naming Conventions

```python
# Classes: PascalCase
class PiecesClient:
    pass

# Functions/Methods: snake_case
def create_asset():
    pass

# Constants: UPPER_SNAKE_CASE
DEFAULT_HOST = "http://localhost:1000"

# Private methods: _leading_underscore
def _internal_method():
    pass

# Variables: snake_case
asset_id = "..."
```

### Type Hints

**Always use type hints for:**
- Function parameters
- Return types
- Class attributes

```python
from typing import Optional, List, Dict

def create_asset(
    content: str,
    metadata: Optional[FragmentMetadata] = None
) -> str:
    """Create a new asset."""
    pass

class PiecesClient:
    _instance: Optional['PiecesClient'] = None
    _assets: Dict[str, Asset] = {}
```

### Docstring Format

**Use Google-style docstrings:**

```python
def method_name(param1: str, param2: int) -> bool:
    """
    Brief description of what the method does.

    More detailed explanation if needed. Can span multiple
    lines and include usage examples.

    Args:
        param1: Description of first parameter
        param2: Description of second parameter

    Returns:
        Description of return value

    Raises:
        ValueError: When param1 is empty
        ConnectionError: When server is unreachable

    Example:
        >>> result = method_name("test", 42)
        >>> print(result)
        True
    """
    pass
```

### Import Organization

```python
# Standard library imports
import os
import sys
from typing import Optional, List

# Third-party imports
import websocket
from pydantic import BaseModel

# Local imports
from pieces_os_client import ApiClient
from pieces_os_client.wrapper import PiecesClient
from pieces_os_client.models.asset import Asset
```

### Error Handling

```python
# Prefer specific exceptions
try:
    asset = client.get_asset(asset_id)
except ValueError as e:
    print(f"Invalid asset ID: {e}")
except ConnectionError as e:
    print(f"Cannot connect to server: {e}")
except Exception as e:
    print(f"Unexpected error: {e}")
    raise

# Provide helpful error messages
if not asset_id:
    raise ValueError("asset_id cannot be empty")

# Clean up resources
try:
    client = PiecesClient()
    # Use client
finally:
    client.close()
```

### Comments

```python
# Use comments sparingly; prefer self-documenting code
# Good: Explain WHY, not WHAT
# Calculate SHA-256 hash for content deduplication
hash_value = hashlib.sha256(content.encode()).hexdigest()

# Bad: Stating the obvious
# Loop through assets
for asset in assets:
    pass

# Good: Complex logic explanation
# Port scanning uses parallel threads to reduce discovery time
# from ~35 seconds (sequential) to ~2 seconds (parallel)
with ThreadPoolExecutor(max_workers=10) as executor:
    futures = [executor.submit(check_port, port) for port in range(39300, 39335)]
```

---

## Testing Guidelines

### Test Structure

```python
import unittest
from unittest.mock import MagicMock, patch, call

class TestComponentName(unittest.TestCase):
    """Test suite for ComponentName."""

    def setUp(self):
        """Set up test fixtures before each test."""
        self.component = ComponentName()

    def test_successful_operation(self):
        """Test that operation succeeds under normal conditions."""
        # Arrange, Act, Assert pattern
        pass

    def test_error_handling(self):
        """Test that errors are handled gracefully."""
        pass

    def tearDown(self):
        """Clean up after each test."""
        pass
```

### Mocking Patterns

```python
# Mock API client
with patch('pieces_os_client.wrapper.client.PiecesClient.pieces_client') as mock_client:
    mock_client.asset_api.asset_snapshot.return_value = mock_asset
    result = function_under_test()

# Mock WebSocket
mock_ws = MagicMock()
with patch('websocket.WebSocketApp', return_value=mock_ws):
    # Test WebSocket interaction
    pass

# Mock configuration
with patch('pieces_os_client.wrapper.client.Configuration') as mock_config:
    mock_config.return_value.host = "http://localhost:1000"
    # Test
```

### Test Coverage Goals

- **Minimum:** 80% coverage for wrapper code
- **Target:** 90%+ coverage for critical paths
- **Focus Areas:**
  - Error handling
  - Edge cases
  - Public API methods
  - Integration points

### What to Test

✅ **Do Test:**
- Public API methods
- Error conditions
- Edge cases (empty inputs, None values)
- Integration between components
- WebSocket lifecycle

❌ **Don't Test:**
- Generated SDK code (assumed correct)
- Third-party library internals
- Trivial getters/setters
- Private methods in isolation

---

## Common Tasks

### Task 1: Adding a New Wrapper Class

**Scenario:** Add a new `BasicWorkspace` wrapper for workspace entities

**Steps:**

1. **Create the wrapper class:**
```python
# src/pieces_os_client/wrapper/basic_identifier/workspace.py

from pieces_os_client.wrapper.basic_identifier.base import Basic
from pieces_os_client.models.workspace import Workspace
from typing import Optional

class BasicWorkspace(Basic):
    """
    Wrapper for Workspace entity.

    Provides high-level interface for workspace operations.
    """

    def __init__(self, workspace: Workspace):
        """
        Initialize BasicWorkspace.

        Args:
            workspace: The underlying Workspace model
        """
        super().__init__(workspace)
        self.workspace = workspace

    @property
    def name(self) -> str:
        """Get workspace name."""
        return self.workspace.name

    @name.setter
    def name(self, value: str):
        """Set workspace name."""
        from pieces_os_client import WorkspaceApi
        # Implementation
        pass

    def delete(self) -> None:
        """Delete this workspace."""
        # Implementation
        pass
```

2. **Add to `__init__.py`:**
```python
# src/pieces_os_client/wrapper/basic_identifier/__init__.py

from pieces_os_client.wrapper.basic_identifier.workspace import BasicWorkspace

__all__ = ['BasicWorkspace', ...]
```

3. **Create tests:**
```python
# tests/test_basic_workspace.py

import unittest
from unittest.mock import MagicMock
from pieces_os_client.wrapper.basic_identifier import BasicWorkspace

class TestBasicWorkspace(unittest.TestCase):
    def test_name_property(self):
        # Test implementation
        pass
```

4. **Update documentation:**
- Add examples to README if needed
- Update CLAUDE.md with new component

### Task 2: Adding a New Copilot Feature

**Scenario:** Add a `summarize_code()` method to Copilot

**Steps:**

1. **Add method to Copilot class:**
```python
# src/pieces_os_client/wrapper/copilot.py

class Copilot:
    def summarize_code(
        self,
        code: str,
        language: Optional[str] = None,
        conversation: Optional[str] = None
    ) -> str:
        """
        Summarize the provided code.

        Args:
            code: The code to summarize
            language: Optional programming language
            conversation: Optional conversation ID for context

        Returns:
            Summary of the code

        Example:
            >>> summary = copilot.summarize_code("def hello(): print('hi')")
            >>> print(summary)
            'A simple function that prints a greeting'
        """
        question = f"Summarize this code:\n\n```{language or ''}\n{code}\n```"
        response = self.question(question, conversation=conversation)
        # Extract and return summary
        return response
```

2. **Write tests:**
```python
# tests/test_copilot.py

def test_summarize_code(self):
    mock_response = "Function that prints greeting"
    self.mock_copilot.question.return_value = mock_response

    result = self.mock_copilot.summarize_code("def hello(): pass")

    self.assertEqual(result, mock_response)
```

3. **Update documentation in README**

### Task 3: Fixing a Bug

**Scenario:** Fix a bug in asset search

**Steps:**

1. **Reproduce the bug with a test:**
```python
# tests/test_basic_asset.py

def test_search_empty_query_bug(self):
    """Test that empty query is handled gracefully."""
    with self.assertRaises(ValueError):
        BasicAsset.search("")  # Should raise ValueError
```

2. **Fix the code:**
```python
# src/pieces_os_client/wrapper/basic_identifier/asset.py

@classmethod
def search(cls, query: str, mode: str = "fts") -> List['BasicAsset']:
    """Search for assets."""
    if not query or not query.strip():
        raise ValueError("Search query cannot be empty")
    # Rest of implementation
```

3. **Verify test passes:**
```bash
poetry run pytest tests/test_basic_asset.py::TestBasicAsset::test_search_empty_query_bug
```

4. **Commit with descriptive message:**
```bash
git add tests/test_basic_asset.py src/pieces_os_client/wrapper/basic_identifier/asset.py
git commit -m "fix: handle empty search queries gracefully

- Add validation for empty/whitespace-only queries
- Raise ValueError with helpful message
- Add test case for empty query bug

Fixes #123"
```

### Task 4: Adding Integration Test

**Scenario:** Add test that requires live Pieces OS server

**Steps:**

1. **Create integration test file:**
```python
# tests/integration/test_live_server.py

import pytest
import os
from pieces_os_client.wrapper import PiecesClient

# Skip if PIECES_INTEGRATION_TESTS not set
pytestmark = pytest.mark.skipif(
    os.getenv('PIECES_INTEGRATION_TESTS') != '1',
    reason="Integration tests disabled"
)

class TestLiveServer:
    @classmethod
    def setup_class(cls):
        """Connect to live server."""
        cls.client = PiecesClient()

    def test_create_and_delete_asset(self):
        """Test asset lifecycle with live server."""
        # Create
        asset_id = self.client.create_asset("test content")
        assert asset_id

        # Verify exists
        asset = self.client.get_asset(asset_id)
        assert asset.raw_content == "test content"

        # Delete
        asset.delete()

        # Verify deleted
        with pytest.raises(Exception):
            self.client.get_asset(asset_id)

    @classmethod
    def teardown_class(cls):
        """Cleanup."""
        cls.client.close()
```

2. **Run integration tests:**
```bash
# Enable integration tests
export PIECES_INTEGRATION_TESTS=1

# Run only integration tests
poetry run pytest tests/integration/

# Run all tests including integration
poetry run pytest
```

### Task 5: Updating Documentation

**Scenario:** Update README with new feature

**Steps:**

1. **Add example to README:**
```markdown
### Summarize Code with Copilot

You can ask Copilot to summarize code snippets:

​```python
from pieces_os_client.wrapper import PiecesClient

client = PiecesClient()

code = """
def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n-1) + fibonacci(n-2)
"""

summary = client.copilot.summarize_code(code, language="python")
print(summary)

client.close()
​```
```

2. **Update CLAUDE.md if needed**

3. **Commit:**
```bash
git add README.md CLAUDE.md
git commit -m "docs: add code summarization example"
```

---

## Troubleshooting

### Common Issues for AI Assistants

#### Issue 1: "Cannot connect to Pieces OS"

**Symptoms:**
- Connection errors
- Timeout errors
- Port discovery fails

**Solutions:**
1. Verify Pieces OS is running
2. Check correct port (1000 for macOS/Windows, 5323 for Linux)
3. Try explicit host: `PiecesClient(host="http://localhost:1000")`
4. Check firewall settings

**Code to diagnose:**
```python
from pieces_os_client import WellKnownApi, ApiClient, Configuration

config = Configuration(host="http://localhost:1000")
api_client = ApiClient(config)
well_known = WellKnownApi(api_client)

try:
    health = well_known.get_well_known_health()
    print(f"Server health: {health}")  # Should print "ok"
except Exception as e:
    print(f"Connection failed: {e}")
```

#### Issue 2: "Generated code doesn't match SDK"

**Symptoms:**
- Import errors
- Missing attributes
- Type mismatches

**Solutions:**
1. Check SDK version vs Pieces OS version
2. Use `VersionChecker` to verify compatibility
3. Update SDK: `pip install --upgrade pieces_os_client`

**Code to check version:**
```python
from pieces_os_client.wrapper.version_compatibility import VersionChecker

checker = VersionChecker()
is_compatible = checker.check_compatibility()
print(f"Compatible: {is_compatible}")
```

#### Issue 3: "WebSocket connection keeps dropping"

**Symptoms:**
- WebSocket disconnects
- Streaming stops mid-response
- Connection reset errors

**Solutions:**
1. Check network stability
2. Verify Pieces OS is running
3. WebSockets auto-reconnect; wait for reconnection
4. Check logs for error details

**Debug WebSocket:**
```python
import logging

# Enable WebSocket debug logging
logging.basicConfig(level=logging.DEBUG)
websocket.enableTrace(True)

# Use WebSocket
# Will print detailed connection info
```

#### Issue 4: "Tests fail with import errors"

**Symptoms:**
- `ModuleNotFoundError`
- Import errors in tests

**Solutions:**
1. Install in editable mode: `poetry install`
2. Activate venv: `poetry shell`
3. Check PYTHONPATH
4. Run from project root

#### Issue 5: "Pydantic validation errors"

**Symptoms:**
- `ValidationError` when creating models
- Type mismatch errors

**Solutions:**
1. Check Pydantic v1 syntax (not v2)
2. Verify required fields are provided
3. Check field types match schema
4. Use `.dict()` not `.model_dump()` (Pydantic v1)

**Example:**
```python
from pieces_os_client.models.asset import Asset

# Correct (Pydantic v1)
asset_dict = asset.dict()

# Incorrect (Pydantic v2 - not supported)
# asset_dict = asset.model_dump()
```

### Debugging Tips

```python
# Enable verbose logging
import logging
logging.basicConfig(level=logging.DEBUG)

# Inspect API responses
from pieces_os_client import ApiClient
api_client.rest_client.pool_manager.connection_pool_kw['assert_hostname'] = False
# Can help debug SSL issues

# Print model as JSON
from pieces_os_client.models.asset import Asset
asset = Asset(...)
print(asset.to_json())

# Check WebSocket status
from pieces_os_client.wrapper.websockets import HealthWS
health_ws = HealthWS()
# Monitor health messages
```

---

## Important Notes

### Critical Rules for AI Assistants

1. **Never Break Layer Separation**
   - Wrapper code should only use SDK code, never bypass it
   - Don't add business logic to generated SDK files
   - Keep abstractions clean

2. **Always Write Tests**
   - Every new feature needs tests
   - Every bug fix needs a regression test
   - Maintain high coverage standards

3. **Respect Auto-Generated Code**
   - Don't manually edit files in `api/` or `models/`
   - Changes to generated code will be overwritten
   - Propose upstream OpenAPI spec changes instead

4. **Follow Type Hints**
   - All public APIs must have type hints
   - Use `Optional[]` for nullable values
   - Import from `typing` for Python 3.8 compatibility

5. **Clean Up Resources**
   - Always call `client.close()`
   - Use context managers when possible
   - WebSockets auto-cleanup, but be aware of lifecycle

6. **Handle Errors Gracefully**
   - Catch specific exceptions
   - Provide helpful error messages
   - Don't swallow exceptions silently

7. **Document Everything**
   - All public methods need docstrings
   - Complex logic needs comments
   - Update README for user-facing changes

### Known Limitations

1. **Pydantic v1 Only**
   - Locked to Pydantic `<2`
   - Migration to v2 is pending
   - Use v1 API (`.dict()` not `.model_dump()`)

2. **Python 3.8+ Only**
   - No Python 2 support
   - Some legacy code references Python 2 (ignore)

3. **No Async Support**
   - All operations are synchronous
   - Threading used internally for parallelism
   - No asyncio/aiohttp

4. **Local Server Required**
   - SDK requires Pieces OS running
   - No cloud-only mode
   - Port discovery may fail in unusual network setups

### Performance Considerations

1. **Asset Caching**
   - `AssetSnapshot` caches all assets
   - Automatic WebSocket updates keep cache fresh
   - Manual refresh: call `.assets()` again

2. **WebSocket Singletons**
   - Only one instance per WebSocket type
   - Prevents duplicate connections
   - Shared across instances

3. **Thread Pool**
   - ApiClient uses thread pool for requests
   - Configurable pool size
   - Default sufficient for most use cases

4. **Port Discovery**
   - Parallel scanning reduces time from ~35s to ~2s
   - Only happens on initialization
   - Cache result if creating multiple clients

### Security Notes

1. **Local-First**
   - Default to localhost
   - No external network calls by default
   - User data stays on device

2. **No Built-in Auth**
   - SDK assumes local trusted environment
   - Authentication handled by Pieces OS
   - Don't expose client directly to internet

3. **No Secret Management**
   - No API keys or tokens in SDK
   - Configuration is local
   - Don't commit credentials

### Getting Help

**For AI Assistants:**
1. Check this CLAUDE.md first
2. Review UPDATES.md for current status
3. Check existing code patterns in wrapper/
4. Review tests for usage examples

**For Humans:**
1. [Official Documentation](https://docs.pieces.app/build)
2. [GitHub Issues](https://github.com/pieces-app/pieces-os-client-sdk-for-python/issues)
3. [Discord Community](https://discord.gg/getpieces)
4. [API Reference](https://docs.pieces.app/build/reference/python/)

---

## Changelog & Version History

See `UPDATES.md` for detailed status and recent changes.

**Current Version:** 4.2.0
- Added installation automation
- Fixed CI/CD issues
- Context system improvements
- Long-term memory vision integration

**Previous Versions:**
- Check git tags for historical versions
- No formal CHANGELOG.md yet (planned)

---

## Contributing

### Quick Contribution Guide

1. **Fork & Clone**
   ```bash
   git clone https://github.com/YOUR_USERNAME/pieces-os-client-sdk-for-python.git
   ```

2. **Create Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make Changes**
   - Follow code conventions
   - Write tests
   - Update documentation

4. **Test**
   ```bash
   poetry run pytest
   poetry run flake8
   ```

5. **Commit**
   ```bash
   git commit -m "feat: add new feature"
   ```

6. **Push & PR**
   ```bash
   git push origin feature/your-feature-name
   # Create PR on GitHub
   ```

### Commit Message Format

```
type(scope): subject

body

footer
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `test`: Tests
- `refactor`: Code refactoring
- `chore`: Maintenance

**Examples:**
```
feat(copilot): add code summarization method

Add summarize_code() method to Copilot class for
generating code summaries using AI.

Closes #123
```

---

**Last Updated:** 2025-11-17
**Maintained By:** Pieces Team
**For Questions:** See [Getting Help](#getting-help)
