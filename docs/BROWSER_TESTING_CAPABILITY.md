# Browser Testing Capability

## Current State

### What I Can Do ✅
I have access to browser automation tools via MCP (Model Context Protocol) that allow me to:
- Navigate to URLs
- Take screenshots
- Capture accessibility snapshots
- Click elements
- Type text
- Fill forms
- Evaluate JavaScript
- Monitor network requests
- Take full-page screenshots

### What the System Can't Do Yet ❌
The system ("elyndra") doesn't currently have built-in browser automation capabilities to test its own frontend.

---

## Proposed Solution: Add Browser Testing Tool

### Option 1: Add Playwright Tool (Recommended)

Create a new tool that uses Playwright for browser automation:

**File**: `backend/agent/tools/browser_test.py`

```python
"""Browser automation and testing tool using Playwright."""

from typing import Any
from playwright.async_api import async_playwright, Page

async def test_frontend(
    url: str,
    test_steps: list[dict[str, Any]],
) -> dict[str, Any]:
    """
    Test frontend interface with automated browser.
    
    Args:
        url: URL to test
        test_steps: List of test actions (navigate, click, type, screenshot, etc.)
        
    Returns:
        Test results with screenshots and assertions
    """
    async with async_playwright() as p:
        browser = await p.chromium.launch()
        page = await browser.new_page()
        
        results = {
            "url": url,
            "steps": [],
            "screenshots": [],
            "errors": [],
        }
        
        try:
            # Navigate to URL
            await page.goto(url)
            await page.wait_for_load_state("networkidle")
            
            # Execute test steps
            for step in test_steps:
                step_result = await _execute_step(page, step)
                results["steps"].append(step_result)
                
                # Take screenshot for each step
                screenshot = await page.screenshot()
                results["screenshots"].append({
                    "step": len(results["steps"]),
                    "data": screenshot,
                })
                
        except Exception as e:
            results["errors"].append(str(e))
        finally:
            await browser.close()
            
        return results

async def _execute_step(page: Page, step: dict[str, Any]) -> dict[str, Any]:
    """Execute a single test step."""
    action = step.get("action")
    
    if action == "click":
        await page.click(step["selector"])
        return {"action": "click", "selector": step["selector"], "status": "success"}
    
    elif action == "type":
        await page.fill(step["selector"], step["text"])
        return {"action": "type", "status": "success"}
    
    elif action == "wait":
        await page.wait_for_selector(step["selector"], timeout=5000)
        return {"action": "wait", "status": "success"}
    
    elif action == "assert":
        element = await page.query_selector(step["selector"])
        text = await element.inner_text() if element else None
        expected = step.get("expected")
        passed = text == expected
        return {
            "action": "assert",
            "passed": passed,
            "expected": expected,
            "actual": text,
        }
    
    else:
        return {"action": action, "status": "unknown"}
```

**Register the tool** in `backend/agent/core.py`:

```python
from backend.agent.tools import browser_test

self.registry.register(
    Tool(
        name="test_frontend",
        description="Test frontend interface with automated browser (navigate, click, type, screenshot, assert)",
        handler=browser_test.test_frontend,
    )
)
```

---

### Option 2: Simple HTTP Testing

If Playwright is too heavy, create a simpler tool that tests API endpoints and validates responses:

**File**: `backend/agent/tools/api_test.py`

```python
"""API endpoint testing tool."""

import httpx
from typing import Any

async def test_endpoint(
    method: str,
    url: str,
    headers: dict[str, str] | None = None,
    body: dict[str, Any] | None = None,
) -> dict[str, Any]:
    """Test an API endpoint."""
    async with httpx.AsyncClient() as client:
        response = await client.request(method, url, headers=headers, json=body)
        return {
            "status": response.status_code,
            "headers": dict(response.headers),
            "body": response.text[:1000],  # Truncate
        }
```

---

### Option 3: Visual Regression Testing

Use a tool like `pytest-playwright` or `percy` for visual regression testing:

```python
"""Visual regression testing."""

async def compare_screenshot(url: str, baseline_path: str) -> dict[str, Any]:
    """Compare current screenshot with baseline."""
    # Implementation using Playwright
    pass
```

---

## Implementation Steps

1. **Install Dependencies**:
   ```bash
   pip install playwright
   playwright install chromium
   ```

2. **Create Tool File**:
   - Create `backend/agent/tools/browser_test.py`
   - Implement test functions

3. **Register Tool**:
   - Add to `backend/agent/core.py` tool registry
   - Add to tool schema in `backend/services/prompts.py`

4. **Add Tool Schema**:
   ```python
   {
       "name": "test_frontend",
       "description": "Test frontend with automated browser",
       "parameters": {
           "type": "object",
           "properties": {
               "url": {"type": "string"},
               "test_steps": {
                   "type": "array",
                   "items": {
                       "type": "object",
                       "properties": {
                           "action": {"type": "string"},
                           "selector": {"type": "string"},
                           "text": {"type": "string"},
                           "expected": {"type": "string"},
                       },
                   },
               },
           },
       },
   }
   ```

5. **Add Test Examples**:
   Create example test scenarios in `backend/tests/test_browser.py`

---

## Usage Example

Once implemented, the LLM could use it like:

```python
# User asks: "Test the frontend chat interface"
# LLM calls:
await test_frontend(
    url="http://localhost:3000",
    test_steps=[
        {"action": "navigate", "url": "http://localhost:3000"},
        {"action": "click", "selector": "button:has-text('Chat')"},
        {"action": "type", "selector": "input[placeholder*='message']", "text": "hello"},
        {"action": "click", "selector": "button:has-text('Send')"},
        {"action": "wait", "selector": ".message-response"},
        {"action": "assert", "selector": ".message-response", "expected": "hello"},
        {"action": "screenshot"},
    ],
)
```

---

## Benefits

1. **Self-Testing**: System can test its own frontend
2. **Regression Testing**: Catch UI regressions automatically
3. **Documentation**: Visual proof of functionality
4. **Continuous Validation**: Can run in CI/CD

---

## Current Capability

Right now, I can manually test the frontend using my MCP browser tools, but the system itself doesn't have this capability.

**Would you like me to implement this as a new tool?**

