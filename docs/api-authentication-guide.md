# Receipt of Waste - API Authentication Guide

To use the Receipt API, you must first obtain an OAuth access token.

After completing the [registration process](api-register-as-a-software-provider.md), you will receive the following credentials from the Digital Waste Tracking service team:

<ul>
<li> Client ID</li>
<li> Client Secret</li>
</ul>


These credentials are used to request an access token from the OAuth service.

## Authentication process

This process involves two steps: 
<ol>
<li> Use your Client ID and Client Secret to request an access token.</li>
<li> Include the access token in API requests using the Bearer authentication scheme.</li>
</ol>

<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mermaid Diagram Example</title>
    <!-- Load Mermaid from CDN -->
    <script type="module">
        import mermaid from "https://cdn.jsdelivr.net/npm/mermaid@10/dist/mermaid.esm.min.mjs";
        // Initialize Mermaid
        mermaid.initialize({ startOnLoad: true });
    </script>
</head>
<body>
    <h2>Authentication sequence diagram</h2>
    <div class="mermaid">

 sequenceDiagram
    participant Third Party Software
    participant OAuth
    participant Receipt API
    Third Party Software->>OAuth: Client ID + Secret
    OAuth-->>Third Party Software: Bearer Token
    Third Party Software->>Receipt API: POST Receipt API + Bearer Token
    Receipt API -->>Third Party Software: Result of Waste Movement Request (Success/Failure)
    </div>
</body>
</html>

## Step 1: Request an access token<br>

Send a POST request to the OAuth service.

```python
import requests  #use requests library
import base64 
def get_cognito_token(client_id, client_secret, token_url): # your clientID, Client Secret and OAuth URL
    client_credentials = f"{client_id}:{client_secret}"
    encoded_credentials = base64.b64encode(client_credentials.encode()).decode() 
    headers = { "Authorization": f"Basic {encoded_credentials}", "Content-Type": "application/x-www-form-urlencoded" }
    payload = { "grant_type": "client_credentials", "client_id": client_id, "client_secret": client_secret, }
    response = requests.post(f"{token_url}/oauth2/token", headers=headers, data=payload) 
    response.raise_for_status() 
    token_response = response.json() 
    return token_response["access_token"]
```

### cURL example

```code
curl --request POST \
  --url "https://YOUR-OAUTH-URL/oauth2/token" \
  --user "$CLIENTID:$CLIENTSECRET" \
  --header "Content-Type: application/x-www-form-urlencoded" \
  --data "grant_type=client_credentials"
```

### Successful response

```json
{
  "access_token": "eyJraWQiOiJ...",
  "expires_in": 3600,
  "token_type": "Bearer"
}
```

The `expires_in` value indicates how long the access token remains valid, in seconds. In the example above, the access token remains valid for 3,600 seconds (60 minutes). Applications should continue using the same access token until it expires.

## Reuse your access token

Request an access token once, then reuse it for every API request until it’s about to expire. Do not request a new token for each API request. A successful response includes `expires_in`, which tells you how many seconds the token is valid for. 

```code
Client ID + Client Secret
            ↓
     Access Token
            ↓
     API Request 1
            ↓
     API Request 2
            ↓
     API Request 3
            ↓
      Token Expires
            ↓
    Request New Token
```

Get a new token when:
<ul>
<li> The token is close to expiring</li>
<li> An API request returns a 401 Unauthorized response</li>
</ul>

Reusing your token means fewer requests, because you’re not sending an extra request to the token service each time. It also stops your software being throttled, because the token service may limit how many token requests it accepts.


## Step 2: Call the Receipt API

Include the access token in the Authorization header.

```python
import requests 
def make_api_request(access_token, api_url): # your access token and the api url here
    headers = { "Authorization": f"Bearer {access_token}" } 
    response = requests.get(api_url, headers=headers)
    response.raise_for_status() 
    return response.json() 
```


## What is the OAuth login URL for my API?

```code
Production: https://waste-movement-external-api-75ee2.auth.eu-west-2.amazoncognito.com

Test: https://waste-movement-external-api-8ec5c.auth.eu-west-2.amazoncognito.com 
```

## Testing your credentials
You can verify your credentials are valid using the following cURL and Python scripts. If the scripts return an error, your credentials were entered incorrectly. If the scripts return an access token then your credentials are correct.

Two cURL and Python example scripts are provided, one each for the production and test environments.

In the cURL scripts replace `$CLIENTID` with your client ID and replace `$CLIENTSECRET` with your client secret.
In the Python scripts under `Test credentials`, replace "YOUR_CLIENT_ID" with your client ID and replace "YOUR_CLIENT_SECRET" with your client secret.

### Production Environment

```curl
curl --request POST \
--url https://waste-movement-external-api-75ee2.auth.eu-west-2.amazoncognito.com/oauth2/token \
--user "$CLIENTID:$CLIENTSECRET" \
--header "Content-Type: application/x-www-form-urlencoded" \
--data "grant_type=client_credentials"

```
<b>Note:</b> For this to work in Windows Powershell, you will need to use ‘curl.exe’ instead of ‘curl’

### Test Environment

```curl
curl --request POST \
--url https://waste-movement-external-api-8ec5c.auth.eu-west-2.amazoncognito.com/oauth2/token \
--user "$CLIENTID:$CLIENTSECRET" \
--header "Content-Type: application/x-www-form-urlencoded" \
--data "grant_type=client_credentials" 

```
<b>Note:</b> For this to work in Windows Powershell, you will need to use ‘curl.exe’ instead of ‘curl’ and a backtick ` instead of the backslash \ line endings.

### Python Examples

**Production Environment**

```python
import requests

def get_access_token(client_id, client_secret):
    response = requests.post("https://waste-movement-external-api-75ee2.auth.eu-west-2.amazoncognito.com/oauth2/token",
        auth=(client_id, client_secret),
        data={
            "grant_type": "client_credentials"
        }
    )

    response.raise_for_status()

    return response.json()["access_token"]


# Prod credentials
client_id = "YOUR_CLIENT_ID"
client_secret = "YOUR_CLIENT_SECRET"

try:
    access_token = get_access_token(client_id, client_secret)

    print("Authentication successful")
    print("Access Token:")
    print(access_token)

except requests.exceptions.HTTPError as e:
    print(f"Authentication failed: {e}")

except requests.exceptions.RequestException as e:
    print(f"Request failed: {e}")

```

**Test Environment**

```python
import requests

def get_access_token(client_id, client_secret):
    response = requests.post("https://waste-movement-external-api-8ec5c.auth.eu-west-2.amazoncognito.com/oauth2/token",
        auth=(client_id, client_secret),
        data={
            "grant_type": "client_credentials"
        }
    )

    response.raise_for_status()

    return response.json()["access_token"]


# Test credentials
client_id = "YOUR_CLIENT_ID"
client_secret = "YOUR_CLIENT_SECRET"

try:
    access_token = get_access_token(client_id, client_secret)

    print("Authentication successful")
    print("Access Token:")
    print(access_token)

except requests.exceptions.HTTPError as e:
    print(f"Authentication failed: {e}")

except requests.exceptions.RequestException as e:
    print(f"Request failed: {e}")

```
<br>Page last updated on December 1st 2026.
