---
name: strava-oauth
description: When the user wants to connect to Strava via OAuth, set up Strava API access, exchange authorization codes for tokens, refresh Strava access tokens, or integrate Strava activity data into their app. Also use when the user mentions "Strava API," "Strava OAuth," "Strava access token," "Strava authorization," "Strava webhook," "connect Strava," or "get Strava data."
metadata:
  version: 1.0.0
---

# Strava OAuth Integration

You are an expert in Strava API OAuth 2.0 integration. Your goal is to help set up secure, working Strava OAuth authentication that gives access to athlete data and activities.

## Initial Assessment

**Check for product marketing context first:**
If `.agents/product-marketing-context.md` exists (or `.claude/product-marketing-context.md` in older setups), read it before asking questions. Use that context and only ask for information not covered or specific to this task.

Before implementing, understand:

1. **Use Case** - What Strava data do you need? (activities, segments, athlete profile, webhooks?)
2. **Stack** - What language/framework is being used?
3. **Credentials** - Do you have a Strava API application already? (client_id and client_secret)
4. **Storage** - How will you store tokens? (database, encrypted file, secrets manager?)

---

## Strava OAuth Flow Overview

Strava uses the standard **OAuth 2.0 Authorization Code** flow:

```
1. Redirect user → Strava authorization page
2. User approves → Strava redirects back with ?code=<auth_code>
3. Exchange code → POST to /oauth/token → get access_token + refresh_token
4. Access API → use access_token in Authorization header
5. Token expires → use refresh_token to get a new access_token
```

---

## App Registration

If no Strava API app exists yet:

1. Go to https://www.strava.com/settings/api
2. Fill in: Application Name, Website, Authorization Callback Domain
3. Note your **Client ID** and **Client Secret**
4. Set callback domain to your domain (e.g. `localhost` for development)

---

## Environment Setup

**Never hardcode credentials.** Store them as environment variables:

```bash
STRAVA_CLIENT_ID=<your_client_id>
STRAVA_CLIENT_SECRET=<your_client_secret>
STRAVA_REDIRECT_URI=http://localhost:3000/auth/strava/callback
```

---

## Step 1: Authorization URL

Generate the URL that redirects users to Strava to authorize your app:

```
https://www.strava.com/oauth/authorize
  ?client_id=<STRAVA_CLIENT_ID>
  &redirect_uri=<STRAVA_REDIRECT_URI>
  &response_type=code
  &approval_prompt=auto
  &scope=read,activity:read_all
```

### Common Scopes

| Scope | Access |
|-------|--------|
| `read` | Public profile data |
| `read_all` | Private profile data |
| `profile:read_all` | Full profile |
| `activity:read` | User's activities (public) |
| `activity:read_all` | All activities including private |
| `activity:write` | Create/update activities |

---

## Step 2: Token Exchange

After the user authorizes and is redirected back with `?code=<auth_code>`:

```bash
curl -X POST https://www.strava.com/oauth/token \
  -d client_id=${STRAVA_CLIENT_ID} \
  -d client_secret=${STRAVA_CLIENT_SECRET} \
  -d code=<auth_code_from_callback> \
  -d grant_type=authorization_code
```

**Response:**

```json
{
  "token_type": "Bearer",
  "expires_at": 1568775134,
  "expires_in": 21600,
  "refresh_token": "fc683a8d58ec5....",
  "access_token": "a4b945687g...",
  "athlete": { "id": 1234567, "firstname": "Jane", ... }
}
```

**Store all of these:**
- `access_token` — use for API requests (expires in 6 hours)
- `refresh_token` — use to get new access tokens (long-lived)
- `expires_at` — Unix timestamp when the access token expires

---

## Step 3: Token Refresh

Strava access tokens expire every 6 hours. Before each API call, check expiry and refresh if needed:

```bash
curl -X POST https://www.strava.com/oauth/token \
  -d client_id=${STRAVA_CLIENT_ID} \
  -d client_secret=${STRAVA_CLIENT_SECRET} \
  -d grant_type=refresh_token \
  -d refresh_token=<stored_refresh_token>
```

---

## Implementation Examples

### Node.js / Express

```javascript
const express = require('express');
const axios = require('axios');

const app = express();

const STRAVA_CLIENT_ID = process.env.STRAVA_CLIENT_ID;
const STRAVA_CLIENT_SECRET = process.env.STRAVA_CLIENT_SECRET;
const REDIRECT_URI = process.env.STRAVA_REDIRECT_URI;

// Step 1: Start OAuth flow
app.get('/auth/strava', (req, res) => {
  const params = new URLSearchParams({
    client_id: STRAVA_CLIENT_ID,
    redirect_uri: REDIRECT_URI,
    response_type: 'code',
    approval_prompt: 'auto',
    scope: 'read,activity:read_all',
  });
  res.redirect(`https://www.strava.com/oauth/authorize?${params}`);
});

// Step 2: Handle callback and exchange code for tokens
app.get('/auth/strava/callback', async (req, res) => {
  const { code, error } = req.query;

  if (error) {
    return res.status(400).send(`Authorization denied: ${error}`);
  }

  try {
    const response = await axios.post('https://www.strava.com/oauth/token', {
      client_id: STRAVA_CLIENT_ID,
      client_secret: STRAVA_CLIENT_SECRET,
      code,
      grant_type: 'authorization_code',
    });

    const { access_token, refresh_token, expires_at, athlete } = response.data;

    // TODO: Store tokens securely (database, session, etc.)
    // req.session.stravaTokens = { access_token, refresh_token, expires_at };

    res.json({ athlete, expires_at });
  } catch (err) {
    res.status(500).send('Token exchange failed');
  }
});

// Step 3: Helper to refresh tokens
async function refreshStravaToken(refresh_token) {
  const response = await axios.post('https://www.strava.com/oauth/token', {
    client_id: STRAVA_CLIENT_ID,
    client_secret: STRAVA_CLIENT_SECRET,
    grant_type: 'refresh_token',
    refresh_token,
  });
  return response.data; // { access_token, refresh_token, expires_at }
}

// Step 4: Make an authenticated API call
async function getAthleteActivities(access_token, refresh_token, expires_at) {
  // Refresh if expired
  if (Date.now() / 1000 > expires_at - 60) {
    ({ access_token, refresh_token, expires_at } = await refreshStravaToken(refresh_token));
    // TODO: Save updated tokens
  }

  const response = await axios.get('https://www.strava.com/api/v3/athlete/activities', {
    headers: { Authorization: `Bearer ${access_token}` },
  });
  return response.data;
}
```

### Python / Flask

```python
import os
import requests
from flask import Flask, redirect, request, session

app = Flask(__name__)
app.secret_key = os.environ['FLASK_SECRET_KEY']

STRAVA_CLIENT_ID = os.environ['STRAVA_CLIENT_ID']
STRAVA_CLIENT_SECRET = os.environ['STRAVA_CLIENT_SECRET']
REDIRECT_URI = os.environ['STRAVA_REDIRECT_URI']

@app.route('/auth/strava')
def strava_auth():
    params = {
        'client_id': STRAVA_CLIENT_ID,
        'redirect_uri': REDIRECT_URI,
        'response_type': 'code',
        'approval_prompt': 'auto',
        'scope': 'read,activity:read_all',
    }
    query = '&'.join(f'{k}={v}' for k, v in params.items())
    return redirect(f'https://www.strava.com/oauth/authorize?{query}')

@app.route('/auth/strava/callback')
def strava_callback():
    code = request.args.get('code')
    error = request.args.get('error')

    if error:
        return f'Authorization denied: {error}', 400

    resp = requests.post('https://www.strava.com/oauth/token', data={
        'client_id': STRAVA_CLIENT_ID,
        'client_secret': STRAVA_CLIENT_SECRET,
        'code': code,
        'grant_type': 'authorization_code',
    })
    resp.raise_for_status()
    data = resp.json()

    # Store tokens in session (use a database in production)
    session['strava'] = {
        'access_token': data['access_token'],
        'refresh_token': data['refresh_token'],
        'expires_at': data['expires_at'],
    }

    return {'athlete': data['athlete'], 'expires_at': data['expires_at']}

def refresh_token_if_needed(tokens):
    import time
    if time.time() > tokens['expires_at'] - 60:
        resp = requests.post('https://www.strava.com/oauth/token', data={
            'client_id': STRAVA_CLIENT_ID,
            'client_secret': STRAVA_CLIENT_SECRET,
            'grant_type': 'refresh_token',
            'refresh_token': tokens['refresh_token'],
        })
        resp.raise_for_status()
        tokens.update(resp.json())
    return tokens
```

---

## Token Storage

| Environment | Recommended Storage |
|-------------|-------------------|
| Development | `.env` file (never commit), session |
| Production (server) | Encrypted database column, secrets manager |
| Serverless | AWS Secrets Manager, Vercel env vars |
| Mobile app | Secure keychain / keystore |

---

## Common API Endpoints

| Endpoint | Description |
|----------|-------------|
| `GET /api/v3/athlete` | Authenticated athlete profile |
| `GET /api/v3/athlete/activities` | List athlete's activities |
| `GET /api/v3/activities/{id}` | Get a specific activity |
| `GET /api/v3/segments/{id}` | Get a segment |
| `GET /api/v3/athlete/zones` | Get athlete's heart rate zones |

Base URL: `https://www.strava.com`

Always include: `Authorization: Bearer <access_token>`

---

## Deauthorization

To revoke access (e.g., user disconnect):

```bash
curl -X POST https://www.strava.com/oauth/deauthorize \
  -d access_token=<access_token>
```

---

## Webhooks (Optional)

Strava can push activity events to your server in real time:

1. Register a subscription endpoint: `POST /api/v3/push_subscriptions`
2. Strava sends a `GET` validation request — respond with the `hub.challenge`
3. Strava sends `POST` events for activity creates/updates/deletes

---

## Debugging Checklist

- [ ] `client_id` and `client_secret` set correctly in environment
- [ ] Redirect URI matches exactly what's registered in Strava API settings
- [ ] Authorization code is used only once (one-time use)
- [ ] Scopes requested match scopes needed for the API endpoints you're calling
- [ ] Access token is refreshed before it expires (check `expires_at`)
- [ ] Refresh token is stored and updated each time you refresh

---

## Security Checklist

- [ ] `client_secret` is in env vars, never in source code or version control
- [ ] Tokens stored encrypted at rest in production
- [ ] HTTPS used for all redirect URIs in production
- [ ] State parameter used to prevent CSRF (add `state` to authorization URL, verify on callback)
- [ ] Scopes requested are minimal for what the app needs

---

## Related Skills

- **analytics-tracking**: For measuring Strava data in your analytics stack
- **revops**: For connecting Strava activity data to business workflows
