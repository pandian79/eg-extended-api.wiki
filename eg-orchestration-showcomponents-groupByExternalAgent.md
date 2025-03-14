Show components managed by eg orchestration showcomponents groupByExternalAgent - pandian79/eg-extended-api GitHub Wiki
eG Innovations Extended API Documentation
Overview

This API provides extended functionality for eG Innovations orchestration, allowing users to retrieve component information from eG Manager, grouped by external agent. This can be used to check the load of external agents. While adding the new component you may use this API to choose right external agent to which the new component to be assigned.
Authentication

Authentication is handled via headers. Each request must include the following headers:

    managerurl: The URL of the eG Manager
    user: Username for authentication
    pwd: Base64 encoded password for authentication

Endpoints
Group Components by External Agent

Retrieves information about components managed by eG Manager, grouped by external agent.

Endpoint: /{version}/eg/orchestration/showcomponents/groupByExternalAgent

Method: POST

Path Parameters:

    version: API version (e.g., "7.2")

Headers:

    Content-Type: application/json
    managerurl: eG Manager URL
    user: Username
    pwd: Base64 encoded password

Request Body:

{
  "componenttype": "ALL"
}

Example cURL Command:

curl --insecure --location "https://192.168.1.48:7077/eg-extended-api/7.2/eg/orchestration/showcomponents/groupByExternalAgent" \
--header "managerurl: https://192.168.1.48:7077" \
--header "user: adminuser1" \
--header "pwd: base64-encoded-password" \
--header "Content-Type: application/json" \
--data "{\"componenttype\": \"ALL\"}"

Response:

    Status Code: 200 OK
    Content Type: application/json
    Body: Array of component data grouped by external agent

Example Response:

[
  {
    "externalAgent": {
      "nickName": "agent2",
      "ip": "192.168.1.48"
    },
    "components": [
      {
        "componentType": "Nutanix AHV",
        "ip": "gpu-nutanix",
        "componentName": "gpu-nutanix",
        "port": "-",
        "externalAgent": "192.168.1.48,agent2"
      },
      {
        "componentType": "VMs on Nutanix AHV",
        "ip": "gpu-nutanix-vm",
        "componentName": "gpu-nutanix-vm",
        "port": "-",
        "externalAgent": "192.168.1.48,agent2"
      }
    ],
    "managedComponents": 2
  },
  {
    "externalAgent": {
      "nickName": "192.168.1.48",
      "ip": "192.168.1.48"
    },
    "components": [
      {
        "componentType": "Apache Web",
        "ip": "192.168.1.48",
        "componentName": "apache48",
        "port": "80",
        "externalAgent": "192.168.1.48"
      },
      // ... more components ...
    ],
    "managedComponents": 16
  }
]

Error Responses:

    Status Code: 500 Internal Server Error
        Body: Error message describing the issue

Error Handling

The API returns appropriate HTTP status codes for different scenarios:

    200: Successful request
    500: Internal server error or issues processing the request

Detailed error messages are provided in the response body for troubleshooting.
Rate Limiting

Currently, there are no specific rate limits implemented for this API. Restrictions implemented by eG manager's API will still be applicable.
Notes

    Ensure that the eG Manager URL is accessible from the server hosting this API.
    The password sent in the pwd header must be Base64 encoded for security purposes.
    The API internally communicates with eG Manager to fetch and process component data.
    Components are grouped by external agent, with each group containing details about the agent, its managed components and the count of components managed by the same.

Changelog

    23 Feb 25 Updated endpoint URL to /{version}/eg/orchestration/showcomponents/groupByExternalAgent
    23 Feb 25 Modified response format to group components by external agent, including agent details and component count

For any issues or further assistance, please contact raise a issue ticket in GitHub. Pls note that this is not an official project of eG Innovations