# Gemini API Key Manager - Specification

## Project Overview
- **Project Name**: Gemini Key Manager
- **Type**: Web Application (Node.js + Express + HTML/CSS/JS)
- **Core Functionality**: Dashboard to manage multiple Google Gemini API keys, track usage, remaining quotas, and cooldown times
- **Target Users**: Developers using Gemini Studio/API with multiple accounts

## Functionality Specification

### Core Features
1. **API Key Management**
   - Add new Gemini API keys with a label/name
   - Remove existing keys
   - List all connected keys with their status

2. **Usage Monitoring**
   - Display tokens consumed per API key
   - Show remaining quota (requests/tokens left)
   - Show cooldown/rate limit status and remaining time
   - Auto-refresh every 30 seconds

3. **Gemini API Integration**
   - Query Google's `v1beta/models` endpoint to check usage
   - Track rate limits from response headers
   - Handle authentication errors gracefully

### Data Model
```
Account:
  - id: string (UUID)
  - name: string (user-defined label)
  - apiKey: string (Google API key)
  - addedAt: timestamp
  - lastChecked: timestamp
  - usage: { promptTokens: number, completionTokens: number, totalTokens: number }
  - quota: { remaining: number, limit: number }
  - cooldown: { active: boolean, resetTime: timestamp }
```

### API Endpoints
- `GET /api/accounts` - List all accounts
- `POST /api/accounts` - Add new account
- `DELETE /api/accounts/:id` - Remove account
- `POST /api/accounts/:id/refresh` - Refresh usage data for specific account
- `POST /api/accounts/refresh-all` - Refresh all accounts

## UI/UX Specification

### Layout Structure
- **Header**: App title + "Add Account" button
- **Main Content**: Grid of account cards
- **Modal**: Add account form

### Visual Design
- **Color Palette**:
  - Background: `#0a0a0f` (dark)
  - Card Background: `#12121a`
  - Primary Accent: `#00d4aa` (teal)
  - Secondary: `#6366f1` (indigo)
  - Warning: `#f59e0b` (amber)
  - Error: `#ef4444` (red)
  - Text Primary: `#f8fafc`
  - Text Secondary: `#94a3b8`

- **Typography**:
  - Font: "JetBrains Mono", monospace for data
  - Headings: "Outfit", sans-serif

- **Card Design**:
  - Rounded corners (12px)
  - Subtle glow on hover
  - Status indicator (green = active, amber = cooldown, red = error)

### Components
1. **Account Card**
   - Account name/label
   - API key (masked, first few chars visible)
   - Usage bar (tokens used)
   - Quota remaining
   - Cooldown timer (if applicable)
   - Refresh button
   - Delete button

2. **Add Account Modal**
   - Input: Account name
   - Input: API key
   - Save/Cancel buttons

3. **Status Badge**
   - Active (green pulse)
   - Cooldown (amber)
   - Error (red)
   - Loading (spinning)

## Acceptance Criteria
1. User can add multiple API keys with custom labels
2. User can view usage stats for each key
3. User can see cooldown timers when rate limited
4. User can manually refresh any account
5. Auto-refresh happens every 30 seconds
6. Data persists in localStorage (no database needed)
7. Error handling for invalid keys
