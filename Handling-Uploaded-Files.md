# Handling Uploaded Files

Uploading files to the app server is accomplished with the [jQuery-File-Upload plugin](https://github.com/blueimp/jQuery-File-Upload).

## Uploads During Request Creation

Only 1 file can be uploaded during Request creation with a size limited to 20 MB (only by Parsley in [new-request-agency.js](https://github.com/CityOfNewYork/NYCOpenRecords/blob/develop/app/static/js/request/new-request-agency.js#L100)).

Upon submitting the New Request form with a chosen file the [following](https://github.com/CityOfNewYork/NYCOpenRecords/blob/develop/app/request/views.py#L99) occurs:
1. the file's mime type is validated against the system's default, and possibly a custom, magic file
2. the file is saved to quarantine as a named temporary file
3. the temporary file is scanned for viruses

If any errors are encountered during 1-3, 

4. the server will respond with updated form field errors

otherwise

4. the upload is considered valid and its file metadata is [stored in redis](https://github.com/CityOfNewYork/NYCOpenRecords/blob/develop/app/request/utils.py#L353)
  - this metadata is supposed to later be used when creating the associated File response record, but the mime type, size, and hash are currently being fetched [from the file](https://github.com/CityOfNewYork/NYCOpenRecords/blob/develop/app/request/utils.py#L177-L179) itself
  - while retrieving the metadata from the redis store rather than the file is a faster operation, the difference is negligible when considering the 20 mb upload size limit
5. the file is [moved](https://github.com/CityOfNewYork/NYCOpenRecords/blob/develop/app/request/utils.py#L354) from quarantine to the uploads directory with its original name restored

## Uploads Through the "Add Files" Action