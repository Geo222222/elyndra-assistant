# Week 1 Quick Wins: Immediate Impact Features

**Goal**: Implement 5 high-impact features in 5 days that dramatically improve UX

---

## 🎯 Day 1: @-Mentions System

### What It Does
Allow users to reference files, symbols, and memory in chat:
- `@file:auth.py` - Include entire file
- `@symbol:UserClass` - Include class definition
- `@memory:jwt-pattern` - Include memory item

### Implementation

**1. Create mention parser** (`backend/services/mentions.py`):
```python
"""@-mention parsing and resolution."""

import re
from dataclasses import dataclass
from pathlib import Path
from typing import Any

from backend.agent.tools.fs_reader import read_file_with_retry
from backend.services.code_graph import get_code_graph_builder
from backend.services.logging import get_logger

logger = get_logger(__name__)


@dataclass
class Mention:
    """Parsed mention."""
    type: str  # "file" | "symbol" | "memory" | "docs" | "web"
    value: str
    raw: str


@dataclass
class ResolvedContext:
    """Resolved mention context."""
    files: dict[str, str] = None  # path -> content
    symbols: dict[str, str] = None  # name -> definition
    memory: dict[str, str] = None  # key -> content
    
    def __post_init__(self):
        self.files = self.files or {}
        self.symbols = self.symbols or {}
        self.memory = self.memory or {}
    
    def to_prompt_context(self) -> str:
        """Convert to LLM prompt context."""
        parts = []
        
        if self.files:
            parts.append("## Referenced Files\n")
            for path, content in self.files.items():
                parts.append(f"### {path}\n```\n{content}\n```\n")
        
        if self.symbols:
            parts.append("## Referenced Symbols\n")
            for name, definition in self.symbols.items():
                parts.append(f"### {name}\n```\n{definition}\n```\n")
        
        if self.memory:
            parts.append("## Referenced Memory\n")
            for key, content in self.memory.items():
                parts.append(f"- **{key}**: {content}\n")
        
        return "\n".join(parts)


class MentionResolver:
    """Resolve @-mentions to context."""
    
    MENTION_PATTERN = re.compile(r'@(\w+):([^\s]+)')
    
    def parse_mentions(self, text: str) -> list[Mention]:
        """Parse all @-mentions from text."""
        mentions = []
        for match in self.MENTION_PATTERN.finditer(text):
            mention_type = match.group(1)
            value = match.group(2)
            mentions.append(Mention(
                type=mention_type,
                value=value,
                raw=match.group(0),
            ))
        return mentions
    
    async def resolve(
        self,
        text: str,
        project_root: str | None = None,
    ) -> ResolvedContext:
        """Parse and resolve all @-mentions."""
        mentions = self.parse_mentions(text)
        context = ResolvedContext()
        
        for mention in mentions:
            try:
                if mention.type == "file":
                    await self._resolve_file(mention, context, project_root)
                elif mention.type == "symbol":
                    await self._resolve_symbol(mention, context, project_root)
                elif mention.type == "memory":
                    await self._resolve_memory(mention, context)
            except Exception as e:
                logger.warning(f"Failed to resolve {mention.raw}: {e}")
        
        return context
    
    async def _resolve_file(
        self,
        mention: Mention,
        context: ResolvedContext,
        project_root: str | None,
    ) -> None:
        """Resolve file mention."""
        if not project_root:
            return
        
        file_path = Path(project_root) / mention.value
        if file_path.exists():
            content = file_path.read_text(encoding='utf-8')
            context.files[mention.value] = content
    
    async def _resolve_symbol(
        self,
        mention: Mention,
        context: ResolvedContext,
        project_root: str | None,
    ) -> None:
        """Resolve symbol mention."""
        if not project_root:
            return
        
        # Query code graph for symbol
        try:
            builder = get_code_graph_builder()
            result = builder.query_symbol(project_root, mention.value)
            
            if result.get("definitions"):
                # Get first definition
                definition = result["definitions"][0]
                file_path = Path(definition["file_path"])
                
                # Read the symbol's definition
                if file_path.exists():
                    content = file_path.read_text(encoding='utf-8')
                    lines = content.splitlines()
                    
                    start = definition["line"] - 1
                    # Read ~20 lines or until next symbol
                    end = min(start + 20, len(lines))
                    
                    symbol_def = "\n".join(lines[start:end])
                    context.symbols[mention.value] = symbol_def
        except Exception as e:
            logger.warning(f"Symbol resolution failed: {e}")
    
    async def _resolve_memory(
        self,
        mention: Mention,
        context: ResolvedContext,
    ) -> None:
        """Resolve memory mention."""
        # Query memory store
        from backend.db.session import get_db_manager
        from backend.db.models import Memory
        
        db = get_db_manager().get_session()
        try:
            memory = db.query(Memory).filter(
                Memory.tags.contains([mention.value])
            ).first()
            
            if memory:
                content = memory.content
                if isinstance(content, dict):
                    content = content.get("text", str(content))
                context.memory[mention.value] = content
        finally:
            db.close()


# Global resolver
_resolver: MentionResolver | None = None


def get_mention_resolver() -> MentionResolver:
    """Get or create global mention resolver."""
    global _resolver
    if _resolver is None:
        _resolver = MentionResolver()
    return _resolver
```

**2. Integrate into chat** (`backend/api/routes_chat.py`):
```python
# Add to chat endpoint
from backend.services.mentions import get_mention_resolver

@router.post("/chat")
async def chat(request: ChatRequest) -> JSONResponse:
    # ... existing code ...
    
    # Resolve @-mentions
    resolver = get_mention_resolver()
    mention_context = await resolver.resolve(
        request.message,
        request.context.project_root,
    )
    
    # Add to prompt
    if mention_context.files or mention_context.symbols or mention_context.memory:
        enhanced_message = f"{request.message}\n\n{mention_context.to_prompt_context()}"
    else:
        enhanced_message = request.message
    
    # Continue with LLM...
```

**3. Add UI autocomplete** (`frontend/app.js`):
```javascript
// Add to chat input
setupMentionAutocomplete() {
    const input = document.getElementById('chatInput');
    
    input.addEventListener('input', (e) => {
        const value = e.target.value;
        const cursorPos = e.target.selectionStart;
        
        // Check if typing @-mention
        const beforeCursor = value.substring(0, cursorPos);
        const match = beforeCursor.match(/@(\w+):([^\s]*)$/);
        
        if (match) {
            const type = match[1];
            const query = match[2];
            this.showMentionSuggestions(type, query);
        } else {
            this.hideMentionSuggestions();
        }
    });
}

async showMentionSuggestions(type, query) {
    let suggestions = [];
    
    if (type === 'file') {
        // Fetch file list
        suggestions = await this.getFileList(query);
    } else if (type === 'symbol') {
        // Fetch symbols
        suggestions = await this.getSymbols(query);
    } else if (type === 'memory') {
        // Fetch memory keys
        suggestions = await this.getMemoryKeys(query);
    }
    
    // Show dropdown
    this.renderSuggestions(suggestions);
}
```

**Acceptance**: User can type `@file:auth.py` and it includes the file in context

---

## 🎯 Day 2: Confidence Indicators

### What It Does
Show AI confidence level for every suggestion with reasoning

### Implementation

**1. Add confidence to LLM responses** (`backend/services/llm.py`):
```python
# Modify LLMProvider.complete()
async def complete(
    self,
    messages: list[dict[str, str]],
    tools: list[dict[str, Any]] | None = None,
    temperature: float = 0.7,
) -> LLMResponse:
    # ... existing code ...
    
    # Add confidence calculation
    confidence = self._calculate_confidence(response, context)
    
    return LLMResponse(
        content=response.content,
        confidence=confidence,
        reasoning=self._generate_reasoning(response, context),
        sources=self._extract_sources(context),
    )

def _calculate_confidence(self, response, context) -> float:
    """Calculate confidence score."""
    score = 0.5  # Base confidence
    
    # Boost if using code graph
    if context.get("code_graph_used"):
        score += 0.2
    
    # Boost if using memory
    if context.get("memory_used"):
        score += 0.1
    
    # Boost if similar patterns found
    if context.get("similar_patterns", 0) > 5:
        score += 0.15
    
    # Lower if uncertain language
    if any(word in response.content.lower() for word in ["maybe", "might", "possibly"]):
        score -= 0.1
    
    return min(1.0, max(0.0, score))
```

**2. Add UI display** (`frontend/app.js`):
```javascript
displaySuggestion(suggestion) {
    const confidence = suggestion.confidence || 0.5;
    const confidencePercent = Math.round(confidence * 100);
    const confidenceClass = this.getConfidenceClass(confidence);
    
    const html = `
        <div class="suggestion ${confidenceClass}">
            <div class="confidence-indicator">
                <div class="confidence-bar" style="width: ${confidencePercent}%"></div>
                <span class="confidence-label">${confidencePercent}% confident</span>
            </div>
            <div class="suggestion-content">${suggestion.content}</div>
            <div class="suggestion-actions">
                <button class="btn-secondary" onclick="app.showReasoning('${suggestion.id}')">
                    Why this confidence?
                </button>
                <button class="btn-primary">Apply</button>
            </div>
        </div>
    `;
    
    return html;
}

getConfidenceClass(confidence) {
    if (confidence >= 0.8) return 'confidence-high';
    if (confidence >= 0.5) return 'confidence-medium';
    return 'confidence-low';
}
```

**3. Add CSS** (`frontend/styles.css`):
```css
.confidence-indicator {
    margin-bottom: 12px;
}

.confidence-bar {
    height: 4px;
    background: linear-gradient(90deg, #e74c3c 0%, #f39c12 50%, #2ecc71 100%);
    border-radius: 2px;
    transition: width 0.3s ease;
}

.confidence-label {
    font-size: 12px;
    color: #888;
    margin-left: 8px;
}

.confidence-high {
    border-left: 4px solid #2ecc71;
}

.confidence-medium {
    border-left: 4px solid #f39c12;
}

.confidence-low {
    border-left: 4px solid #e74c3c;
}
```

**Acceptance**: Every suggestion shows confidence % with visual indicator

---

## 🎯 Day 3: Quick Edit Endpoint

### What It Does
Cmd+K style quick inline edits without full chat

### Implementation

**1. Add quick edit endpoint** (`backend/api/routes_quick.py`):
```python
"""Quick edit API routes."""

from fastapi import APIRouter
from fastapi.responses import JSONResponse

from backend.services.llm import get_llm_provider
from backend.services.logging import get_logger

logger = get_logger(__name__)

router = APIRouter(prefix="/quick", tags=["quick"])


@router.post("/edit")
async def quick_edit(request: dict) -> JSONResponse:
    """Quick inline edit."""
    code = request.get("code", "")
    instruction = request.get("instruction", "")
    language = request.get("language", "python")
    
    if not code or not instruction:
        return JSONResponse(
            status_code=400,
            content={"error": "code and instruction required"},
        )
    
    # Build prompt
    prompt = f"""Edit the following {language} code according to the instruction.
Return ONLY the edited code, no explanations.

Instruction: {instruction}

Code:
```{language}
{code}
```

Edited code:"""
    
    # Get LLM response
    provider = get_llm_provider()
    response = await provider.complete(
        messages=[{"role": "user", "content": prompt}],
        temperature=0.3,
    )
    
    # Extract code
    edited_code = response.content.strip()
    if edited_code.startswith("```"):
        # Remove code fences
        lines = edited_code.split("\n")
        edited_code = "\n".join(lines[1:-1])
    
    return JSONResponse(content={
        "edited_code": edited_code,
        "confidence": response.confidence,
        "source": "llm",
    })


@router.post("/explain")
async def quick_explain(request: dict) -> JSONResponse:
    """Explain code selection."""
    code = request.get("code", "")
    language = request.get("language", "python")
    
    prompt = f"""Explain this {language} code in simple terms:

```{language}
{code}
```

Explanation:"""
    
    provider = get_llm_provider()
    response = await provider.complete(
        messages=[{"role": "user", "content": prompt}],
        temperature=0.5,
    )
    
    return JSONResponse(content={
        "explanation": response.content,
        "confidence": response.confidence,
        "source": "llm",
    })


@router.post("/test")
async def quick_test(request: dict) -> JSONResponse:
    """Generate tests for code."""
    code = request.get("code", "")
    language = request.get("language", "python")
    
    prompt = f"""Generate unit tests for this {language} code:

```{language}
{code}
```

Tests:"""
    
    provider = get_llm_provider()
    response = await provider.complete(
        messages=[{"role": "user", "content": prompt}],
        temperature=0.4,
    )
    
    return JSONResponse(content={
        "tests": response.content,
        "confidence": response.confidence,
        "source": "llm",
    })
```

**2. Register router** (`backend/app.py`):
```python
from backend.api import routes_quick

app.include_router(routes_quick.router)
```

**3. Add keyboard shortcuts** (`frontend/app.js`):
```javascript
setupKeyboardShortcuts() {
    document.addEventListener('keydown', (e) => {
        // Ctrl+K or Cmd+K
        if ((e.ctrlKey || e.metaKey) && e.key === 'k') {
            e.preventDefault();
            this.showQuickEdit();
        }
        
        // Ctrl+L or Cmd+L
        if ((e.ctrlKey || e.metaKey) && e.key === 'l') {
            e.preventDefault();
            this.showQuickExplain();
        }
    });
}

async showQuickEdit() {
    const instruction = prompt('What would you like to do?');
    if (!instruction) return;
    
    const code = this.getSelectedCode();
    if (!code) {
        alert('Please select some code first');
        return;
    }
    
    const response = await fetch('/quick/edit', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
            code,
            instruction,
            language: 'python',
        }),
    });
    
    const result = await response.json();
    this.showQuickEditResult(result);
}
```

**Acceptance**: User can press Ctrl+K to quick-edit selected code

---

## 🎯 Day 4: Pause/Stop Controls

### What It Does
Allow users to pause, stop, or skip agent actions

### Implementation

**1. Add control state** (`backend/services/execution_control.py`):
```python
"""Execution control for agent actions."""

from enum import Enum
from typing import Any


class ExecutionState(str, Enum):
    """Execution state."""
    RUNNING = "running"
    PAUSED = "paused"
    STOPPED = "stopped"
    COMPLETED = "completed"


class ExecutionController:
    """Control agent execution."""
    
    def __init__(self):
        self.states: dict[str, ExecutionState] = {}
    
    def start(self, execution_id: str) -> None:
        """Start execution."""
        self.states[execution_id] = ExecutionState.RUNNING
    
    def pause(self, execution_id: str) -> None:
        """Pause execution."""
        self.states[execution_id] = ExecutionState.PAUSED
    
    def resume(self, execution_id: str) -> None:
        """Resume execution."""
        self.states[execution_id] = ExecutionState.RUNNING
    
    def stop(self, execution_id: str) -> None:
        """Stop execution."""
        self.states[execution_id] = ExecutionState.STOPPED
    
    def is_running(self, execution_id: str) -> bool:
        """Check if running."""
        return self.states.get(execution_id) == ExecutionState.RUNNING
    
    def should_pause(self, execution_id: str) -> bool:
        """Check if should pause."""
        return self.states.get(execution_id) == ExecutionState.PAUSED
    
    def should_stop(self, execution_id: str) -> bool:
        """Check if should stop."""
        return self.states.get(execution_id) == ExecutionState.STOPPED


# Global controller
_controller = ExecutionController()


def get_execution_controller() -> ExecutionController:
    """Get global execution controller."""
    return _controller
```

**2. Add control endpoints** (`backend/api/routes_execution.py`):
```python
"""Execution control API routes."""

from fastapi import APIRouter
from fastapi.responses import JSONResponse

from backend.services.execution_control import get_execution_controller

router = APIRouter(prefix="/execution", tags=["execution"])


@router.post("/pause")
async def pause_execution(request: dict) -> JSONResponse:
    """Pause execution."""
    execution_id = request.get("execution_id")
    
    controller = get_execution_controller()
    controller.pause(execution_id)
    
    return JSONResponse(content={"status": "paused"})


@router.post("/resume")
async def resume_execution(request: dict) -> JSONResponse:
    """Resume execution."""
    execution_id = request.get("execution_id")
    
    controller = get_execution_controller()
    controller.resume(execution_id)
    
    return JSONResponse(content={"status": "resumed"})


@router.post("/stop")
async def stop_execution(request: dict) -> JSONResponse:
    """Stop execution."""
    execution_id = request.get("execution_id")
    
    controller = get_execution_controller()
    controller.stop(execution_id)
    
    return JSONResponse(content={"status": "stopped"})
```

**3. Add UI controls** (`frontend/app.js`):
```javascript
showExecutionControls(executionId) {
    const html = `
        <div class="execution-controls" id="execControls-${executionId}">
            <div class="execution-status">
                <span class="status-text">Agent is working...</span>
                <span class="status-stage" id="stage-${executionId}">Initializing</span>
            </div>
            <div class="execution-progress">
                <div class="progress-bar">
                    <div class="progress-fill" id="progress-${executionId}"></div>
                </div>
            </div>
            <div class="control-buttons">
                <button class="btn-warning" onclick="app.pauseExecution('${executionId}')">
                    ⏸ Pause
                </button>
                <button class="btn-danger" onclick="app.stopExecution('${executionId}')">
                    ⏹ Stop
                </button>
            </div>
        </div>
    `;
    
    document.getElementById('executionArea').innerHTML = html;
}

async pauseExecution(executionId) {
    await fetch('/execution/pause', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ execution_id: executionId }),
    });
    
    // Update UI
    document.querySelector(`#execControls-${executionId} .status-text`).textContent = 'Paused';
}
```

**Acceptance**: User can pause/stop any running agent action

---

## 🎯 Day 5: Show Reasoning

### What It Does
Explain why the AI made a suggestion

### Implementation

**1. Add reasoning generation** (`backend/services/llm.py`):
```python
def _generate_reasoning(self, response, context) -> str:
    """Generate reasoning for suggestion."""
    reasons = []
    
    if context.get("code_graph_used"):
        reasons.append("Analyzed code structure and dependencies")
    
    if context.get("similar_patterns"):
        count = context["similar_patterns"]
        reasons.append(f"Found {count} similar patterns in codebase")
    
    if context.get("memory_used"):
        reasons.append("Referenced team coding patterns from memory")
    
    if context.get("security_check"):
        reasons.append("Verified against security best practices")
    
    if not reasons:
        reasons.append("Based on general programming knowledge")
    
    return " • ".join(reasons)
```

**2. Add reasoning endpoint** (`backend/api/routes_reasoning.py`):
```python
"""Reasoning explanation API routes."""

from fastapi import APIRouter
from fastapi.responses import JSONResponse

router = APIRouter(prefix="/reasoning", tags=["reasoning"])


@router.get("/explain")
async def explain_reasoning(suggestion_id: str) -> JSONResponse:
    """Explain reasoning for suggestion."""
    # Load suggestion from cache/db
    suggestion = get_suggestion(suggestion_id)
    
    return JSONResponse(content={
        "reasoning": suggestion.reasoning,
        "confidence": suggestion.confidence,
        "sources": suggestion.sources,
        "factors": {
            "code_graph": suggestion.context.get("code_graph_used", False),
            "similar_patterns": suggestion.context.get("similar_patterns", 0),
            "memory_used": suggestion.context.get("memory_used", False),
            "security_checked": suggestion.context.get("security_check", False),
        },
    })
```

**3. Add UI modal** (`frontend/app.js`):
```javascript
async showReasoning(suggestionId) {
    const response = await fetch(`/reasoning/explain?suggestion_id=${suggestionId}`);
    const data = await response.json();
    
    const modal = document.createElement('div');
    modal.className = 'modal';
    modal.innerHTML = `
        <div class="modal-content">
            <h3>Why ${Math.round(data.confidence * 100)}% confident?</h3>
            
            <div class="reasoning-section">
                <h4>Reasoning</h4>
                <p>${data.reasoning}</p>
            </div>
            
            <div class="reasoning-section">
                <h4>Based on</h4>
                <ul>
                    ${data.factors.code_graph ? '<li>✅ Code structure analysis</li>' : ''}
                    ${data.factors.similar_patterns > 0 ? `<li>✅ ${data.factors.similar_patterns} similar patterns</li>` : ''}
                    ${data.factors.memory_used ? '<li>✅ Team coding patterns</li>' : ''}
                    ${data.factors.security_checked ? '<li>✅ Security verification</li>' : ''}
                </ul>
            </div>
            
            ${data.sources.length > 0 ? `
                <div class="reasoning-section">
                    <h4>Sources</h4>
                    <ul>
                        ${data.sources.map(s => `<li>${s}</li>`).join('')}
                    </ul>
                </div>
            ` : ''}
            
            <button class="btn-primary" onclick="this.closest('.modal').remove()">
                Got it
            </button>
        </div>
    `;
    
    document.body.appendChild(modal);
}
```

**Acceptance**: User can click "Why?" to see detailed reasoning

---

## 📊 Week 1 Results

After 5 days, users will have:

1. ✅ **@-mentions** - Reference files/symbols in chat
2. ✅ **Confidence indicators** - See AI certainty
3. ✅ **Quick edits** - Ctrl+K inline editing
4. ✅ **Pause/stop controls** - Control agent actions
5. ✅ **Show reasoning** - Understand AI decisions

**Impact**: Dramatically improved trust, transparency, and control!

---

## 🚀 Next Week Preview

Week 2 will add:
- Composer mode (multi-file editing)
- Auto code review
- Security scanner
- Auto documentation
- Team memory

**The transformation continues!** 💪

