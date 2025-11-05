# Phase 3.8 - Frontend Integration Guide

Complete guide for connecting React frontend to FastAPI backend.

---

## ✅ What's Already Complete

### Backend (100%)
- ✅ 13 backend services
- ✅ 8 API route modules
- ✅ 6 specialized agents
- ✅ WebSocket event streaming
- ✅ Feature flags
- ✅ Comprehensive documentation

### Frontend Foundation (100%)
- ✅ React 18 + TypeScript + Vite
- ✅ TailwindCSS + Shadcn/ui
- ✅ Zustand store (enhanced)
- ✅ WebSocket hook
- ✅ API client utility
- ✅ 12 panel components (placeholder)

---

## 🎯 Integration Tasks

### Task 1: WebSocket Integration ✅ COMPLETE

**What was done**:
- ✅ Enhanced `useWebSocket` hook with event routing
- ✅ Enhanced Zustand store with all state management
- ✅ Created comprehensive API client (`src/lib/api.ts`)

**Files**:
- `frontend-react/src/hooks/useWebSocket.ts` - Already has event handling
- `frontend-react/src/store/index.ts` - Enhanced with all state
- `frontend-react/src/lib/api.ts` - NEW: API client

---

### Task 2: Connect ChatPanel

**Objective**: Real-time chat with confidence indicators

**Implementation**:

```typescript
// frontend-react/src/components/panels/ChatPanel.tsx

import { useWebSocket } from '../../hooks/useWebSocket';
import { useStore } from '../../store';
import api from '../../lib/api';

export function ChatPanel() {
  const store = useStore();
  const [input, setInput] = useState('');
  const [sessionId] = useState(() => `session-${Date.now()}`);

  // WebSocket connection
  const { isConnected, sendMessage } = useWebSocket({
    url: `ws://localhost:8000/chat/stream?session_id=${sessionId}`,
    onMessage: (message) => {
      // Messages automatically routed to store via useWebSocket
      console.log('Received:', message);
    },
  });

  const handleSend = async () => {
    if (!input.trim() || !isConnected) return;

    // Add user message to store
    store.addMessage({
      id: `msg-${Date.now()}`,
      role: 'user',
      content: input,
      timestamp: new Date().toISOString(),
    });

    // Send via WebSocket
    sendMessage({
      message: input,
      capabilities: {
        read_files: true,
        write_files: false,
        execute_commands: false,
        network_access: false,
      },
      context: {
        project_root: '/path/to/project',
        languages: ['python', 'typescript'],
        frameworks: ['fastapi', 'react'],
      },
    });

    setInput('');
  };

  return (
    <div className="flex flex-col h-full">
      {/* Connection status */}
      <div className="p-2 border-b">
        <span className={isConnected ? 'text-green-500' : 'text-red-500'}>
          {isConnected ? '● Connected' : '○ Disconnected'}
        </span>
      </div>

      {/* Messages */}
      <div className="flex-1 overflow-y-auto p-4 space-y-4">
        {store.messages.map((msg) => (
          <div key={msg.id} className="message">
            <div className="font-semibold">{msg.role}</div>
            <div>{msg.content}</div>
            
            {/* Confidence indicator */}
            {msg.confidence && (
              <div className="mt-2">
                <div className="flex items-center gap-2">
                  <div className="flex-1 h-2 bg-gray-200 rounded">
                    <div
                      className="h-full bg-green-500 rounded"
                      style={{ width: `${msg.confidence * 100}%` }}
                    />
                  </div>
                  <span className="text-sm">{Math.round(msg.confidence * 100)}%</span>
                </div>
                {msg.reasoning && (
                  <p className="text-sm text-gray-600 mt-1">{msg.reasoning}</p>
                )}
              </div>
            )}
          </div>
        ))}

        {/* Current buffer (streaming) */}
        {store.currentMessageBuffer && (
          <div className="message animate-pulse">
            <div className="font-semibold">assistant</div>
            <div>{store.currentMessageBuffer}</div>
          </div>
        )}
      </div>

      {/* Input */}
      <div className="p-4 border-t">
        <div className="flex gap-2">
          <input
            type="text"
            value={input}
            onChange={(e) => setInput(e.target.value)}
            onKeyPress={(e) => e.key === 'Enter' && handleSend()}
            placeholder="Type a message..."
            className="flex-1 px-4 py-2 border rounded"
          />
          <button
            onClick={handleSend}
            disabled={!isConnected || !input.trim()}
            className="px-4 py-2 bg-blue-500 text-white rounded disabled:opacity-50"
          >
            Send
          </button>
        </div>

        {/* Execution controls */}
        {store.execution?.status === 'running' && (
          <div className="mt-2 flex gap-2">
            <button onClick={() => store.pauseExecution()}>⏸ Pause</button>
            <button onClick={() => store.stopExecution()}>⏹ Stop</button>
          </div>
        )}
      </div>
    </div>
  );
}
```

---

### Task 3: Connect DashboardPanel

**Objective**: Display benchmarks, self-check, and system metrics

**Implementation**:

```typescript
// frontend-react/src/components/panels/DashboardPanel.tsx

import { useEffect } from 'react';
import { useStore } from '../../store';
import { useQuery } from '@tanstack/react-query';
import api from '../../lib/api';

export function DashboardPanel() {
  const store = useStore();

  // Fetch health
  const { data: health } = useQuery({
    queryKey: ['health'],
    queryFn: () => api.health(),
    refetchInterval: 10000, // Poll every 10s
  });

  // Fetch self-check status
  const { data: selfCheck } = useQuery({
    queryKey: ['selfcheck'],
    queryFn: () => api.selfcheck.status(store.selfCheckStatus.id || ''),
    enabled: !!store.selfCheckStatus.id,
    refetchInterval: 2000, // Poll every 2s while running
  });

  // Start self-check
  const handleStartSelfCheck = async () => {
    try {
      const result = await api.selfcheck.run();
      store.updateSelfCheck({ id: result.id });
    } catch (error) {
      console.error('Failed to start self-check:', error);
    }
  };

  return (
    <div className="p-6 space-y-6">
      <h1 className="text-2xl font-bold">Dashboard</h1>

      {/* System Health */}
      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
        <div className="p-4 border rounded-lg">
          <h3 className="text-sm font-semibold text-gray-600">Status</h3>
          <p className="text-2xl font-bold">
            {health?.status === 'healthy' ? '✅ Healthy' : '❌ Unhealthy'}
          </p>
        </div>

        <div className="p-4 border rounded-lg">
          <h3 className="text-sm font-semibold text-gray-600">Self-Check</h3>
          <p className="text-2xl font-bold">
            {store.selfCheckStatus.passing ? '✅ Pass' : '❌ Fail'}
          </p>
          <button
            onClick={handleStartSelfCheck}
            className="mt-2 text-sm text-blue-500 hover:underline"
          >
            Run Now
          </button>
        </div>

        <div className="p-4 border rounded-lg">
          <h3 className="text-sm font-semibold text-gray-600">Active Agents</h3>
          <p className="text-2xl font-bold">
            {store.activities.filter(a => a.status === 'working').length}
          </p>
        </div>

        <div className="p-4 border rounded-lg">
          <h3 className="text-sm font-semibold text-gray-600">Benchmarks</h3>
          <p className="text-2xl font-bold">
            {store.benchmarks.filter(b => b.status === 'completed').length}
          </p>
        </div>
      </div>

      {/* Self-Check Details */}
      {store.selfCheckStatus.metrics && (
        <div className="p-4 border rounded-lg">
          <h3 className="text-lg font-semibold mb-4">Self-Check Metrics</h3>
          <div className="grid grid-cols-2 md:grid-cols-4 gap-4">
            <div>
              <p className="text-sm text-gray-600">Tests Passed</p>
              <p className="text-xl font-bold text-green-600">
                {store.selfCheckStatus.metrics.tests_passed}
              </p>
            </div>
            <div>
              <p className="text-sm text-gray-600">Tests Failed</p>
              <p className="text-xl font-bold text-red-600">
                {store.selfCheckStatus.metrics.tests_failed}
              </p>
            </div>
            <div>
              <p className="text-sm text-gray-600">Coverage</p>
              <p className="text-xl font-bold">
                {Math.round(store.selfCheckStatus.metrics.coverage * 100)}%
              </p>
            </div>
            <div>
              <p className="text-sm text-gray-600">Benchmark Success</p>
              <p className="text-xl font-bold">
                {Math.round((store.selfCheckStatus.metrics.benchmark_success_rate || 0) * 100)}%
              </p>
            </div>
          </div>
        </div>
      )}

      {/* Recent Benchmarks */}
      <div className="p-4 border rounded-lg">
        <h3 className="text-lg font-semibold mb-4">Recent Benchmarks</h3>
        <div className="space-y-2">
          {store.benchmarks.slice(-5).reverse().map((benchmark) => (
            <div key={benchmark.id} className="flex items-center justify-between p-2 border rounded">
              <div>
                <p className="font-medium">{benchmark.repo}</p>
                <p className="text-sm text-gray-600">{benchmark.timestamp}</p>
              </div>
              <div className="flex items-center gap-2">
                <span className={`px-2 py-1 rounded text-sm ${
                  benchmark.status === 'completed' ? 'bg-green-100 text-green-800' :
                  benchmark.status === 'running' ? 'bg-blue-100 text-blue-800' :
                  'bg-red-100 text-red-800'
                }`}>
                  {benchmark.status}
                </span>
                {benchmark.metrics && (
                  <span className="text-sm text-gray-600">
                    {Math.round(benchmark.metrics.success_rate * 100)}% success
                  </span>
                )}
              </div>
            </div>
          ))}
        </div>
      </div>

      {/* Agent Activities */}
      <div className="p-4 border rounded-lg">
        <h3 className="text-lg font-semibold mb-4">Agent Activities</h3>
        <div className="space-y-2">
          {store.activities.slice(-10).reverse().map((activity) => (
            <div key={activity.id} className="flex items-center gap-3 p-2 border rounded">
              <div className={`w-2 h-2 rounded-full ${
                activity.status === 'complete' ? 'bg-green-500' :
                activity.status === 'working' ? 'bg-blue-500 animate-pulse' :
                activity.status === 'error' ? 'bg-red-500' :
                'bg-gray-300'
              }`} />
              <div className="flex-1">
                <p className="font-medium">{activity.agent}</p>
                <p className="text-sm text-gray-600">{activity.message || activity.task}</p>
              </div>
              {activity.confidence && (
                <span className="text-sm text-gray-600">
                  {Math.round(activity.confidence * 100)}%
                </span>
              )}
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}
```

---

### Task 4: Connect SwarmPanel

**Objective**: Visualize multi-agent execution timeline

**Implementation**:

```typescript
// frontend-react/src/components/panels/SwarmPanel.tsx

import { useState } from 'react';
import { useStore } from '../../store';
import api from '../../lib/api';

export function SwarmPanel() {
  const store = useStore();
  const [task, setTask] = useState('');
  const [projectRoot, setProjectRoot] = useState('/path/to/project');

  const handleStartSwarm = async () => {
    if (!task.trim()) return;

    try {
      const result = await api.swarm.run(task, projectRoot);
      store.addSwarm({
        id: result.swarm_id,
        status: 'running',
        timestamp: new Date().toISOString(),
      });
    } catch (error) {
      console.error('Failed to start swarm:', error);
    }
  };

  return (
    <div className="p-6 space-y-6">
      <h1 className="text-2xl font-bold">Multi-Agent Swarm</h1>

      {/* Start Swarm */}
      <div className="p-4 border rounded-lg">
        <h3 className="text-lg font-semibold mb-4">Start New Swarm</h3>
        <div className="space-y-3">
          <input
            type="text"
            value={task}
            onChange={(e) => setTask(e.target.value)}
            placeholder="Task description (e.g., Implement user authentication)"
            className="w-full px-4 py-2 border rounded"
          />
          <input
            type="text"
            value={projectRoot}
            onChange={(e) => setProjectRoot(e.target.value)}
            placeholder="Project root path"
            className="w-full px-4 py-2 border rounded"
          />
          <button
            onClick={handleStartSwarm}
            disabled={!task.trim()}
            className="px-4 py-2 bg-blue-500 text-white rounded disabled:opacity-50"
          >
            Start Swarm
          </button>
        </div>
      </div>

      {/* Agent Timeline */}
      <div className="p-4 border rounded-lg">
        <h3 className="text-lg font-semibold mb-4">Agent Activity Timeline</h3>
        
        {/* Agent rows */}
        <div className="space-y-4">
          {['planner', 'runner', 'reviewer', 'tester', 'docwriter', 'security'].map((agentName) => {
            const activity = store.activities.find(a => a.agent === agentName);
            
            return (
              <div key={agentName} className="flex items-center gap-4">
                {/* Agent name */}
                <div className="w-24 text-sm font-medium capitalize">{agentName}</div>
                
                {/* Status indicator */}
                <div className={`w-3 h-3 rounded-full ${
                  activity?.status === 'complete' ? 'bg-green-500' :
                  activity?.status === 'start' || activity?.status === 'working' ? 'bg-blue-500 animate-pulse' :
                  activity?.status === 'error' ? 'bg-red-500' :
                  'bg-gray-300'
                }`} />
                
                {/* Progress bar */}
                <div className="flex-1 h-8 bg-gray-100 rounded relative overflow-hidden">
                  {activity && (
                    <div
                      className={`h-full transition-all duration-500 ${
                        activity.status === 'complete' ? 'bg-green-200' :
                        activity.status === 'start' || activity.status === 'working' ? 'bg-blue-200' :
                        activity.status === 'error' ? 'bg-red-200' :
                        'bg-gray-200'
                      }`}
                      style={{
                        width: activity.status === 'complete' ? '100%' :
                               activity.status === 'start' || activity.status === 'working' ? '50%' :
                               '0%'
                      }}
                    />
                  )}
                  
                  {/* Message */}
                  {activity?.message && (
                    <div className="absolute inset-0 flex items-center px-3">
                      <span className="text-sm text-gray-700">{activity.message}</span>
                    </div>
                  )}
                </div>
                
                {/* Confidence */}
                {activity?.confidence && (
                  <div className="w-16 text-right text-sm text-gray-600">
                    {Math.round(activity.confidence * 100)}%
                  </div>
                )}
              </div>
            );
          })}
        </div>
      </div>

      {/* Swarm Executions */}
      <div className="p-4 border rounded-lg">
        <h3 className="text-lg font-semibold mb-4">Recent Swarm Executions</h3>
        <div className="space-y-2">
          {store.swarms.slice(-5).reverse().map((swarm) => (
            <div key={swarm.id} className="p-3 border rounded">
              <div className="flex items-center justify-between mb-2">
                <span className="font-medium">Swarm {swarm.id.slice(0, 8)}</span>
                <span className={`px-2 py-1 rounded text-sm ${
                  swarm.status === 'completed' ? 'bg-green-100 text-green-800' :
                  swarm.status === 'running' ? 'bg-blue-100 text-blue-800' :
                  'bg-red-100 text-red-800'
                }`}>
                  {swarm.status}
                </span>
              </div>
              
              {swarm.results?.metrics && (
                <div className="text-sm text-gray-600">
                  <p>Duration: {swarm.results.metrics.duration_ms}ms</p>
                  <p>Parallelization Gain: {Math.round(swarm.results.metrics.parallelization_gain * 100)}%</p>
                  <p>Agents Succeeded: {swarm.results.metrics.agents_succeeded}/{swarm.results.metrics.agents_total}</p>
                </div>
              )}
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}
```

---

## 🧪 Testing the Integration

### 1. Start Backend

```bash
# Enable all features
export FEATURE_LLM=true
export FEATURE_CONFIDENCE=true
export FEATURE_QUICK=true
export FEATURE_BENCHMARK=true
export FEATURE_SELFCHECK=true
export FEATURE_SWARM=true
export FEATURE_REVIEW=true
export FEATURE_DOCS=true
export FEATURE_SECURITY=true
export FEATURE_HEAL=true
export FEATURE_MEMORY_V2=true
export FEATURE_VSCODE_BRIDGE=true

# Start server
python -m backend.main
```

### 2. Start Frontend

```bash
cd frontend-react
npm run dev
```

### 3. Test Features

**Chat**:
1. Open http://localhost:5173
2. Navigate to Chat panel
3. Type a message
4. Observe real-time streaming
5. Check confidence indicators

**Dashboard**:
1. Navigate to Dashboard
2. Click "Run Now" for self-check
3. Observe metrics updating
4. Check agent activities

**Swarm**:
1. Navigate to Swarm panel
2. Enter task: "Implement user authentication"
3. Click "Start Swarm"
4. Watch agent timeline animate

---

## 📋 Integration Checklist

### ChatPanel ⏳
- [ ] WebSocket connection
- [ ] Message streaming
- [ ] Confidence indicators
- [ ] Execution controls (pause/stop/resume)
- [ ] @-mentions parsing

### DashboardPanel ⏳
- [ ] Health status
- [ ] Self-check metrics
- [ ] Benchmark list
- [ ] Agent activities
- [ ] System metrics

### SwarmPanel ⏳
- [ ] Start swarm
- [ ] Agent timeline
- [ ] Real-time updates
- [ ] Metrics display

### FilesPanel ⏳
- [ ] File tree
- [ ] Monaco Editor
- [ ] Quick edit integration

### PlansPanel ⏳
- [ ] DAG visualization
- [ ] Plan details
- [ ] Approval workflow

### DiffsPanel ⏳
- [ ] Monaco Diff Editor
- [ ] Apply/Reject controls
- [ ] Conflict resolution

### TestsPanel ⏳
- [ ] Test results stream
- [ ] Coverage display
- [ ] Artifact links

### DocsPanel ⏳
- [ ] Doc generation
- [ ] Markdown preview
- [ ] Apply controls

### AuditPanel ⏳
- [ ] Audit logs fetch
- [ ] Filtering
- [ ] Export

### ReviewPanel ⏳
- [ ] Start review
- [ ] Findings list
- [ ] Apply fixes

### SecurityPanel ⏳
- [ ] Start scan
- [ ] Findings list
- [ ] Severity breakdown

### HealPanel ⏳
- [ ] Start healing
- [ ] Patch list
- [ ] Apply patches

### MemoryPanel ⏳
- [ ] Search memory
- [ ] Store memory
- [ ] Stats display

---

## 🚀 Next Steps

1. ✅ Enhanced Zustand store - COMPLETE
2. ✅ API client utility - COMPLETE
3. ⏳ Update all 12 panels with backend integration
4. ⏳ Add React Query for data fetching
5. ⏳ Add error boundaries
6. ⏳ Add loading states
7. ⏳ Add integration tests
8. ⏳ Add E2E tests with Playwright

---

**Status**: Foundation Complete, Panel Integration In Progress

**Last Updated**: Phase 3.8 Implementation

