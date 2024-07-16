This document outlines the call flow and functionality of the image or file upload process in the Laravel application, detailing each code block involved in the process. It takes **`photo1_url`** field of **`tenant_kyc`** table as example. For all other image or file uploads same process/code flow should be used.

## Call Flow Overview

```plaintext
+--------------------------------------------------------+
|                       HTTP Request                     |
|         POST /{id}/uploadimgorfile                     |
|                (TenantKycRoutes.php)                   |
+--------------------------+-----------------------------+
                           |
                           v
+--------------------------------------------------------+
|                 TenantKycController                    |
|               uploadImgOrFile() method                 |
+--------------------------+-----------------------------+
                           |
                           v
+--------------------------------------------------------+
|          UploadImgOrFileRequest Validation             |
|                   (UploadImgOrFileRequest.php)         |
+--------------------------+-----------------------------+
                           |
                           v
+--------------------------------------------------------+
|                TenantKycService                        |
|             uploadImgOrFileSrvc() method               |
+--------------------------+-----------------------------+
                           |
                           v
+--------------------------------------------------------+
|                ImgOrFileUploadHelper                   |
|   saveImgOrFile() <---> optimizeAndConvertImage() func |
+--------------------------+-----------------------------+
                           |
                           v
+--------------------------------------------------------+
|                TenantKycRepository                     |
|                  find() and update() methods           |
+--------------------------+-----------------------------+
                           |
                           v
+---------------------------------------------------------+
|                     Database Update                     |
|         Updates the tenant_kyc record with the file URL |
+---------------------------------------------------------+
```

## Detailed Breakdown of Each Component

### 1. **Route Definition: `TenantKycRoutes.php`**

```php
Route::post('/{id}/uploadimgorfile', [TenantKycController::class, 'uploadImgOrFile'])
    ->middleware('checkPrivileges:SYS_ALL');
```

**Functionality**: This route defines a POST endpoint for uploading images or files associated with a specific TenantKyc. It uses the `checkPrivileges` middleware to ensure the user has the required permissions.

### 2. **Controller: `TenantKycController.php`**

```php
public function uploadImgOrFile(UploadImgOrFileRequest $request, $id)
{
    Log::debug("Uploading a file for TenantKyc with ID: $id in TenantKycController");

    $validatedData = $request->validated();
    $userContext = $request->attributes->get('userContext');

    try {
        $fileUrl = $this->tenantKycService->uploadImgOrFileSrvc($id, $validatedData['file'], $validatedData['urlfield_name'], $userContext);
        $response = response()->json([$validatedData['urlfield_name'] => $fileUrl], 200);
        Log::info('TenantKyc uploadImgOrFile method response from TenantKycController: ', $response->getData(true));
        return $response;
    } catch (\Exception $e) {
        Log::error('Failed to upload file in TenantKycController@uploadImgOrFile: ' . $e->getMessage());
        return response()->json(['message' => 'Upload failed'], 500);
    }
}
```

**Functionality**: This method handles the request for uploading files. It validates the input, processes the upload through the service layer, and returns the URL of the uploaded file.

### 3. **Request Validation: `UploadImgOrFileRequest.php`**

```php
public function rules()
{
    Log::debug('Validating file upload request data in UploadImgOrFileRequest');

    return [
        'file' => [
            'required',
            'file',
            'mimes:jpeg,jpg,png,gif,heic,webp,bmp,pdf,zip,doc,docx,xls,xlsx,ppt,pptx,txt,rtf',
            function ($attribute, $value, $fail) {
                $maxSizeInBytes = 20 * 1024 * 1024; // 20MB for non-image files
                $imageExtensions = ['jpeg', 'jpg', 'png', 'gif', 'heic', 'webp', 'bmp'];
                if (in_array($value->getClientOriginalExtension(), $imageExtensions)) {
                    $maxSizeInBytes = 10 * 1024 * 1024; // 10MB for image files
                }
                if ($value->getSize() > $maxSizeInBytes) {
                    Log::info('UploadImgOrFileRequest file size: '.$value->getSize());
                    return $fail("The $attribute may not be greater than " . ($maxSizeInBytes / (1024 * 1024)) . " MB.");
                }
            }
        ],
        'urlfield_name' => 'required|string|max:32',
    ];
}
```

**Functionality**: This request class validates incoming data, ensuring the file is present and meets size and type requirements.

### 4. **Service: `TenantKycService.php`**

```php
public function uploadImgOrFileSrvc(int $id, $file, string $urlFieldName, UserContext $userContext): ?string
{
    Log::info('Uploading file for TenantKyc in TenantKycService', ['id' => $id, 'userContext' => ['userId' => $userContext->userId, 'tenantId' => $userContext->tenantId, 'loginId' => $userContext->loginId]]);
    $tenantKyc = $this->tenantKycRepository->find($id, $userContext);
    // File storage logic follows...
}
```

**Functionality**: This method is responsible for handling the business logic for uploading the file, storing it, and updating the corresponding TenantKyc record in the database.

### 5. **Helper: `ImgOrFileUploadHelper.php`**

```php
public static function saveImgOrFile(string $storageDir, string $fileName, string $newFileName): string
{
    Log::debug('ImgOrFileUploadHelper->saveImgOrFile');
    // File saving logic follows...
}
```

**Functionality**: This helper class manages the actual file saving process, including optimizing images if necessary.

### 6. **Repository: `TenantKycRepository.php`**

```php
public function find(int $id, UserContext $userContext): ?TenantKyc
{
    Log::debug('Finding a TenantKyc with ID', ['id' => $id]);
    // Query logic follows...
}
```

**Functionality**: This method retrieves the TenantKyc record based on the given ID and user context, ensuring proper tenant ownership.

### 7. **Executing the Request**

To upload an image or file, you would execute the following curl command:

```bash
curl --location 'http://localhost:8000/tapi/v1/tenants/kyc/1/uploadimgorfile' \
--header 'Authorization: ••••••' \
--form 'file=@"/Users/UserName/Downloads/sample_photo.png"' \
--form 'urlfield_name="photo1_url"'
```

OR You can use Postman to test the API like give below : 

### **Example** 

![Postman API call Example]("https://github.com/user-attachments/assets/92f3f5e1-fb74-4c6e-a90c-353ef48504b9")



**Expected Response**:

```json
{
    "photo1_url": "/storage/files/tenantkycs/tenantkyc1/photo1_1.jpeg"
}
```

### 8. **Logging**

Throughout the process, various logging statements provide insight into the flow of the application, including validations, uploads, and database updates.

**Sample Log Entries**:

```plaintext
[2024-07-16 11:33:33] local.DEBUG: Validating file upload request data in UploadImgOrFileRequest  
[2024-07-16 11:33:33] local.DEBUG: Uploading a file for TenantKyc with ID: 1 in TenantKycController  
[2024-07-16 11:33:33] local.INFO: Uploading file for TenantKyc in TenantKycService {"id":1,"userContext":{"userId":1,"tenantId":null,"loginId":"sys"}} 
[2024-07-16 11:33:33] local.DEBUG: Finding a TenantKyc with ID {"id":1,"userContext":{"userId":1,"tenantId":null,"loginId":"sys"}} 
[2024-07-16 11:33:33] local.DEBUG: ImgOrFileUploadHelper->saveImgOrFile  
[2024-07-16 11:33:33] local.DEBUG: ImgOrFileUploadHelper->optimizeAndConvertImage  
[2024-07-16 11:33:33] local.DEBUG: Updating a TenantKyc in the database {"id":1,"data":{"photo1_url":"/storage/files/tenantkycs/tenantkyc1/photo1_1.jpeg"},"userContext":{"userId":1,"tenantId":null,"loginId":"sys"}} 
[2024-07-16 11:33:33] local.INFO: TenantKyc uploadImgOrFile method response from TenantKycController:  {"photo1_url":"/storage/files/tenantkycs/tenantkyc1/photo1_1.jpeg"} 
```

### **Note** 
```plaintext
Use this Method for uploading any type of file , you just have to give the file and with the field name as shown in the example above
```
---

## Conclusion

This document provides a comprehensive overview of the image or file upload flow within the Laravel application, detailing each component's functionality. Developers should refer to this guide when working on related features or debugging issues within the upload process.
