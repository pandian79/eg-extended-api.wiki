# Getting historical data of the given metric for a component managed in eG Enterprise Suite

## Overview
This API provides extended functionality of /eg/analytics/getHistoricalData API endpoint eG Innovations but provides the output in a flat JSON format that can be used to read and pass on as input to other APIs.

## Authentication
Authentication is handled via headers. Each request must include the following headers:
- `managerurl`: The URL of the eG Manager
- `user`: Username for authentication (this api needs admin user provilege)
- `pwd`: Base64 encoded password for authentication

## Endpoints

### Group Components by External Agent
Retrieves information about components managed by eG Manager, grouped by external agent.

**Endpoint:** `/{version}/eg/analytics/getHistoricalData`

**Method:** POST

**Path Parameters:**
- `version`: API version (e.g., "7.2")

**Headers:**
- `Content-Type: application/json`
- `managerurl`: eG Manager URL
- `user`: Username - admin username
- `pwd`: Base64 encoded password

**Request Body:**
```json
{
    "timeline": "1 hour",
    "componentName": "192.168.1.2",
    "componentType": "Microsoft Windows",
    "measure": "CPU utilization",
    "test": "System Details",
    "info": "Summary"
}
```

**Example cURL Command:**
```
curl --location 'http://<eg-extended-api-server-name>:<port-number>/7.2/eg/analytics/getHistoricalData' \
--header 'managerurl: https://<eg-manager-server-name>:<port-number>' \
--header 'user: user-name' \
--header 'pwd: <base64 encoded password>' \
--header 'Content-Type: application/json' \
--data '{
    "timeline": "1 hour",
    "componentName": "192.168.1.2",
    "componentType": "Microsoft Windows",
    "measure": "CPU utilization",
    "test": "System Details",
    "info": "Summary"
}'
```


**Response:**
- **Status Code:** 200 OK
- **Content Type:** application/json
- **Body:** Array of percentile metrics

**Example Response:**
```json
[
	{
		"date": "2025-03-14T12:21:49+08:00",
		"dateObject": 1741926109000,
		"value": 5.2209
	},
	{
		"date": "2025-03-14T12:26:51+08:00",
		"dateObject": 1741926411000,
		"value": 13.5675
	},
	{
		"date": "2025-03-14T12:31:29+08:00",
		"dateObject": 1741926689000,
		"value": 6.2727
	},
	{
		"date": "2025-03-14T12:36:06+08:00",
		"dateObject": 1741926966000,
		"value": 23.9617
	},
	{
		"date": "2025-03-14T12:40:54+08:00",
		"dateObject": 1741927254000,
		"value": 2.1039
	},
	{
		"date": "2025-03-14T12:45:39+08:00",
		"dateObject": 1741927539000,
		"value": 36.9859
	},
	{
		"date": "2025-03-14T12:50:28+08:00",
		"dateObject": 1741927828000,
		"value": 8.3614
	},
	{
		"date": "2025-03-14T12:55:16+08:00",
		"dateObject": 1741928116000,
		"value": 3.6568
	},
	{
		"date": "2025-03-14T13:00:12+08:00",
		"dateObject": 1741928412000,
		"value": 2.1177
	},
	{
		"date": "2025-03-14T13:05:11+08:00",
		"dateObject": 1741928711000,
		"value": 2.6187
	},
	{
		"date": "2025-03-14T13:10:23+08:00",
		"dateObject": 1741929023000,
		"value": 1.0546
	},
	{
		"date": "2025-03-14T13:15:26+08:00",
		"dateObject": 1741929326000,
		"value": 7.8278
	},
	{
		"date": "2025-03-14T12:21:49+08:00",
		"dateObject": 1741926109000,
		"value": 8.3455
	},
	{
		"date": "2025-03-14T12:26:51+08:00",
		"dateObject": 1741926411000,
		"value": 12.5261
	},
	{
		"date": "2025-03-14T12:31:29+08:00",
		"dateObject": 1741926689000,
		"value": 10.959
	},
	{
		"date": "2025-03-14T12:36:06+08:00",
		"dateObject": 1741926966000,
		"value": 31.2531
	},
	{
		"date": "2025-03-14T12:40:54+08:00",
		"dateObject": 1741927254000,
		"value": 2.1039
	},
	{
		"date": "2025-03-14T12:45:39+08:00",
		"dateObject": 1741927539000,
		"value": 42.1937
	},
	{
		"date": "2025-03-14T12:50:28+08:00",
		"dateObject": 1741927828000,
		"value": 9.4028
	},
	{
		"date": "2025-03-14T12:55:16+08:00",
		"dateObject": 1741928116000,
		"value": 1.5737
	},
	{
		"date": "2025-03-14T13:00:12+08:00",
		"dateObject": 1741928412000,
		"value": 1.0764
	},
	{
		"date": "2025-03-14T13:05:11+08:00",
		"dateObject": 1741928711000,
		"value": 1.0564
	},
	{
		"date": "2025-03-14T13:10:23+08:00",
		"dateObject": 1741929023000,
		"value": 1.5753
	},
	{
		"date": "2025-03-14T13:15:26+08:00",
		"dateObject": 1741929326000,
		"value": 8.3485
	},
	{
		"date": "2025-03-14T12:21:49+08:00",
		"dateObject": 1741926109000,
		"value": 6.7832
	},
	{
		"date": "2025-03-14T12:26:51+08:00",
		"dateObject": 1741926411000,
		"value": 13.0468
	},
	{
		"date": "2025-03-14T12:31:29+08:00",
		"dateObject": 1741926689000,
		"value": 8.6158
	},
	{
		"date": "2025-03-14T12:36:06+08:00",
		"dateObject": 1741926966000,
		"value": 27.6074
	},
	{
		"date": "2025-03-14T12:40:54+08:00",
		"dateObject": 1741927254000,
		"value": 2.1039
	},
	{
		"date": "2025-03-14T12:45:39+08:00",
		"dateObject": 1741927539000,
		"value": 39.5898
	},
	{
		"date": "2025-03-14T12:50:28+08:00",
		"dateObject": 1741927828000,
		"value": 8.8821
	},
	{
		"date": "2025-03-14T12:55:16+08:00",
		"dateObject": 1741928116000,
		"value": 2.6152
	},
	{
		"date": "2025-03-14T13:00:12+08:00",
		"dateObject": 1741928412000,
		"value": 1.597
	},
	{
		"date": "2025-03-14T13:05:11+08:00",
		"dateObject": 1741928711000,
		"value": 1.8375
	},
	{
		"date": "2025-03-14T13:10:23+08:00",
		"dateObject": 1741929023000,
		"value": 1.315
	},
	{
		"date": "2025-03-14T13:15:26+08:00",
		"dateObject": 1741929326000,
		"value": 8.0882
	}
]
```

**Error Responses:**
- **Status Code:** 500 Internal Server Error
  - **Body:** Error message describing the issue

## Error Handling
The API returns appropriate HTTP status codes for different scenarios:
- 200: Successful request
- 500: Internal server error or issues processing the request

Detailed error messages are provided in the response body for troubleshooting.

## Rate Limiting
Currently, there are no specific rate limits implemented for this API. Restrictions implemented by eG manager's API will still be applicable.

## Notes
- Ensure that the eG Manager URL is accessible from the server hosting this API.
- The password sent in the `pwd` header must be Base64 encoded for security purposes.
- The API internally communicates with eG Manager to fetch and process component data.
- Components are grouped by external agent, with each group containing details about the agent, its managed components and the count of components managed by the same.

## Changelog
- 14 Mar 25 Initial draft

For any issues or further assistance, please contact raise a issue ticket in GitHub. Pls note that this is not an official project of eG Innovations