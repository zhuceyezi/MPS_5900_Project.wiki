## Register new employee with image
** Endpoint: `POST /facial` **

**Description:**  
This endpoint is used for submitting employee details along with an image for facial recognition or verification purposes.

**URL:**  
`http://127.0.0.1:3000/facial`

**Method:**  
`POST`

**Body Parameters:**

| Parameter      | Type   | Description                                                | Required |
| -------------- | ------ | ---------------------------------------------------------- | -------- |
| `employeeId`   | Text   | The unique ID of the employee.                             | Yes      |
| `employeeName` | Text   | The name of the employee.                                  | Yes      |
| `image`        | File   | The image file of the employee for facial recognition. Can be file or base64.     | Yes      |

**Request Body Type:**  
- `form-data`

**Response Fields:**

| Field         | Type    | Description                                            |
| ------------- | ------- | ------------------------------------------------------ |
| `id`          | Integer | The unique identifier of the record.                   |
| `employeeId`  | String  | The ID of the employee submitted in the request.       |
| `employeeName`| String  | The name of the employee submitted in the request.     |
| `imageId`     | String  | The ID of the stored image. May be `null` if not set.  |
| `lastLogin`   | Date    | The timestamp of the employee's last login.            |
| `createdAt`   | Date    | The timestamp when the record was created.             |
| `updatedAt`   | Date    | The timestamp when the record was last updated.        |

| Status Code | Description                            |
| ----------- | -------------------------------------- |
| 200         | Request was successful.               |
| 400         | Bad request. Possible missing fields. |
| 500         | Internal server error.                |


**Sample Response:**  
```json
{
    "id": 1,
    "employeeId": "1",
    "employeeName": "hl",
    "imageId": null,
    "lastLogin": "2024-10-26T05:15:07.000Z",
    "createdAt": "2024-10-26T05:15:07.000Z",
    "updatedAt": "2024-10-26T05:15:07.000Z"
}
```



