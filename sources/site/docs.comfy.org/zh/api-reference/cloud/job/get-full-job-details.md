# Source: https://docs.comfy.org/zh/api-reference/cloud/job/get-full-job-details

Get full job details

cURL

```
curl --request GET \
  --url https://cloud.comfy.org/api/jobs/{job_id} \
  --header 'X-API-Key: <api-key>'
```

```
import requests

url = "https://cloud.comfy.org/api/jobs/{job_id}"

headers = {"X-API-Key": "<api-key>"}

response = requests.get(url, headers=headers)

print(response.text)
```

```
const options = {method: 'GET', headers: {'X-API-Key': '<api-key>'}};

fetch('https://cloud.comfy.org/api/jobs/{job_id}', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/jobs/{job_id}",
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

	url := "https://cloud.comfy.org/api/jobs/{job_id}"

	req, _ := http.NewRequest("GET", url, nil)

	req.Header.Add("X-API-Key", "<api-key>")

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/jobs/{job_id}")
  .header("X-API-Key", "<api-key>")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/jobs/{job_id}")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true

request = Net::HTTP::Get.new(url)
request["X-API-Key"] = '<api-key>'

response = http.request(request)
puts response.read_body
```

200

401

403

404

500

```
{
  "id": "3c90c3cc-0d44-4b50-8888-8dd25736052a",
  "create_time": 123,
  "update_time": 123,
  "workflow": {},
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
  "outputs": {},
  "preview_output": {},
  "outputs_count": 123,
  "workflow_id": "<string>",
  "execution_status": {},
  "execution_meta": {}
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

/

{job\_id}

试一试

Get full job details

cURL

```
curl --request GET \
  --url https://cloud.comfy.org/api/jobs/{job_id} \
  --header 'X-API-Key: <api-key>'
```

```
import requests

url = "https://cloud.comfy.org/api/jobs/{job_id}"

headers = {"X-API-Key": "<api-key>"}

response = requests.get(url, headers=headers)

print(response.text)
```

```
const options = {method: 'GET', headers: {'X-API-Key': '<api-key>'}};

fetch('https://cloud.comfy.org/api/jobs/{job_id}', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/jobs/{job_id}",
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

	url := "https://cloud.comfy.org/api/jobs/{job_id}"

	req, _ := http.NewRequest("GET", url, nil)

	req.Header.Add("X-API-Key", "<api-key>")

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/jobs/{job_id}")
  .header("X-API-Key", "<api-key>")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/jobs/{job_id}")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true

request = Net::HTTP::Get.new(url)
request["X-API-Key"] = '<api-key>'

response = http.request(request)
puts response.read_body
```

200

401

403

404

500

```
{
  "id": "3c90c3cc-0d44-4b50-8888-8dd25736052a",
  "create_time": 123,
  "update_time": 123,
  "workflow": {},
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
  "outputs": {},
  "preview_output": {},
  "outputs_count": 123,
  "workflow_id": "<string>",
  "execution_status": {},
  "execution_meta": {}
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

[​](https://docs.comfy.org/zh/api-reference/cloud/job/get-full-job-details#authorization-x-api-key)

X-API-Key

string

header

必填

API key authentication. Generate an API key from your account settings at [https://platform.comfy.org/profile/api-keys](https://platform.comfy.org/profile/api-keys). Pass the key in the X-API-Key header.

#### 路径参数

[​](https://docs.comfy.org/zh/api-reference/cloud/job/get-full-job-details#parameter-job-id)

job\_id

string<uuid>

必填

Job identifier (UUID)

#### 响应

200

application/json

Success - Job details retrieved

Full job details including workflow and outputs

[​](https://docs.comfy.org/zh/api-reference/cloud/job/get-full-job-details#response-id)

id

string<uuid>

必填

Unique job identifier

[​](https://docs.comfy.org/zh/api-reference/cloud/job/get-full-job-details#response-status)

status

enum<string>

必填

User-friendly job status

可用选项:

`pending`,

`in_progress`,

`completed`,

`failed`,

`cancelled`

[​](https://docs.comfy.org/zh/api-reference/cloud/job/get-full-job-details#response-create-time)

create\_time

integer<int64>

必填

Job creation timestamp (Unix timestamp in seconds)

[​](https://docs.comfy.org/zh/api-reference/cloud/job/get-full-job-details#response-update-time)

update\_time

integer<int64>

必填

Last update timestamp (Unix timestamp in seconds)

[​](https://docs.comfy.org/zh/api-reference/cloud/job/get-full-job-details#response-workflow)

workflow

object

Full ComfyUI workflow (10-100KB, omitted if not available)

[​](https://docs.comfy.org/zh/api-reference/cloud/job/get-full-job-details#response-execution-error)

execution\_error

object

Detailed execution error from ComfyUI (only for failed jobs with structured error data)

Show child attributes

[​](https://docs.comfy.org/zh/api-reference/cloud/job/get-full-job-details#response-outputs)

outputs

object

Full outputs object from ComfyUI (only for terminal states)

[​](https://docs.comfy.org/zh/api-reference/cloud/job/get-full-job-details#response-preview-output)

preview\_output

object

Primary preview output (only for terminal states)

[​](https://docs.comfy.org/zh/api-reference/cloud/job/get-full-job-details#response-outputs-count)

outputs\_count

integer

Total number of output files (omitted for non-terminal states)

[​](https://docs.comfy.org/zh/api-reference/cloud/job/get-full-job-details#response-workflow-id)

workflow\_id

string

UUID identifying the workflow graph definition

[​](https://docs.comfy.org/zh/api-reference/cloud/job/get-full-job-details#response-execution-status)

execution\_status

object

ComfyUI execution status and timeline (only for terminal states)

[​](https://docs.comfy.org/zh/api-reference/cloud/job/get-full-job-details#response-execution-meta)

execution\_meta

object

Node-level execution metadata (only for terminal states)

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/api-reference/cloud/job/get-full-job-details.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/api-reference/cloud/job/get-full-job-details)

[List jobs with pagination and filtering\\ \\ 上一页](https://docs.comfy.org/zh/api-reference/cloud/job/list-jobs-with-pagination-and-filtering) [Get queue information\\ \\ 下一页](https://docs.comfy.org/zh/api-reference/cloud/job/get-queue-information)

⌘I