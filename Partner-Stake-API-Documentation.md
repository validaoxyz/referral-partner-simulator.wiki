
> ⚠️ **Security Warning**  
> The API key must be stored and used securely on your server-side application only. Never expose the API key in client-side code or public repositories. All requests to this endpoint should be made from your server to prevent key exposure and unauthorized usage.


## Base URLs

- Production: https://app.validao.xyz
- Test/Staging: https://theteststakingapp.validao.xyz


## Endpoint
- Path: /api/partner/stake
- Method: POST
- Authentication: Required (Partner API Key)


## Headers

- `Authorization`: Partner API key (required)


## Query Parameters
- `referralCode`: The referral code associated with the staking transaction (required)


## Request Body
```jsonc
{
  "chainId": "string",          // Chain identifier (required)
  "delegatorAddress": "string", // Address of the delegator (required)
  "delegatedAmount": number,    // Amount being delegated (must be > 0)
  "transactionId": "string"     // Optional transaction identifier
}
```


## Response


### Success Response

- **Code**: 200

- **Content**:
```json
{
  "success": 200
}
```


### Error Responses

- 400 Bad Request: Returned when:
  - Missing or invalid referral code
  - Invalid request body
  - Invalid chain ID
  - Chain doesn't support transaction persistence (for example Cosmos chains)
  - Referral code doesn't match any referrer
- 405 Method Not Allowed: When using any HTTP method other than POST
- 401 Unauthorized: When the API key is missing or invalid


## Example Requests


### Production


#### Using cURL
```bash
curl -X POST \
  'https://app.validao.xyz/api/partner/stake?referralCode=ABC123' \
  -H 'Authorization: YOUR_API_KEY' \
  -H 'Content-Type: application/json' \
  -d '{
    "chainId": "hyperliquid",
    "delegatorAddress": "0x123",
    "delegatedAmount": 1000000,
    "transactionId": "TX123"
  }'
```

const data = {
  chainId: "hyperliquid",
  delegatorAddress: "0x123",
  delegatedAmount: 1000000,
  transactionId: "TX123"
};

fetch('https://app.validao.xyz/api/partner/stake?referralCode=ABC123', {
  method: 'POST',
  headers: {
    'Authorization': 'YOUR_API_KEY',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify(data)
})
.then(response => response.json())
.then(data => console.log(data))
.catch(error => console.error('Error:', error));



### Test/Staging

#### Using cURL
```bash
curl -X POST \
  'https://theteststakingapp.validao.xyz/api/partner/stake?referralCode=ABC123' \
  -H 'Authorization: YOUR_API_KEY' \
  -H 'Content-Type: application/json' \
  -d '{
    "chainId": "hyperliquid",
    "delegatorAddress": "0x123",
    "delegatedAmount": 1000000,
    "transactionId": "TX123"
  }'
```


#### Using JavaScript Fetch
```javascript
const data = {
  chainId: "hyperliquid",
  delegatorAddress: "0x123",
  delegatedAmount: 1000000,
  transactionId: "TX123"
};

fetch('https://theteststakingapp.validao.xyz/api/partner/stake?referralCode=ABC123', {
  method: 'POST',
  headers: {
    'Authorization': 'YOUR_API_KEY',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify(data)
})
.then(response => response.json())
.then(data => console.log(data))
.catch(error => console.error('Error:', error));
```

## Notes

- The `delegatedAmount` will be coerced to a number if provided as a string. 
- The `transactionId` is optional and will default to an empty string if not provided
- The endpoint will create or find an existing delegator based on the chain ID and delegator address
- The transaction will be stored with the current chain height and timestamp
- All stored transactions are initially marked as unverified (later there is a verification process that ensure the transactions indeed exist)