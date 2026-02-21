# Authentication

The integration uses Bosch SingleKey ID for authentication. Since the HomeCom Easy API uses a mobile app OAuth flow, you need to manually extract an authorization code from your browser.

## Step-by-Step Guide

### 1. Open the Authorization URL

Open the following URL in your browser (a private/incognito window is recommended to avoid session conflicts):

```
https://singlekey-id.com/auth/connect/authorize?state=nKqS17oMAxqUsQpMznajIr&nonce=5yPvyTqMS3iPb4c8RfGJg1&code_challenge=Fc6eY3uMBJkFqa4VqcULuLuKC5Do70XMw7oa_Pxafw0&redirect_uri=com.bosch.tt.dashtt.pointt://app/login&client_id=762162C0-FA2D-4540-AE66-6489F189FADC&response_type=code&prompt=login&scope=openid+email+profile+offline_access+pointt.gateway.claiming+pointt.gateway.removal+pointt.gateway.list+pointt.gateway.users+pointt.gateway.resource.dashapp+pointt.castt.flow.token-exchange+bacon+hcc.tariff.read&code_challenge_method=S256&style_id=tt_bsch
```

### 2. Open Developer Tools

Before logging in, open your browser's developer tools:

- Press `F12` or right-click anywhere on the page and select **Inspect**
- Navigate to the **Network** tab
- Make sure recording is active (red dot should be visible)

### 3. Log In

- Enter your **SingleKey ID username and password**
- Complete any CAPTCHA if prompted
- Wait for the login to process

After login, the browser will attempt to redirect to a URI scheme (`com.bosch.tt.dashtt.pointt://...`) that your browser cannot handle. **This is expected** -- you will see an error page or the browser will show a "cannot open" message.

### 4. Extract the Authorization Code

In the **Network** tab of developer tools:

1. Look for a request to the redirect URI containing `com.bosch.tt.dashtt.pointt://app/login`
2. You can filter requests by searching for `code=` to find it quickly
3. The URL will look like:
   ```
   com.bosch.tt.dashtt.pointt://app/login?code=3d7a2ff1f39e4d509e83012b45e7abcd-1&state=...
   ```
4. Copy **only** the value of the `code` parameter (the part after `code=` and before `&`)
5. The code should end in `-1`

**Example code:** `3d7a2ff1f39e4d509e83012b45e7abcd-1`

### 5. Enter the Code in Home Assistant

1. In the Home Assistant integration setup, you will be prompted for:
   - **Step 1 (User):** Your SingleKey ID username
   - **Step 2 (Browser):** The authorization code you just extracted
2. Paste the code and submit
3. The integration will exchange the code for access and refresh tokens

### 6. Select Devices

After successful authentication, the integration will display a list of devices found on your account. Toggle the devices you want to manage and submit.

## Token Management

- The integration automatically manages token refresh
- Tokens are persisted in the config entry and survive restarts
- If tokens expire and cannot be refreshed, you will be prompted to re-authenticate
- Re-authentication uses the same browser-based flow

## Tips

- Use a **private/incognito window** to avoid session conflicts with existing Bosch logins
- If you cannot find the network request, try filtering by `redirect_uri` or searching for `code=`
- The authorization code is single-use and expires quickly -- complete the setup promptly after obtaining it
- If authentication fails, try generating a new code
