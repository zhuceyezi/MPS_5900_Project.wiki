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