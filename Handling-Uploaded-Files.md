Uploading files to the app server is accomplished with the [jQuery-File-Upload plugin](https://github.com/blueimp/jQuery-File-Upload).

- The pre-/post-upload templates for adding a file are located in [`add_file.html`](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/templates/response/add_file.html#L84-L243) and those for updating a file in [`fileupload_update_templates.js.html`](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/templates/request/fileupload_update_templates.js.html)

- The binding/implementation is located in [`fileupload.js`](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/static/js/upload/fileupload.js#L27).

## During Request Creation

Only 1 file can be uploaded during Request creation with a size limited to 20 MB (only by Parsley in [`new-request-agency.js`](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/static/js/request/new-request-agency.js#L100)).

Upon submitting the New Request form with a chosen file the [following](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/request/views.py#L99) occurs:
1. the file's mime type is validated against the system's default, and possibly a custom, magic file
2. the file is saved to quarantine as a named temporary file
3. the temporary file is scanned for viruses

If any errors are encountered during 1-3, 

4. the server will respond with updated form field errors

otherwise

4. the upload is considered valid and its file metadata is [stored in redis](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/request/utils.py#L354)
    - this metadata is supposed to later be used when creating the associated File response record, but the mime type, size, and hash are currently being fetched [from the file](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/request/utils.py#L178-L180) itself
    - while retrieving the metadata from the redis store rather than the file is a faster operation, the difference is negligible due to the 20 mb upload size limit
5. the file is [moved](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/request/utils.py#L355) from quarantine to the uploads directory, with its original name restored, under a directory named after the associated FOIL Request ID
    - e.g. _uploads/FOIL-2017-860-00001/the_uploaded_file.ext_

## Through the "Add Files" Action

1. jQuery-File-Upload is [bound](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/templates/request/fileupload_add_file.js.html#L3) to the [`"#fileupload"`](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/templates/response/add_file.html#L1) form.
2. Upon initiating an upload or group of uploads, POST requests containing up to [512 kb](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/static/js/upload/fileupload.js#L33) of file data (each pertaining to one file) are sent to the [_upload/<request_id>_](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/upload/views.py#L44) endpoint.
3. The uploads directory for the associated request is [checked](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/upload/views.py#L77) for any existing files with the same name as an uploaded file and, if any matching files are found, the upload is [cancelled](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/static/js/upload/fileupload.js#L42-L50).

If the upload is smaller that the 512 kb size threshold (jQuery-File-Upload does **not** supply a *"Content-Range"* header in the request),

4. The [following](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/upload/views.py#L120-L126) occurs:
    1. the file's mime type is validated, unless the current user is an active agency user
    2. the upload's status is stored in redis as "processing"
    3. the file is saved to quarantine
    4. the file is scanned and then moved to the upload directory, a process described in greater detail in step 7 below

otherwise,

4. With the first, **and only the first**, 512 chunk:
    1. the file's mime type is [validated](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/upload/views.py#L104-L106) (only the first few bytes of a file are required to determine its type)
    2. the quarantine directory is checked for the existence of a file by the same name
    3. if an identically-named file is discovered, it is deleted and the upload is considered to have been re-initiated
5. The upload's status is [stored in redis](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/upload/views.py#L112) as "processing"
6. The chunk data is [saved](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/upload/views.py#L115) to quarantine; it is appended to an existing file after the first chunk is saved.
7. After the last chunk has been saved, the [following](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/upload/views.py#L118) is executed as a celery task:
    1. the now completed upload's status is set to "scanning" and the file is [scanned](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/upload/utils.py#L153) for viruses
    2. the file's metadata is [stored in redis](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/upload/utils.py#L168)
    3. the file is [moved](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/upload/utils.py#L177-L180) from quarantine to the uploads directory
    4. the upload's status is set to "ready"

If an exception is caught during or after step 3, the upload's status is [set to "error"](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/upload/views.py#L145).

After a file has finished uploading but **before** it has been moved to the uploads directory (step 4.iv or 7), the client will continually [poll](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/static/js/upload/fileupload.js#L67-L69) the [*upload/status*](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/upload/views.py#L245) endpoint until an upload status of "ready" is returned.

#### Cancelling/Deleting an Upload

When a user cancels or deletes an upload, or a chunk [fails](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/static/js/upload/fileupload.js#L51-L53) to upload, the client [sends](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/static/js/upload/fileupload.js#L192-L197) a DELETE request to the [_upload_](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/upload/views.py#L153) endpoint.

The location of the uploaded file or partial file is determined through the FOIL Request ID and filecode provided in the request and the upload's current status as it exists in the redis store.

Once the file has been found, it is [removed](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/upload/views.py#L226-L233).

## While Editing a File Response

The upload handling process when making changes to a File Response is identical to that of adding files with the following exceptions:
- jQuery-File-Upload is [bound](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/static/js/request/view-request-responses.js#L46) to the `"#fileupload-update-*"` form for **each** File in the Responses section.
- The POST _upload/<request_id>_ request body [includes](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/static/js/upload/fileupload.js#L30) `update: true` and `response_id: <id>`
- After virus-scanning, the upload is moved to an ["_updated_" directory](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/upload/utils.py#L162-L166) within the uploads directory.
  - e.g. _uploads/FOIL-2017-860-00001/updated/the_uploaded_file.ext_
  - The file is eventually [moved out](https://github.com/CityOfNewYork/NYCOpenRecords/tree/9630cb169dd520b860d2f898fd03c5a347ece56b/app/response/utils.py#L1655) of _updated_ and into the FOIL Request ID directory, where it replaces the original file (but that is beyond the scope of this wiki page's topic!)
