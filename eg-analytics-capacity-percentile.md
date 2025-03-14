# eG Innovations Extended API Documentation - computing percentile metrics for all components managed in eG Enterprise Suite

## Overview
This API provides extended functionality for eG Innovations orchestration, allowing users to retrieve percentile of the selected metric(s) of all the components information from eG Manager, filtered by dates, hours, minutes and days. This can be used to check the capacity utilization of the components during work hours and non-work hours.

## Authentication
Authentication is handled via headers. Each request must include the following headers:
- `managerurl`: The URL of the eG Manager
- `user`: Username for authentication (this api needs admin user provilege)
- `pwd`: Base64 encoded password for authentication

## Endpoints

### Group Components by External Agent
Retrieves information about components managed by eG Manager, grouped by external agent.

**Endpoint:** `/{version}/eg/analytics/capacity/percentile`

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
    "measures": "CPU utilization,System CPU utilization,Run queue length",
    "test": "System Details",
    "startDate": "2025-02-01",
    "endDate": "2025-02-28",
    "startHour": "9",
    "endHour": "12",
    "startMinute": "0",
    "endMinute": "0",
    "startDay": "1",
    "endDay": "5",
    "percentile": "95"
}
```

**Example cURL Command:**
```
curl --location 'http://<eg-extended-api-server-hostname>:<eg-extended-api-server-port>/7.2/eg/analytics/capacity/percentile' \
--header 'managerurl: https://<eg-manager-hostname>:<manager-port>' \
--header 'user: <admin user>' \
--header 'pwd: <base64 encoded password>' \
--header 'Content-Type: application/json' \
--data '{
    "measures": "CPU utilization,System CPU utilization,Run queue length",
    "test": "System Details",
    "startDate": "2025-02-01",
    "endDate": "2025-02-28",
    "startHour": "9",
    "endHour": "12",
    "startMinute": "0",
    "endMinute": "0",
    "startDay": "1",
    "endDay": "5",
    "percentile": "95"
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
		"component": "EGLAP0257-PC",
		"info": "+Processor_0_0",
		"percentileMap": {
			"CPU utilization": "47.9367",
			"Run queue length": "-5.0000",
			"System CPU utilization": "23.4486"
		}
	},
	{
		"component": "EGLAP0257-PC",
		"info": "+Processor_0_1",
		"percentileMap": {
			"CPU utilization": "51.5726",
			"Run queue length": "-5.0000",
			"System CPU utilization": "25.6097"
		}
	},
	{
		"component": "EGLAP0257-PC",
		"info": "+Processor_0_10",
		"percentileMap": {
			"CPU utilization": "66.6791",
			"Run queue length": "-5.0000",
			"System CPU utilization": "32.8414"
		}
	},
	{
		"component": "EGLAP0257-PC",
		"info": "+Processor_0_11",
		"percentileMap": {
			"CPU utilization": "62.5243",
			"Run queue length": "-5.0000",
			"System CPU utilization": "36.4856"
		}
	},
	{
		"component": "EGLAP0257-PC",
		"info": "+Processor_0_2",
		"percentileMap": {
			"CPU utilization": "59.9017",
			"Run queue length": "-5.0000",
			"System CPU utilization": "26.6354"
		}
	},
	{
		"component": "EGLAP0257-PC",
		"info": "+Processor_0_3",
		"percentileMap": {
			"CPU utilization": "44.3000",
			"Run queue length": "-5.0000",
			"System CPU utilization": "20.8747"
		}
	},
	{
		"component": "EGLAP0257-PC",
		"info": "+Processor_0_4",
		"percentileMap": {
			"CPU utilization": "60.4507",
			"Run queue length": "-5.0000",
			"System CPU utilization": "30.7537"
		}
	},
	{
		"component": "EGLAP0257-PC",
		"info": "+Processor_0_5",
		"percentileMap": {
			"CPU utilization": "60.4343",
			"Run queue length": "-5.0000",
			"System CPU utilization": "28.1505"
		}
	},
	{
		"component": "EGLAP0257-PC",
		"info": "+Processor_0_6",
		"percentileMap": {
			"CPU utilization": "54.1793",
			"Run queue length": "-5.0000",
			"System CPU utilization": "28.1881"
		}
	},
	{
		"component": "EGLAP0257-PC",
		"info": "+Processor_0_7",
		"percentileMap": {
			"CPU utilization": "58.8655",
			"Run queue length": "-5.0000",
			"System CPU utilization": "30.2684"
		}
	},
	{
		"component": "EGLAP0257-PC",
		"info": "+Processor_0_8",
		"percentileMap": {
			"CPU utilization": "60.4557",
			"Run queue length": "-5.0000",
			"System CPU utilization": "29.7480"
		}
	},
	{
		"component": "EGLAP0257-PC",
		"info": "+Processor_0_9",
		"percentileMap": {
			"CPU utilization": "59.9137",
			"Run queue length": "-5.0000",
			"System CPU utilization": "33.9107"
		}
	},
	{
		"component": "EGLAP0257-PC",
		"info": "+Summary",
		"percentileMap": {
			"CPU utilization": "50.4950",
			"Run queue length": "3.0000",
			"System CPU utilization": "25.8957"
		}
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