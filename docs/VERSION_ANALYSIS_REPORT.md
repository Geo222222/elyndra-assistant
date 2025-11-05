# Version & Dependency Analysis Report

## Python Version Detection

### Specified Requirements:
- **`pyproject.toml`**: `requires-python = ">=3.11"`
- **Black config**: `target-version = ['py311']`
- **Dev scripts** (`dev_up.ps1`, `dev_up.sh`): Check for Python 3.11+

### Runtime Detection:
- **Current Python**: `3.13.2` ⚠️

### CI Configuration:
- **`.github/workflows/ci.yml`**:
  - Test matrix: Python `3.11`, `3.12` ✅
  - Lint job: Python `3.11` ✅
  - Typecheck job: Python `3.11` ✅
  - Security job: Python `3.11` ✅

- **`.github/workflows/selfcheck.yml`**:
  - Python `3.11` ✅

### ⚠️ WARNINGS:
1. **Runtime Python version (3.13.2) is NEWER than CI tests (3.11, 3.12)**
   - CI doesn't verify compatibility with Python 3.13
   - May have compatibility issues not caught in CI
   - Recommendation: Add Python 3.13 to CI matrix or pin to 3.11/3.12

2. **Version range mismatch**:
   - `pyproject.toml` allows `>=3.11` (includes 3.13, 3.14, etc.)
   - CI only tests 3.11 and 3.12
   - Runtime is 3.13.2 (untested)

---

## Node.js Version Detection

### Specified Requirements:
- **No version specified** ❌
  - No `engines` field in `package.json`
  - No `.nvmrc` file
  - No `.node-version` file
  - No Node version in CI workflows

### Runtime Detection:
- **Current Node**: `v22.14.0` ⚠️

### ⚠️ WARNINGS:
1. **No Node version specification**
   - No minimum/maximum Node version defined
   - Different developers/environments may use different versions
   - Recommendation: Add `engines` field to `package.json`:
     ```json
     "engines": {
       "node": ">=18.0.0"
     }
     ```
   - Consider adding `.nvmrc` for consistent local development

2. **No Node version in CI**
   - CI workflows don't test Node.js compatibility
   - Recommendation: Add Node.js setup to CI if frontend tests exist

---

## Dependency Management Systems

### Python:
- ✅ **Uses `pyproject.toml`** (PEP 621 standard)
- ✅ **Build system**: `setuptools` (NOT Poetry)
- ❌ **No `poetry.lock`** (correct - not using Poetry)
- ❌ **No `requirements.txt`** files (using pyproject.toml)
- ✅ **Installation**: `pip install -e ".[dev]"`

### Node.js:
- ✅ **Uses `package.json`**
- ✅ **Lock file**: `package-lock.json` (present)
- ✅ **Installation**: `npm install`

---

## Version Pinning Analysis

### Python Dependencies (`pyproject.toml`):

**Status**: ⚠️ **LOOSE VERSIONS (using `>=`)**

All dependencies use minimum version constraints (`>=`), not pinned:
```toml
"fastapi>=0.104.0",
"uvicorn[standard]>=0.24.0",
"pydantic>=2.5.0",
# ... all use >=
```

**Issues**:
- ❌ **Not reproducible** - different installs may get different versions
- ❌ **No lock file** - `pip` doesn't generate `requirements.lock`
- ⚠️ **Potential breaking changes** - new major versions may introduce incompatibilities

**Recommendations**:
1. Generate `requirements.txt` with pinned versions:
   ```bash
   pip freeze > requirements.txt
   ```
2. Consider using `pip-tools`:
   ```bash
   pip install pip-tools
   pip-compile pyproject.toml -o requirements.txt
   ```
3. Or switch to Poetry for lock file support

### Node.js Dependencies (`package.json`):

**Status**: ✅ **SEMVER RANGES WITH LOCK FILE**

- `package.json` uses semver ranges (e.g., `^18.2.0`)
- `package-lock.json` has **pinned versions** with integrity hashes ✅

**Example from `package-lock.json`**:
```json
"@alloc/quick-lru": {
  "version": "5.2.0",
  "resolved": "https://registry.npmjs.org/@alloc/quick-lru/-/quick-lru-5.2.0.tgz",
  "integrity": "sha512-UrcABB+4bUrFABwbluTIBErXwvbsU/V7TZWfmbgJfbkwiBuziS9gxdODUyuiecfdGQ85jglMW6juS3+z5TsKLw=="
}
```

**Status**: ✅ Good - reproducible installs

---

## CI vs Runtime Mismatches

### Python:
| Source | Version |
|--------|---------|
| **Runtime** | 3.13.2 ⚠️ |
| **CI Tests** | 3.11, 3.12 ✅ |
| **pyproject.toml** | >=3.11 |
| **Status** | ⚠️ **MISMATCH**: Runtime newer than CI |

### Node.js:
| Source | Version |
|--------|---------|
| **Runtime** | v22.14.0 ⚠️ |
| **CI Tests** | None ❌ |
| **package.json** | Not specified ❌ |
| **Status** | ⚠️ **NO SPECIFICATION**: Version not tracked |

---

## Recommendations Summary

### 🔴 Critical:
1. **Add Python 3.13 to CI** or restrict to 3.11-3.12
2. **Add Node.js version specification** to `package.json` engines field
3. **Generate pinned Python requirements** for reproducible builds

### 🟡 Important:
4. **Add Node.js to CI** if frontend testing is done
5. **Consider `.nvmrc`** for consistent Node.js versions locally
6. **Document version requirements** in README

### 🟢 Nice to have:
7. **Consider Poetry** for Python lock files (optional)
8. **Add version checks** to startup scripts
9. **Add CI job** to verify Node.js version compatibility

---

## File Checklist

### ✅ Present:
- `pyproject.toml` (Python dependencies)
- `package.json` (Node dependencies)
- `package-lock.json` (Node lock file) ✅
- `.github/workflows/ci.yml` (CI config)
- `.github/workflows/selfcheck.yml` (CI config)

### ❌ Missing:
- `requirements.txt` (pinned Python versions)
- `requirements-dev.txt` (pinned dev dependencies)
- `poetry.lock` (not needed - not using Poetry)
- `.nvmrc` (Node version file)
- `.node-version` (Node version file)
- `engines` field in `package.json`

---

## Version Summary Table

| Component | Specified | Runtime | CI | Status |
|-----------|-----------|---------|----|----|
| **Python** | >=3.11 | 3.13.2 | 3.11, 3.12 | ⚠️ Mismatch |
| **Node.js** | Not specified | v22.14.0 | Not tested | ⚠️ Missing |
| **Python deps** | >= ranges | N/A | Installed from pyproject | ⚠️ Not pinned |
| **Node deps** | ^ ranges | N/A | N/A | ✅ Pinned in lock |

---

**Report Generated**: 2024-12-27
**Analysis Complete**: ✅

