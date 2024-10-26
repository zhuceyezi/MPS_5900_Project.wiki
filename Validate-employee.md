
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