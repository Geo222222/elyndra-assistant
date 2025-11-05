# UX Guide - Phase 3.4

Complete guide to the user interface, panel interactions, and frontend-backend mappings.

---

## Table of Contents

1. [Overview](#overview)
2. [Panel Reference](#panel-reference)
3. [WebSocket Events](#websocket-events)
4. [Keyboard Shortcuts](#keyboard-shortcuts)
5. [Confidence Indicators](#confidence-indicators)
6. [Human Override Controls](#human-override-controls)
7. [@-Mentions System](#-mentions-system)
8. [Theme & Customization](#theme--customization)
9. [Mobile & Responsive](#mobile--responsive)
10. [Accessibility](#accessibility)

---

## Overview

### Technology Stack

- **React 18** - UI framework
- **TypeScript** - Type safety
- **Vite** - Build tool
- **TailwindCSS** - Styling
- **Shadcn/ui** - Component library
- **Zustand** - State management
- **React Query** - Data fetching
- **Framer Motion** - Animations
- **Monaco Editor** - Code editing

### Architecture

```
frontend-react/
├── src/
│   ├── components/
│   │   ├── panels/          # 12 main panels
│   │   ├── Layout.tsx       # Main layout
│   │   ├── Header.tsx       # Top bar
│   │   ├── Sidebar.tsx      # Navigation
│   │   └── CommandPalette.tsx
│   ├── hooks/
│   │   └── useWebSocket.ts  # WS connection
│   ├── store/
│   │   └── index.ts         # Zustand store
│   └── lib/
│       └── utils.ts         # Utilities
```

---

## Panel Reference

### 1. ChatPanel

**Route**: `/chat`  
**Purpose**: Interactive AI chat with confidence indicators

**Features**:
- Real-time message streaming
- Confidence bars with reasoning
- @-mentions for context
- Execution controls (pause/stop/resume)
- Message history
- Tool call visualization

**Backend Integration**:
- WebSocket: `ws://localhost:8000/chat/stream`
- Events: `chat:token`, `chat:tool_call`, `chat:final`

**UI Elements**:
```tsx
<ChatPanel>
  <MessageList>
    {messages.map(msg => (
      <Message
        text={msg.text}
        confidence={msg.confidence}
        reasoning={msg.reasoning}
        sources={msg.sources}
      />
    ))}
  </MessageList>
  <ChatInput
    onSend={handleSend}
    mentions={parseMentions}
  />
  <ExecutionControls
    onPause={handlePause}
    onStop={handleStop}
    onResume={handleResume}
  />
</ChatPanel>
```

---

### 2. FilesPanel

**Route**: `/files`  
**Purpose**: File browser and code editor

**Features**:
- File tree navigation
- Monaco Editor integration
- Syntax highlighting
- Read-only mode (respects policy)
- Quick search (Ctrl+P)

**Backend Integration**:
- API: `GET /files/tree`, `GET /files/read`
- WebSocket: `file:changed`

**UI Elements**:
```tsx
<FilesPanel>
  <FileTree
    onSelect={handleFileSelect}
    readOnly={true}
  />
  <MonacoEditor
    file={selectedFile}
    readOnly={true}
    language={detectLanguage(file)}
  />
</FilesPanel>
```

---

### 3. PlansPanel

**Route**: `/plans`  
**Purpose**: Change plan visualization and DAG

**Features**:
- DAG visualization (React-Flow)
- Plan step details
- Dependency graph
- Execution timeline
- Approval workflow

**Backend Integration**:
- API: `POST /ide/plan`, `GET /plans/{id}`
- WebSocket: `plan:update`, `plan:complete`

**UI Elements**:
```tsx
<PlansPanel>
  <DAGVisualization
    nodes={plan.steps}
    edges={plan.dependencies}
  />
  <PlanDetails
    plan={currentPlan}
    onApprove={handleApprove}
    onReject={handleReject}
  />
</PlansPanel>
```

---

### 4. DiffsPanel

**Route**: `/diffs`  
**Purpose**: Unified diff viewer with apply/reject

**Features**:
- Monaco Diff Editor
- Side-by-side comparison
- Apply/Reject controls
- Conflict resolution
- SHA verification

**Backend Integration**:
- API: `POST /ide/diff`, `POST /ide/apply`
- WebSocket: `diff:generated`, `diff:applied`

**UI Elements**:
```tsx
<DiffsPanel>
  <MonacoDiffEditor
    original={originalCode}
    modified={modifiedCode}
  />
  <DiffControls>
    <Button onClick={handleApply}>Apply</Button>
    <Button onClick={handleReject}>Reject</Button>
    <Button onClick={handleModify}>Modify</Button>
  </DiffControls>
</DiffsPanel>
```

---

### 5. TestsPanel

**Route**: `/tests`  
**Purpose**: Live test results stream

**Features**:
- Real-time test execution
- Pass/fail indicators
- Coverage visualization
- Error details
- Artifact links

**Backend Integration**:
- API: `POST /run/tests`, `GET /artifacts/{id}`
- WebSocket: `tests:start`, `tests:progress`, `tests:complete`

**UI Elements**:
```tsx
<TestsPanel>
  <TestResults>
    {tests.map(test => (
      <TestItem
        name={test.name}
        status={test.status}
        duration={test.duration}
        error={test.error}
      />
    ))}
  </TestResults>
  <CoverageChart
    coverage={coverage}
  />
</TestsPanel>
```

---

### 6. DocsPanel

**Route**: `/docs`  
**Purpose**: Documentation generation viewer

**Features**:
- Generated docs preview
- Markdown rendering
- API docs
- Docstring viewer
- README updates

**Backend Integration**:
- API: `POST /docs/generate`, `GET /docs/status`
- WebSocket: `docs:start`, `docs:complete`

**UI Elements**:
```tsx
<DocsPanel>
  <DocTypeSelector
    types={['docstring', 'readme', 'api']}
    selected={selectedType}
  />
  <MarkdownPreview
    content={generatedDocs}
  />
  <DocControls>
    <Button onClick={handleApply}>Apply</Button>
    <Button onClick={handleRegenerate}>Regenerate</Button>
  </DocControls>
</DocsPanel>
```

---

### 7. AuditPanel

**Route**: `/audit`  
**Purpose**: Filterable audit logs

**Features**:
- Tool call history
- Timestamp filtering
- User filtering
- Export to JSON/CSV
- Search functionality

**Backend Integration**:
- API: `GET /audit/logs`
- WebSocket: `audit:new_entry`

**UI Elements**:
```tsx
<AuditPanel>
  <AuditFilters
    onFilterChange={handleFilter}
  />
  <AuditTable
    logs={filteredLogs}
    columns={['timestamp', 'tool', 'user', 'result']}
  />
</AuditPanel>
```

---

### 8. DashboardPanel

**Route**: `/dashboard` (default)  
**Purpose**: System overview and metrics

**Features**:
- Self-check status card
- Benchmark metrics
- Agent activity counter
- System health
- Quick actions

**Backend Integration**:
- API: `GET /health`, `GET /selfcheck/status`, `GET /benchmark/status`
- WebSocket: `selfcheck:complete`, `benchmark:complete`

**UI Elements**:
```tsx
<DashboardPanel>
  <MetricsGrid>
    <SelfCheckCard
      status={selfCheckStatus}
      passed={selfCheckPassed}
    />
    <BenchmarkCard
      metrics={benchmarkMetrics}
    />
    <AgentActivityCard
      activeAgents={agentCount}
    />
    <SystemHealthCard
      health={systemHealth}
    />
  </MetricsGrid>
</DashboardPanel>
```

---

### 9. ReviewPanel

**Route**: `/review`  
**Purpose**: Auto code review interface

**Features**:
- Review findings list
- Severity indicators
- Fix suggestions
- Apply fixes
- Confidence scores

**Backend Integration**:
- API: `POST /review/pr`, `POST /review/apply`
- WebSocket: `review:start`, `review:complete`

**UI Elements**:
```tsx
<ReviewPanel>
  <FindingsList>
    {findings.map(finding => (
      <FindingItem
        severity={finding.severity}
        message={finding.message}
        suggestion={finding.suggestion}
        confidence={finding.confidence}
      />
    ))}
  </FindingsList>
  <FixControls>
    <Button onClick={handleApplyAll}>Apply All</Button>
    <Button onClick={handleApplySelected}>Apply Selected</Button>
  </FixControls>
</ReviewPanel>
```

---

### 10. SecurityPanel

**Route**: `/security`  
**Purpose**: Security scan results viewer

**Features**:
- Vulnerability list
- Severity breakdown
- CVE details
- Remediation steps
- Export report

**Backend Integration**:
- API: `POST /security/scan`, `GET /security/status`
- WebSocket: `security:start`, `security:complete`

**UI Elements**:
```tsx
<SecurityPanel>
  <SeverityChart
    critical={metrics.critical}
    high={metrics.high}
    medium={metrics.medium}
    low={metrics.low}
  />
  <VulnerabilityList
    findings={securityFindings}
  />
</SecurityPanel>
```

---

### 11. HealPanel

**Route**: `/heal`  
**Purpose**: Self-healing feedback

**Features**:
- Test failure list
- Generated patches
- Verification status
- Apply patches
- Rollback option

**Backend Integration**:
- API: `POST /heal/run`, `GET /heal/status`
- WebSocket: `heal:start`, `heal:progress`, `heal:complete`

**UI Elements**:
```tsx
<HealPanel>
  <FailureList
    failures={testFailures}
  />
  <PatchList>
    {patches.map(patch => (
      <PatchItem
        file={patch.file}
        diff={patch.diff}
        verified={patch.verified}
        confidence={patch.confidence}
      />
    ))}
  </PatchList>
</HealPanel>
```

---

### 12. SwarmPanel

**Route**: `/swarm`  
**Purpose**: Multi-agent timeline

**Features**:
- Agent activity timeline
- Role visualization
- Status indicators
- Confidence display
- Parallel execution view

**Backend Integration**:
- API: `POST /swarm/run`, `GET /swarm/status`
- WebSocket: `agent:activity`, `swarm:update`, `swarm:complete`

**UI Elements**:
```tsx
<SwarmPanel>
  <AgentTimeline>
    {agents.map(agent => (
      <AgentRow
        role={agent.role}
        status={agent.status}
        confidence={agent.confidence}
        message={agent.message}
      />
    ))}
  </AgentTimeline>
  <SwarmMetrics
    parallelizationGain={metrics.parallelizationGain}
    duration={metrics.duration_ms}
  />
</SwarmPanel>
```

---

## WebSocket Events

### Connection

```typescript
const ws = useWebSocket('ws://localhost:8000/chat/stream?session_id=123');

ws.on('open', () => console.log('Connected'));
ws.on('message', (event) => handleEvent(JSON.parse(event.data)));
ws.on('close', () => console.log('Disconnected'));
```

### Event Handling

```typescript
const handleEvent = (event: WSEvent) => {
  switch (event.type) {
    case 'chat:token':
      appendToken(event.text);
      break;
    case 'chat:final':
      setConfidence(event.confidence);
      setReasoning(event.reasoning);
      break;
    case 'agent:activity':
      updateAgentStatus(event.role, event.status);
      break;
    // ... more cases
  }
};
```

---

## Keyboard Shortcuts

### Global

- `Ctrl + K` - Open Command Palette
- `Ctrl + /` - Toggle Sidebar
- `Ctrl + B` - Toggle Theme (Dark/Light)
- `Ctrl + ,` - Open Settings
- `Esc` - Close Modal/Palette

### Chat Panel

- `Enter` - Send Message
- `Shift + Enter` - New Line
- `Ctrl + L` - Clear Chat
- `Ctrl + ↑` - Previous Message
- `Ctrl + ↓` - Next Message

### Files Panel

- `Ctrl + P` - Quick File Search
- `Ctrl + F` - Find in File
- `Ctrl + G` - Go to Line
- `Ctrl + S` - Save (disabled in read-only)

### Quick Actions

- `Ctrl + K` - Quick Edit
- `Ctrl + L` - Quick Explain
- `Ctrl + Shift + K` - Quick Test
- `Ctrl + Shift + D` - Quick Doc

---

## Confidence Indicators

### Visual Display

```tsx
<ConfidenceIndicator confidence={0.87}>
  <ProgressBar value={87} color="green" />
  <ConfidenceLabel>87%</ConfidenceLabel>
  <Tooltip>
    <ReasoningText>{reasoning}</ReasoningText>
    <SourcesList>{sources}</SourcesList>
  </Tooltip>
</ConfidenceIndicator>
```

### Color Coding

- **Green** (80-100%): High confidence
- **Yellow** (60-79%): Medium confidence
- **Orange** (40-59%): Low confidence
- **Red** (0-39%): Very low confidence

### Reasoning Popup

Hover over confidence bar to see:
- Reasoning text
- Source files/references
- Calculation breakdown

---

## Human Override Controls

### Execution Controls

```tsx
<ExecutionControls>
  <Button onClick={handlePause} icon={<PauseIcon />}>
    Pause
  </Button>
  <Button onClick={handleStop} icon={<StopIcon />}>
    Stop
  </Button>
  <Button onClick={handleResume} icon={<PlayIcon />}>
    Resume
  </Button>
  <Button onClick={handleSkip} icon={<SkipIcon />}>
    Skip
  </Button>
  <Button onClick={handleModify} icon={<EditIcon />}>
    Modify
  </Button>
</ExecutionControls>
```

### Approval Workflow

1. **Review**: Agent proposes action
2. **Approve/Reject**: User decides
3. **Modify**: User can edit before applying
4. **Apply**: Changes applied to worktree

---

## @-Mentions System

### Supported Mentions

- `@file:path/to/file.py` - Include file content
- `@symbol:ClassName.method` - Include symbol definition
- `@memory:query` - Search vector memory
- `@docs:topic` - Include documentation
- `@web:search-term` - Web search (if enabled)

### UI Behavior

```tsx
<ChatInput>
  <MentionAutocomplete
    trigger="@"
    options={['file:', 'symbol:', 'memory:', 'docs:', 'web:']}
    onSelect={handleMentionSelect}
  />
  <MentionHighlight
    mentions={parsedMentions}
    onHover={showMentionPreview}
  />
</ChatInput>
```

### Preview on Hover

```tsx
<MentionTooltip>
  <MentionType>@file</MentionType>
  <MentionPath>backend/app.py</MentionPath>
  <MentionPreview>
    {fileContent.slice(0, 200)}...
  </MentionPreview>
</MentionTooltip>
```

---

## Theme & Customization

### Theme Toggle

```tsx
const { theme, setTheme } = useTheme();

<Button onClick={() => setTheme(theme === 'dark' ? 'light' : 'dark')}>
  {theme === 'dark' ? <SunIcon /> : <MoonIcon />}
</Button>
```

### Custom Colors

```css
/* tailwind.config.js */
theme: {
  extend: {
    colors: {
      primary: '#3b82f6',
      secondary: '#8b5cf6',
      success: '#10b981',
      warning: '#f59e0b',
      error: '#ef4444',
    }
  }
}
```

---

## Mobile & Responsive

### Breakpoints

- `sm`: 640px
- `md`: 768px
- `lg`: 1024px
- `xl`: 1280px
- `2xl`: 1536px

### Mobile Adaptations

- Sidebar collapses to hamburger menu
- Panels stack vertically
- Touch-friendly controls
- Swipe gestures for navigation

---

## Accessibility

### Keyboard Navigation

- All interactive elements are keyboard accessible
- Tab order follows logical flow
- Focus indicators visible

### Screen Readers

- ARIA labels on all buttons
- Alt text on images
- Semantic HTML structure

### Color Contrast

- WCAG AA compliant
- High contrast mode available
- Color-blind friendly palette

---

## State Management

### Zustand Store

```typescript
interface AppState {
  theme: 'light' | 'dark';
  messages: Message[];
  executionStatus: ExecutionStatus;
  agentActivities: AgentActivity[];
  benchmarks: Benchmark[];
  selfCheckStatus: SelfCheckStatus;
}

const useStore = create<AppState>((set) => ({
  theme: 'dark',
  messages: [],
  // ... more state
}));
```

### React Query

```typescript
const { data, isLoading } = useQuery({
  queryKey: ['selfcheck', checkId],
  queryFn: () => fetch(`/selfcheck/status?id=${checkId}`).then(r => r.json()),
  refetchInterval: 2000, // Poll every 2s
});
```

---

## Performance Optimization

### Code Splitting

```typescript
const ChatPanel = lazy(() => import('./components/panels/ChatPanel'));
const FilesPanel = lazy(() => import('./components/panels/FilesPanel'));
// ... more panels
```

### Virtualization

```tsx
<VirtualList
  items={messages}
  itemHeight={60}
  renderItem={(msg) => <Message {...msg} />}
/>
```

### Memoization

```typescript
const MemoizedMessage = memo(Message, (prev, next) => {
  return prev.id === next.id && prev.text === next.text;
});
```

---

## Testing

### Component Tests

```typescript
test('ChatPanel renders messages', () => {
  render(<ChatPanel messages={mockMessages} />);
  expect(screen.getByText('Hello')).toBeInTheDocument();
});
```

### Integration Tests

```typescript
test('Send message flow', async () => {
  const { user } = setup(<ChatPanel />);
  await user.type(screen.getByRole('textbox'), 'Hello');
  await user.click(screen.getByRole('button', { name: 'Send' }));
  expect(mockWs.send).toHaveBeenCalled();
});
```

---

## Deployment

### Build

```bash
cd frontend-react
npm run build
# Output: dist/
```

### Serve

```bash
# Backend serves frontend
python -m backend.main
# Frontend available at http://localhost:8000
```

---

**Last Updated**: Phase 3.4 Complete  
**Maintained By**: Frontend Team

