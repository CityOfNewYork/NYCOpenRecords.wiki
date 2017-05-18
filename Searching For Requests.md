The [_/search/requests_ endpoint](https://github.com/CityOfNewYork/NYCOpenRecords/blob/9630cb169dd520b860d2f898fd03c5a347ece56b/app/search/views.py#L21) takes the following query-string parameters:

name | type | description
--- | --- | ---
**`foil_id`** | bool | `True` if searching by FOIL Request ID
**`title`** | bool | `True` if searching by Title
**`agency_description`** | bool | `True` if searching by Agency Description
**`description`** | bool | `True` if searching by Description
**`requester_name`** | bool | `True` if searching by Requester Name
**`date_rec_from`** | string | minimum Date Received to filter by
**`date_rec_to`** | string | maximum Date Received to filter by
**`date_due_from`** | string | minumum Date Due to filter by
**`date_due_to`** | string | maximum Date Due to filter by
**`agency_ein`** | string | Agency EIN to filter by
**`open`** | bool | `True` if filtering by open requests
**`closed`** | bool | `True` if filtering by closed requests
**`in_progress`** | bool | `True` if filtering by in-progress requests
**`due_soon`** | bool | `True` if filtering by due-soon requests
**`overdue`** | bool | `True` if filtering by overdue requests
**`size`** | int | number of requests to show per result page
**`start`** | int | starting index of request result set
**`sort_date_received`** | string | sort direction for Date Received
**`sort_date_due`** | string | sort direction for Date Due
**`sort_title`** | string | sort direction for Title
**`tz_name`** | string | client timezone (e.g. `America\New_York`

**`date_*`** parameter values must be in the python.datetime format: `%m/%d/%Y`

**`sort_*`** parameter values must be either `desc` or `asc`, any other values are ignored 
