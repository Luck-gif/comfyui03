# Source: https://docs.comfy.org/zh/api-reference/cloud/job/list-jobs-with-pagination-and-filtering

List jobs with pagination and filtering

cURL

```
curl --request GET \
  --url https://cloud.comfy.org/api/jobs \
  --header 'X-API-Key: <api-key>'
```

```
import requests

url = "https://cloud.comfy.org/api/jobs"

headers = {"X-API-Key": "<api-key>"}

response = requests.get(url, headers=headers)

print(response.text)
```

```
const options = {method: 'GET', headers: {'X-API-Key': '<api-key>'}};

fetch('https://cloud.comfy.org/api/jobs', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/jobs",
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => "",
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 30,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => "GET",
  CURLOPT_HTTPHEADER => [
    "X-API-Key: <api-key>"
  ],
]);

$response = curl_exec($curl);
$err = curl_error($curl);

curl_close($curl);

if ($err) {
  echo "cURL Error #:" . $err;
} else {
  echo $response;
}
```

```
package main

import (
	"fmt"
	"net/http"
	"io"
)

func main() {

	url := "https://cloud.comfy.org/api/jobs"

	req, _ := http.NewRequest("GET", url, nil)

	req.Header.Add("X-API-Key", "<api-key>")

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/jobs")
  .header("X-API-Key", "<api-key>")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/jobs")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true

request = Net::HTTP::Get.new(url)
request["X-API-Key"] = '<api-key>'

response = http.request(request)
puts response.read_body
```

200

401

500

```
{
  "jobs": [
    {
      "id": "3c90c3cc-0d44-4b50-8888-8dd25736052a",
      "create_time": 123,
      "execution_error": {
        "node_id": "<string>",
        "node_type": "<string>",
        "exception_message": "<string>",
        "exception_type": "<string>",
        "traceback": [
          "<string>"
        ],
        "current_inputs": {},
        "current_outputs": {}
      },
      "preview_output": {},
      "outputs_count": 123,
      "workflow_id": "<string>",
      "execution_start_time": 123,
      "execution_end_time": 123
    }
  ],
  "pagination": {
    "offset": 1,
    "limit": 2,
    "total": 1,
    "has_more": true
  }
}
```

```
{
  "code": "<string>",
  "message": "<string>"
}
```

```
{
  "code": "<string>",
  "message": "<string>"
}
```

GET

/

api

/

jobs

试一试

List jobs with pagination and filtering

cURL

```
curl --request GET \
  --url https://cloud.comfy.org/api/jobs \
  --header 'X-API-Key: <api-key>'
```

```
import requests

url = "https://cloud.comfy.org/api/jobs"

headers = {"X-API-Key": "<api-key>"}

response = requests.get(url, headers=headers)

print(response.text)
```

```
const options = {method: 'GET', headers: {'X-API-Key': '<api-key>'}};

fetch('https://cloud.comfy.org/api/jobs', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/jobs",
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => "",
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 30,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => "GET",
  CURLOPT_HTTPHEADER => [
    "X-API-Key: <api-key>"
  ],
]);

$response = curl_exec($curl);
$err = curl_error($curl);

curl_close($curl);

if ($err) {
  echo "cURL Error #:" . $err;
} else {
  echo $response;
}
```

```
package main

import (
	"fmt"
	"net/http"
	"io"
)

func main() {

	url := "https://cloud.comfy.org/api/jobs"

	req, _ := http.NewRequest("GET", url, nil)

	req.Header.Add("X-API-Key", "<api-key>")

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/jobs")
  .header("X-API-Key", "<api-key>")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/jobs")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true

request = Net::HTTP::Get.new(url)
request["X-API-Key"] = '<api-key>'

response = http.request(request)
puts response.read_body
```

200

401

500

```
{
  "jobs": [
    {
      "id": "3c90c3cc-0d44-4b50-8888-8dd25736052a",
      "create_time": 123,
      "execution_error": {
        "node_id": "<string>",
        "node_type": "<string>",
        "exception_message": "<string>",
        "exception_type": "<string>",
        "traceback": [
          "<string>"
        ],
        "current_inputs": {},
        "current_outputs": {}
      },
      "preview_output": {},
      "outputs_count": 123,
      "workflow_id": "<string>",
      "execution_start_time": 123,
      "execution_end_time": 123
    }
  ],
  "pagination": {
    "offset": 1,
    "limit": 2,
    "total": 1,
    "has_more": true
  }
}
```

```
{
  "code": "<string>",
  "message": "<string>"
}
```

```
{
  "code": "<string>",
  "message": "<string>"
}
```

#### 授权

[​](https://docs.comfy.org/zh/api-reference/cloud/job/list-jobs-with-pagination-and-filtering#authorization-x-api-key)

X-API-Key

string

header

必填

API key authentication. Generate an API key from your account settings at [https://platform.comfy.org/profile/api-keys](https://platform.comfy.org/profile/api-keys). Pass the key in the X-API-Key header.

#### 查询参数

[​](https://docs.comfy.org/zh/api-reference/cloud/job/list-jobs-with-pagination-and-filtering#parameter-status)

status

string

Filter by one or more statuses (comma-separated). If not provided, returns all jobs.

[​](https://docs.comfy.org/zh/api-reference/cloud/job/list-jobs-with-pagination-and-filtering#parameter-workflow-id)

workflow\_id

string

Filter by workflow ID (exact match)

[​](https://docs.comfy.org/zh/api-reference/cloud/job/list-jobs-with-pagination-and-filtering#parameter-output-type)

output\_type

enum<string>

Filter by output media type (only applies to completed jobs with outputs)

可用选项:

`image`,

`video`,

`audio`

[​](https://docs.comfy.org/zh/api-reference/cloud/job/list-jobs-with-pagination-and-filtering#parameter-sort-by)

sort\_by

enum<string>

默认值:create\_time

Field to sort by (create\_time = when job was submitted, execution\_time = how long workflow took to run)

可用选项:

`create_time`,

`execution_time`

[​](https://docs.comfy.org/zh/api-reference/cloud/job/list-jobs-with-pagination-and-filtering#parameter-sort-order)

sort\_order

enum<string>

默认值:desc

Sort direction (asc = ascending, desc = descending)

可用选项:

`asc`,

`desc`

[​](https://docs.comfy.org/zh/api-reference/cloud/job/list-jobs-with-pagination-and-filtering#parameter-offset)

offset

integer

默认值:0

Pagination offset (0-based)

必填范围: `x >= 0`

[​](https://docs.comfy.org/zh/api-reference/cloud/job/list-jobs-with-pagination-and-filtering#parameter-limit)

limit

integer

默认值:100

Maximum items per page (1-1000)

必填范围: `1 <= x <= 1000`

#### 响应

200

application/json

Success - Jobs retrieved

[​](https://docs.comfy.org/zh/api-reference/cloud/job/list-jobs-with-pagination-and-filtering#response-jobs)

jobs

object\[\]

必填

Array of jobs ordered by specified sort field

Show child attributes

[​](https://docs.comfy.org/zh/api-reference/cloud/job/list-jobs-with-pagination-and-filtering#response-pagination)

pagination

object

必填

Show child attributes

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/api-reference/cloud/job/list-jobs-with-pagination-and-filtering.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/api-reference/cloud/job/list-jobs-with-pagination-and-filtering)

[Get history for specific prompt\\ \\ 上一页](https://docs.comfy.org/zh/api-reference/cloud/job/get-history-for-specific-prompt) [Get full job details\\ \\ 下一页](https://docs.comfy.org/zh/api-reference/cloud/job/get-full-job-details)

⌘I