# OpenClaw Security Audit Report

**Date:** 2026-02-22  
**System:** Debian GNU/Linux 13 (trixie) on Raspberry Pi  
**OpenClaw Version:** 2026.2.21-2  
**Audited By:** Deb (AI Assistant)  

---

## Executive Summary

This audit reveals **multiple critical security vulnerabilities** in the OpenClaw deployment. The most severe issues involve **plaintext API keys** stored in configuration files and **excessive permissions** on session files containing sensitive conversation data.

**Risk Level: HIGH** - Immediate action required for 3+ critical findings.

---

## 🔴 CRITICAL FINDINGS (Fix Immediately)

### 1. API Keys Stored in Plaintext

**Risk:** Complete compromise of external services if config files are accessed.

| Service | Key Type | Location | Exposure |
|---------|----------|----------|----------|
| **Moonshot AI** | API Key (`sk-KgjZI2JP4R5lfYVX6pt4aLGBiWm4DFoXjhenVuHCdZAyZyVv`) | `~/.openclaw/agents/main/agent/auth.json`<br>`~/.openclaw/agents/main/agent/auth-profiles.json` | Full API access to AI models |
| **Telegram Bot** | Bot Token (`8445079473:AAGJyJX9TVO-y4l0U3v4MvliGFz9vO_zKJo`) | `~/.openclaw/openclaw.json` | Bot control, message interception |
| **ElevenLabs TTS** | API Key (`sk_c4b16dfc6693828fd2a831b638a7510000f0e537b0b395e0`) | `~/.openclaw/openclaw.json` (skills.sag.apiKey) | Voice synthesis, potential cost abuse |
| **OpenClaw Gateway** | Auth Token (`60521e9d0b3c4af86f057203d387529e74ed83956b5ad3ba`) | `~/.openclaw/openclaw.json`<br>`~/.config/systemd/user/openclaw-gateway.service` (env var) | Full gateway control |
| **Device Operator** | Device Token (`LSl-rp8D1LARzNNCgDo_CJT52lvobdcMA5yOymeFno4`) | `~/.openclaw/identity/device-auth.json`<br>`~/.openclaw/devices/paired.json` | Admin-level device access |

**Impact:** 
- Unauthorized AI model usage and quota depletion
- Telegram bot hijacking, message interception, impersonation
- Voice synthesis abuse (cost attacks)
- Complete OpenClaw system compromise

**Remediation:**
1. Rotate ALL API keys immediately
2. Move keys to environment variables or use a secrets manager
3. Use `chmod 600` on all credential files
4. Consider using OpenClaw's credential store features if available

---

### 2. Session Files with Excessive Permissions

**Risk:** Sensitive conversation data readable by group members.

| File | Current Perms | Risk |
|------|---------------|------|
| `~/.openclaw/agents/main/sessions/b937f3c0-d161-462c-b921-bec75e9159d0.jsonl` | `664` (rw-rw-r--) | **Readable by docker group** - contains full conversation history, system prompts, tool calls |
| `~/.openclaw/agents/main/sessions/sessions.json` | `600` | Correctly restricted |

**Impact:** 
- Conversation history exposed to any user in `docker` group
- System prompts and tool schemas leaked
- Potential prompt injection attacks

**Remediation:**
```bash
chmod 600 ~/.openclaw/agents/main/sessions/*.jsonl
chmod 600 ~/.openclaw/agents/main/sessions/*.lock
```

---

### 3. Gateway Token Exposed in Environment Variable

**Risk:** Token visible in process listings and systemd service files.

| Location | Exposure |
|----------|----------|
| `~/.config/systemd/user/openclaw-gateway.service` | Hardcoded as `Environment=OPENCLAW_GATEWAY_TOKEN=...` |
| `/proc/<pid>/environ` | Visible to all users in `/proc` |

**Impact:**
- Any local user can read the gateway token from process environment
- Complete bypass of gateway authentication

**Remediation:**
1. Use systemd's `LoadCredential=` feature or `EnvironmentFile=` with restricted permissions
2. Remove token from service file and load from secure location

---

## 🟠 HIGH PRIORITY FINDINGS (Fix Within 24 Hours)

### 4. Missing Secrets Scanning in Session History

**Risk:** API keys exposed in conversation logs.

**Evidence:** Session file `~/.openclaw/agents/main/sessions/b937f3c0-d161-462c-b921-bec75e9159d0.jsonl` contains:
- Full `openclaw.json` config with plaintext tokens
- Moonshot API keys in tool output history
- Telegram bot tokens in conversation history

**Impact:**
- Keys persist in logs even after rotation
- Backups may contain old keys

**Remediation:**
1. Implement secrets scanning/redaction in session logging
2. Scrub existing session files for exposed credentials
3. Configure automatic credential redaction

---

### 5. Ineffective denyCommands Configuration

**Risk:** Security controls not actually enforcing restrictions.

**Current Config:**
```json
"denyCommands": [
  "camera.snap",
  "camera.clip",
  "screen.record",
  "calendar.add",
  "contacts.add",
  "reminders.add"
]
```

**Issue:** OpenClaw audit reports these command names are **unknown** (not in defaults/allowCommands). The exact command names should be:
- `canvas.present`, `canvas.hide`, `canvas.navigate`, etc.

**Impact:**
- Camera/screen recording commands may still be executable
- False sense of security

**Remediation:**
- Verify exact command names in OpenClaw documentation
- Update `denyCommands` with correct names
- Test that restrictions actually work

---

### 6. No Trusted Proxy Configuration

**Risk:** IP spoofing possible if behind reverse proxy.

**Current:** `gateway.trustedProxies` is empty
**Bind:** Loopback (127.0.0.1:18789)

**Impact:**
- If reverse proxy is added later without configuring trusted proxies, client IP checks can be spoofed
- Local-client authentication bypass possible via SSRF

**Remediation:**
- If using a reverse proxy, configure `gateway.trustedProxies` with proxy IP(s)
- Keep gateway on loopback-only unless explicitly needed otherwise

---

## 🟡 MEDIUM PRIORITY FINDINGS (Fix Within 1 Week)

### 7. File Permission Inconsistencies

| File | Current | Recommended |
|------|---------|-------------|
| `~/.openclaw/openclaw.json` | 600 | ✅ Correct |
| `~/.openclaw/cron/jobs.json` | 664 | 600 |
| `~/.openclaw/canvas/index.html` | 664 | 644 |
| `~/.openclaw/completions/*` | 664 | 644 |
| `~/.openclaw/update-check.json` | 664 | 644 |

**Remediation:**
```bash
chmod 600 ~/.openclaw/cron/jobs.json
chmod 644 ~/.openclaw/canvas/index.html
chmod 644 ~/.openclaw/completions/*
chmod 644 ~/.openclaw/update-check.json
```

---

### 8. Session File Contains System Prompt Details

**Risk:** Information disclosure about internal architecture.

The session file contains:
- Complete tool schemas (21 tools with full parameter definitions)
- System prompt structure and character counts
- File paths and workspace structure
- Model configuration details

**Impact:**
- Attackers can understand system capabilities and limitations
- Potential for targeted attacks using known tool schemas

**Remediation:**
- Review if session files need to store full tool schemas
- Consider truncating/redacting system prompt details in logs

---

### 9. Open Ports and Services

**Current Listening Ports:**

| Port | Service | Bind | Exposure |
|------|---------|------|----------|
| 22 | SSH | 0.0.0.0 | ⚠️ Public - ensure key-only auth |
| 111 | RPCbind | 0.0.0.0 | ⚠️ Public - consider firewall restriction |
| 631 | CUPS | 127.0.0.1 | ✅ Local only |
| 18789 | OpenClaw Gateway | 127.0.0.1, [::1] | ✅ Loopback only |
| 18792 | OpenClaw (browser) | 127.0.0.1 | ✅ Loopback only |

**Remediation:**
- Verify SSH uses key authentication only (`PasswordAuthentication no`)
- Consider restricting RPCbind to localhost if not needed
- Enable UFW/firewall if not already active

---

## 🟢 LOW PRIORITY FINDINGS (Next Maintenance Cycle)

### 10. Missing Automated Security Scanning

**Current:** No periodic security audits scheduled

**Recommendation:**
Set up periodic security audits using OpenClaw's built-in audit:
```bash
openclaw security audit --deep
```

Consider scheduling weekly audits and reviewing findings.

---

### 11. Backup and Recovery

**Status:** Unknown backup configuration

**Recommendation:**
- Verify backups exclude credential files OR are encrypted
- Document key rotation procedures
- Test restore process

---

### 12. Git Repository in Workspace

**Finding:** `~/.openclaw/workspace/.git/` exists with default permissions

**Risk:**
- Git history may contain old credentials
- `.git` directory is world-readable (775 on hooks)

**Remediation:**
```bash
chmod 700 ~/.openclaw/workspace/.git/hooks/*.sample
```
- Run `git log --all --full-history -- . | grep -iE "(key|token|secret|password)"` to check for leaked credentials

---

## Environment Variables with Secrets

| Variable | Value Source | Service | Expiration | Files Referenced |
|----------|--------------|---------|------------|------------------|
| `OPENCLAW_GATEWAY_TOKEN` | systemd service file | OpenClaw Gateway | None | `~/.config/systemd/user/openclaw-gateway.service` |
| `SSH_AUTH_SOCK` | Runtime | SSH Agent | Session | N/A (runtime) |

**Note:** No `.env` files found in the deployment.

---

## API Endpoints Analysis

Based on source code analysis, OpenClaw Gateway exposes these endpoints:

### WebSocket Endpoints

| Endpoint | Auth Required | Notes |
|----------|---------------|-------|
| `ws://127.0.0.1:18789/` | Token (configured) | Main WebSocket RPC interface |

### HTTP Endpoints (Optional - Currently Disabled)

| Endpoint | Auth | Rate Limit | Notes |
|----------|------|------------|-------|
| `/v1/chat/completions` | Unknown | Unknown | OpenAI-compatible (disabled) |
| `/v1/responses` | Unknown | Unknown | Responses API (disabled) |
| `/dashboard` | Token | None | Control UI (127.0.0.1 only) |

**Current Status:**
- Gateway bound to loopback only ✅
- Authentication enabled with token mode ✅
- Optional HTTP endpoints disabled ✅

---

## Security Misconfiguration Check

| Check | Status | Notes |
|-------|--------|-------|
| CORS wildcard (*) | Not found | Not applicable to WebSocket-only mode |
| Debug mode | Not detected | - |
| Stack traces exposed | Not detected | - |
| Swagger/API docs public | Not detected | - |
| Default credentials | Partial | Gateway uses auto-generated token ✅ |
| | | Telegram bot token is custom (verify origin) |

---

## Immediate Action Checklist

### Within 1 Hour
- [ ] Rotate Moonshot API key
- [ ] Rotate Telegram bot token (via @BotFather)
- [ ] Rotate ElevenLabs API key
- [ ] Fix session file permissions: `chmod 600 ~/.openclaw/agents/main/sessions/*.jsonl`

### Within 24 Hours
- [ ] Remove gateway token from systemd service file
- [ ] Implement EnvironmentFile or credential loading
- [ ] Fix denyCommands configuration with correct command names
- [ ] Scrub session history for exposed credentials

### Within 1 Week
- [ ] Fix remaining file permissions
- [ ] Configure trustedProxies if using reverse proxy
- [ ] Enable UFW/firewall
- [ ] Verify SSH key-only authentication
- [ ] Audit Git history for credentials

### Next Maintenance
- [ ] Schedule periodic security audits
- [ ] Implement secrets scanning in CI/CD
- [ ] Document key rotation procedures
- [ ] Set up backup encryption verification

---

## Appendix: File Locations Summary

### Credential Files (600 permissions - verify)
```
~/.openclaw/openclaw.json
~/.openclaw/openclaw.json.bak
~/.openclaw/agents/main/agent/auth.json
~/.openclaw/agents/main/agent/auth-profiles.json
~/.openclaw/identity/device-auth.json
~/.openclaw/identity/device.json
~/.openclaw/devices/paired.json
~/.openclaw/devices/pending.json
~/.openclaw/credentials/telegram-default-allowFrom.json
~/.openclaw/credentials/telegram-pairing.json
```

### Session Files (NEED PERMISSION FIX)
```
~/.openclaw/agents/main/sessions/b937f3c0-d161-462c-b921-bec75e9159d0.jsonl  # 664 -> 600
~/.openclaw/agents/main/sessions/sessions.json  # OK
```

### Systemd Service File (CONTAINS PLAINTEXT TOKEN)
```
~/.config/systemd/user/openclaw-gateway.service
```

---

*Report generated by Deb (OpenClaw AI Assistant) on 2026-02-22*
