# Security Model - Phase 3.4

Comprehensive security architecture, policies, and audit trail.

---

## Table of Contents

1. [Security Principles](#security-principles)
2. [Capability System](#capability-system)
3. [Read-Only Main Policy](#read-only-main-policy)
4. [Path Traversal Protection](#path-traversal-protection)
5. [Secret Redaction](#secret-redaction)
6. [Audit Logging](#audit-logging)
7. [Consent Management](#consent-management)
8. [Deny Globs](#deny-globs)
9. [Network Security](#network-security)
10. [Authentication & Authorization](#authentication--authorization)
11. [Threat Model](#threat-model)
12. [Incident Response](#incident-response)

---

## Security Principles

### Core Guarantees

1. **Zero Trust**: No implicit permissions
2. **Least Privilege**: Minimal access by default
3. **Explicit Consent**: User approval required
4. **Audit Everything**: Complete activity log
5. **Fail Secure**: Errors deny access
6. **Defense in Depth**: Multiple security layers

### Policy Flags

```bash
# Security policies (always enabled in production)
POLICY_READ_ONLY_MAIN=true      # Never write to main repo
POLICY_REQUIRE_CONSENT=true     # Require user approval
POLICY_AUDIT_ALL=true           # Log all tool calls
POLICY_REDACT_SECRETS=true      # Redact sensitive data
```

---

## Capability System

### Capability Flags

Capabilities control what the agent can do:

```python
class Capabilities(BaseModel):
    read_files: bool = True          # Read file contents
    write_files: bool = False        # Write to files (DISABLED)
    execute_commands: bool = False   # Run shell commands (DISABLED)
    network_access: bool = False     # Make network requests (DISABLED)
```

### Default Capabilities

```json
{
  "read_files": true,
  "write_files": false,
  "execute_commands": false,
  "network_access": false
}
```

### Capability Enforcement

```python
async def read_file(path: str, capabilities: Capabilities) -> str:
    if not capabilities.read_files:
        raise PermissionError("read_files capability not granted")
    
    # Additional checks...
    return content
```

---

## Read-Only Main Policy

### Policy

**The agent NEVER writes to the main repository.**

All modifications occur in:
1. **Git worktrees** (`.agent/worktrees/`)
2. **Temporary directories** (`.agent/temp/`)
3. **Agent storage** (`.agent/`)

### Enforcement

```python
def validate_write_path(path: Path) -> None:
    """Ensure write is not to main repo."""
    if not path.is_relative_to(Path(".agent")):
        raise SecurityError("Cannot write outside .agent/ directory")
```

### Worktree Workflow

1. **Create worktree**: `POST /vcs/prepare`
2. **Apply changes**: `POST /vcs/commit`
3. **Open PR**: `POST /vcs/open-pr`
4. **User reviews and merges** (outside agent control)

---

## Path Traversal Protection

### Validation

All file paths are validated to prevent traversal attacks:

```python
def validate_path(path: str, project_root: Path) -> Path:
    """Validate and normalize path."""
    # Resolve to absolute path
    abs_path = (project_root / path).resolve()
    
    # Ensure within project
    if not abs_path.is_relative_to(project_root):
        raise SecurityError(f"Path outside project: {path}")
    
    # Check deny globs
    if is_denied(abs_path):
        raise SecurityError(f"Path denied by policy: {path}")
    
    return abs_path
```

### Windows-First Design

```python
def normalize_path(path: str) -> str:
    """Normalize path for Windows."""
    # Handle UNC paths
    if path.startswith("\\\\"):
        return path
    
    # Convert forward slashes
    path = path.replace("/", "\\")
    
    # Handle long paths
    if len(path) > 260:
        path = f"\\\\?\\{path}"
    
    return path
```

---

## Secret Redaction

### Pattern Detection

Secrets are automatically redacted from logs and outputs:

```python
SECRET_PATTERNS = [
    # API Keys
    (r"sk-[a-zA-Z0-9]{32,}", "sk-***"),
    (r"api[_-]?key['\"]?\s*[:=]\s*['\"]([^'\"]+)", "api_key=***"),
    
    # Tokens
    (r"token['\"]?\s*[:=]\s*['\"]([^'\"]+)", "token=***"),
    (r"bearer\s+([a-zA-Z0-9\-._~+/]+=*)", "bearer ***"),
    
    # Passwords
    (r"password['\"]?\s*[:=]\s*['\"]([^'\"]+)", "password=***"),
    (r"passwd['\"]?\s*[:=]\s*['\"]([^'\"]+)", "passwd=***"),
    
    # AWS
    (r"AKIA[0-9A-Z]{16}", "AKIA***"),
    (r"aws_secret_access_key['\"]?\s*[:=]\s*['\"]([^'\"]+)", "aws_secret=***"),
    
    # Private Keys
    (r"-----BEGIN (RSA |EC )?PRIVATE KEY-----", "-----BEGIN PRIVATE KEY----- [REDACTED]"),
    
    # Database URLs
    (r"(postgres|mysql|mongodb)://[^:]+:([^@]+)@", r"\1://user:***@"),
]
```

### Redaction Function

```python
def redact_secrets(text: str) -> str:
    """Redact secrets from text."""
    for pattern, replacement in SECRET_PATTERNS:
        text = re.sub(pattern, replacement, text, flags=re.IGNORECASE)
    return text
```

### Application

```python
# Redact in logs
logger.info(redact_secrets(f"API response: {response}"))

# Redact in audit
audit_tool_call(
    tool="read_file",
    args=redact_secrets(str(args)),
    result=redact_secrets(str(result)),
)
```

---

## Audit Logging

### Audit Trail

Every tool call is logged with metadata:

```python
async def audit_tool_call(
    tool: str,
    args: dict[str, Any],
    result: Any,
    user: str | None = None,
    session_id: str | None = None,
) -> None:
    """Audit a tool call."""
    entry = {
        "timestamp": datetime.utcnow().isoformat(),
        "tool": tool,
        "args": redact_secrets(json.dumps(args)),
        "result": redact_secrets(str(result)[:500]),
        "user": user or "system",
        "session_id": session_id,
        "source": "audit",
    }
    
    # Log to file
    logger.info(f"AUDIT: {json.dumps(entry)}")
    
    # Store in database
    await db.audit_logs.insert(entry)
```

### Audit Log Format

```json
{
  "timestamp": "2024-11-01T12:34:56Z",
  "tool": "read_file",
  "args": "{\"path\": \"backend/app.py\"}",
  "result": "from fastapi import FastAPI...",
  "user": "alice",
  "session_id": "uuid",
  "source": "audit"
}
```

### Audit Queries

```bash
# View all audits
grep "AUDIT:" .agent/logs/agent.log

# Filter by tool
grep "AUDIT:.*read_file" .agent/logs/agent.log

# Filter by user
grep "AUDIT:.*alice" .agent/logs/agent.log

# Export to JSON
grep "AUDIT:" .agent/logs/agent.log | jq -s '.'
```

---

## Consent Management

### Consent Flow

1. **Agent requests permission**
2. **User reviews request**
3. **User approves/denies**
4. **Agent proceeds or aborts**

### Implementation

```python
async def request_consent(
    action: str,
    details: dict[str, Any],
    timeout: int = 60,
) -> bool:
    """Request user consent for action."""
    consent_id = str(uuid.uuid4())
    
    # Broadcast consent request
    await broadcaster.broadcast(
        f"consent_{consent_id}",
        "consent:request",
        {
            "consent_id": consent_id,
            "action": action,
            "details": details,
            "timeout": timeout,
        },
    )
    
    # Wait for response
    response = await wait_for_consent(consent_id, timeout)
    
    # Audit decision
    audit_consent(consent_id, action, response)
    
    return response.approved
```

### Consent UI

```tsx
<ConsentModal>
  <ConsentTitle>Permission Required</ConsentTitle>
  <ConsentAction>{action}</ConsentAction>
  <ConsentDetails>{JSON.stringify(details, null, 2)}</ConsentDetails>
  <ConsentButtons>
    <Button onClick={handleApprove}>Approve</Button>
    <Button onClick={handleDeny}>Deny</Button>
  </ConsentButtons>
</ConsentModal>
```

---

## Deny Globs

### Protected Paths

Certain paths are always denied:

```python
DENY_GLOBS = [
    ".git/**",           # Git internals
    ".env",              # Environment variables
    "*.key",             # Private keys
    "*.pem",             # Certificates
    "*.p12",             # Keystores
    "secrets/**",        # Secrets directory
    "credentials/**",    # Credentials
    ".ssh/**",           # SSH keys
    "node_modules/**",   # Dependencies
    ".venv/**",          # Virtual environments
]
```

### Validation

```python
def is_denied(path: Path) -> bool:
    """Check if path matches deny glob."""
    for pattern in DENY_GLOBS:
        if path.match(pattern):
            return True
    return False
```

---

## Network Security

### Network Access Control

Network access is **disabled by default**:

```python
class Capabilities(BaseModel):
    network_access: bool = False  # DISABLED
```

### Allowed Endpoints (if enabled)

```python
ALLOWED_ENDPOINTS = [
    "api.anthropic.com",      # LLM provider
    "api.openai.com",         # LLM provider
    "localhost:11434",        # Ollama (local)
]
```

### Request Validation

```python
async def make_request(url: str, capabilities: Capabilities) -> str:
    """Make HTTP request with validation."""
    if not capabilities.network_access:
        raise PermissionError("network_access not granted")
    
    # Parse URL
    parsed = urlparse(url)
    
    # Check allowed list
    if parsed.netloc not in ALLOWED_ENDPOINTS:
        raise SecurityError(f"Endpoint not allowed: {parsed.netloc}")
    
    # Make request
    async with httpx.AsyncClient() as client:
        response = await client.get(url)
    
    return response.text
```

---

## Authentication & Authorization

### Current State (Local Development)

- **No authentication** required
- **No API keys** needed
- **Local-only** access

### Production Recommendations

#### 1. API Key Authentication

```python
@router.post("/chat/stream")
async def chat_stream(
    websocket: WebSocket,
    api_key: str = Header(...),
) -> None:
    """WebSocket with API key auth."""
    user = await validate_api_key(api_key)
    if not user:
        await websocket.close(code=4401, reason="Invalid API key")
        return
    
    # ... proceed
```

#### 2. OAuth 2.0

```python
@router.post("/chat/stream")
async def chat_stream(
    websocket: WebSocket,
    token: str = Depends(oauth2_scheme),
) -> None:
    """WebSocket with OAuth."""
    user = await validate_token(token)
    if not user:
        await websocket.close(code=4401, reason="Invalid token")
        return
    
    # ... proceed
```

#### 3. Role-Based Access Control (RBAC)

```python
class Role(Enum):
    VIEWER = "viewer"      # Read-only
    DEVELOPER = "developer"  # Read + chat
    ADMIN = "admin"        # Full access

@router.post("/admin/config")
async def update_config(
    config: Config,
    user: User = Depends(require_role(Role.ADMIN)),
) -> None:
    """Admin-only endpoint."""
    # ... proceed
```

---

## Threat Model

### Threats

1. **Path Traversal**: Attacker reads/writes outside project
   - **Mitigation**: Path validation, deny globs

2. **Secret Exposure**: Secrets leaked in logs/outputs
   - **Mitigation**: Secret redaction, audit logs

3. **Unauthorized Access**: Attacker accesses without permission
   - **Mitigation**: Authentication, RBAC (production)

4. **Command Injection**: Attacker executes arbitrary commands
   - **Mitigation**: Command execution disabled by default

5. **Data Exfiltration**: Attacker extracts sensitive data
   - **Mitigation**: Network access disabled, audit logs

6. **Denial of Service**: Attacker overwhelms system
   - **Mitigation**: Rate limiting (production), timeouts

### Attack Scenarios

#### Scenario 1: Path Traversal

**Attack**:
```python
read_file("../../../etc/passwd")
```

**Defense**:
```python
# Path validation fails
validate_path("../../../etc/passwd", project_root)
# Raises: SecurityError("Path outside project")
```

#### Scenario 2: Secret Exposure

**Attack**:
```python
# Attacker tries to log API key
logger.info(f"API Key: {api_key}")
```

**Defense**:
```python
# Secret redaction applies
logger.info(redact_secrets(f"API Key: {api_key}"))
# Logs: "API Key: sk-***"
```

#### Scenario 3: Command Injection

**Attack**:
```python
execute_command("rm -rf /")
```

**Defense**:
```python
# Command execution disabled
if not capabilities.execute_commands:
    raise PermissionError("execute_commands not granted")
```

---

## Incident Response

### Detection

1. **Monitor audit logs** for suspicious activity
2. **Alert on denied requests** (path traversal attempts)
3. **Track secret redactions** (potential exposure)

### Response

1. **Isolate**: Stop affected services
2. **Investigate**: Review audit logs
3. **Remediate**: Fix vulnerability
4. **Notify**: Inform affected users
5. **Document**: Record incident details

### Audit Log Analysis

```bash
# Find denied requests
grep "SecurityError" .agent/logs/agent.log

# Find redacted secrets
grep "REDACTED" .agent/logs/agent.log

# Find permission errors
grep "PermissionError" .agent/logs/agent.log
```

---

## Security Checklist

### Development

- [ ] All file paths validated
- [ ] Secrets redacted in logs
- [ ] Tool calls audited
- [ ] Capabilities enforced
- [ ] Tests cover security scenarios

### Deployment

- [ ] `POLICY_READ_ONLY_MAIN=true`
- [ ] `POLICY_REQUIRE_CONSENT=true`
- [ ] `POLICY_AUDIT_ALL=true`
- [ ] `POLICY_REDACT_SECRETS=true`
- [ ] Authentication enabled
- [ ] HTTPS enforced
- [ ] Rate limiting configured
- [ ] Backups automated

### Monitoring

- [ ] Audit logs reviewed daily
- [ ] Alerts configured
- [ ] Metrics tracked
- [ ] Incidents documented

---

## Compliance

### Data Privacy

- **No PII stored** without consent
- **Audit logs anonymized** (optional)
- **Data retention policy** defined

### Regulations

- **GDPR**: Right to erasure, data portability
- **SOC 2**: Audit trail, access controls
- **ISO 27001**: Security management system

---

## Reporting Security Issues

**DO NOT** open public issues for security vulnerabilities.

**Email**: security@example.com  
**PGP Key**: Available at https://example.com/pgp

---

**Last Updated**: Phase 3.4 Complete  
**Maintained By**: Security Team

