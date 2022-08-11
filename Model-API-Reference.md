The model used to perform the inference on frames from the live-stream can be interacted with via the REST API, according to the following documentation.

# API

## Health Check

### Request

GET `/health`

### Responses

> ✅ HTTP 200 OK
> 
> ℹ️ The inference service is up and running.
> 
> ```
> {
>   "status": "ok"::string
> }
> ```

## Send an Image for Inference

### Request

POST `/detect`

#### Request Contents

**Headers**:
- **`Content-Type: multipart/form-data`**

**Body**:
- **image_file**: Binary image file on which to perform the inference

### Responses

> ✅ HTTP 200 OK
> 
> ℹ️ The inference on the provided image was successful.
> 
> ```
> {
>   "labels":
>     {
>       "0": ""::string,
>       ...
>     },
>   "detections":
>     [
>       {
>         "class_no": 0::int,
>         "confidence": ""::float
>         "x_center": 0::int,
>         "y_center": 0::int,
>         "width": 0::int,
>         "height": 0::int
>       },
>       ...
>     ]
> }
> ```

> ❌ HTTP 400 BAD REQUEST
> 
> ℹ️ The provided image file is invalid.
>
> ```
> {
>   "error": "INVALID_IMAGE_FILE",
>   "description": "The provided image file is invalid."
> }
> ```

> ❌ HTTP 400 BAD REQUEST
> 
> ℹ️ More than one image file was provided.
>
> ```
> {
>   "error": "MULTIPLE_IMAGE_FILES",
>   "description": "More than one image file was provided."
> }
> ```

> ❌ HTTP 400 BAD REQUEST
> 
> ℹ️ No image file was provided.
>
> ```
> {
>   "error": "NO_IMAGE_FILE",
>   "description": "No image file was provided."
> }
> ```