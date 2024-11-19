# Managing the AWS Collection

## Before you start

Go to AWS CloudShell. 

You can go to: https://us-east-1.console.aws.amazon.com/cloudshell/home?region=us-east-1#

### Configure credentials

> [!NOTE]
>
> You may skip this part if you logged in as the user who holds the collection.

1. Run 

```shell
aws configure
```

2. It will prompt you for AWS Access Key ID. Use the access key ID you just created and saved.
3. Enter your AWS Secret Access Key.
4. Use "us-east-1" or "us-east-2" for region.
5. Simply press enter for output format.

Looks similar to this:

![image](https://github.com/user-attachments/assets/4481f44e-9f83-462d-9702-aee4726b64cb)

> [!NOTE]
>
> For default region name, if it shows [None] in the bracket, you have to manually enter your region name. Otherwise, you can simply press enter.

## Search for a user's face

Run:

```
aws rekognition --list-faces --collection-id <collection name here> | jq -r '.Faces[] | select(.ExternalImageId == "<exact employee name in DB>") | .'
```

If you only want the faceId:

```
aws rekognition --list-faces --collection-id <collection name here> | jq -r '.Faces[] | select(.ExternalImageId == "<exact employee name in DB>") | .FaceId'
```

A sample response is:

```json
{
  "FaceId": "036dec7f-3906-4d32-829f-35e8561baf4c",
  "BoundingBox": {
    "Width": 0.30976998805999756,
    "Height": 0.5535539984703064,
    "Left": 0.4741800129413605,
    "Top": 0.2608709931373596
  },
  "ImageId": "2eb5cdc8-122e-3584-ba2c-afe3a1c8f4bb",
  "ExternalImageId": "CC_Hou",
  "Confidence": 99.99979400634766,
  "IndexFacesModelVersion": "7.0"
}
```

Ignore confidence here. You should record the faceID for other operations. The externalImageId should correspond to the employeeName in database.

ImageId is for tracking purpose. Only faceId is used for operations.

## Delete an existing face from collection

> [!IMPORTANT]
>
> To proceed, you need to get the faceId of the image you want to delete. To see how to get the faceId, refer to 
>
> [[Search for a user's face](https://github.com/zhuceyezi/MPS_5900_Project/wiki/_new#Search%20for%20a%20user%27s%20face)](#Search for a user's face)

To delete a face, run

```
aws rekognition delete-faces --collection-id <collection name> --face-ids <face id here>
```

A sample response:

```json
{
    "DeletedFaces": [
        "2a705f35-0995-415d-8bc5-f8a722aadd26"
    ],
    "UnsuccessfulFaceDeletions": []
}
```

Note that all failed deletions will appear in "UnsuccessfulFaceDeletions". If it is empty, then there is no error.

If you want to delete multiple faces, do:

```
aws rekognition delete-faces --collection-id <collection name> --face-ids <faceID1> <faceID2> <faceID3> ...
```



## Other resources

The aws shell is an easy way to call aws APIs. They follow the exact parameters and responses as their API alternatives. See https://docs.aws.amazon.com/rekognition/latest/APIReference/API_Operations_Amazon_Rekognition.html for other commands.

The command template for aws shell is:

```
aws rekognition <command> --<parameters>
```



> [!WARNING]
>
> Although AWS collections are persistent, there is **no way** to retrieve the uploaded image.

> [!CAUTION]
>
> Avoid manually indexing faces in aws shell since it could break the facial recognition system of our project.
>
> If there exists one image in the collection but is not registered from our project code, then the recognition system may match a faceID that doesn't exist in the project DB, resulting a failure in recognition.
>
> If recognition fails, check if that is the case. Remove any excessive image from the collection.