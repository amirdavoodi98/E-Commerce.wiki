## Price Average Endpoint

### Create Price Average Evaluation With Postal Code
- **URL**: `/api/v1/price-evaluation/postal-code/`
- **Method**: POST
- **Required Headers**: 
  - `X-API-KEY`: Unique API key
  - `Authorization`: Bearer JWT token
- **Request Payload**:
  ```json
  {
    "postal-code": "<postal-code>" : int
  }
  ```

### Response Structure
```json
{
  "status": "success/error",
  "data": {
    "postalcode": input-postal-code : int,
    "average_price": result-average-price : int,
    "metadata": {}
  },
  "error": {}
}
```

### Curl Example
```bash
curl -X 'POST' \
  'https://api.propision.com/api/v1/price-evaluation/postal-code/' \
  -H 'accept: application/json' \
  -H 'X-API-KEY: <your-api-key>' \
  -H 'Authorization: Bearer <your-jwt>' \
  -H 'Content-Type: application/json' \
  -d '{
  "postal_code": 14138
}'
```


## Authentication Requirements
- All endpoints require `X-API-KEY` header
- Price average evaluation postal code endpoint needs additional JWT token

## Error Handling
- Check `error` object in response for detailed error information
- Ensure valid API key and JWT token for successful requests
- Ensure the postal code is five digits and is for the city of Tehran.

## Best Practices
1. Always include API key in requests
2. Keep JWT token secure
3. Refresh token before expiration
4. Handle potential error scenarios gracefully