# Source: https://docs.comfy.org/zh/api-reference/cloud/job/get-job-status

Get job status

cURL

```
curl --request GET \
  --url https://cloud.comfy.org/api/job/{job_id}/status \
  --header 'X-API-Key: <api-key>'
```

```
import requests

url = "https://cloud.comfy.org/api/job/{job_id}/status"

headers = {"X-API-Key": "<api-key>"}

response = requests.get(url, headers=headers)

print(response.text)
```

```
const options = {method: 'GET', headers: {'X-API-Key': '<api-key>'}};

fetch('https://cloud.comfy.org/api/job/{job_id}/status', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/job/{job_id}/status",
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

	url := "https://cloud.comfy.org/api/job/{job_id}/status"

	req, _ := http.NewRequest("GET", url, nil)

	req.Header.Add("X-API-Key", "<api-key>")

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/job/{job_id}/status")
  .header("X-API-Key", "<api-key>")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/job/{job_id}/status")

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
  "created_at": "2023-11-07T05:31:56Z",
  "updated_at": "2023-11-07T05:31:56Z",
  "last_state_update": "2023-11-07T05:31:56Z",
  "assigned_inference": "<string>",
  "error_message": "<string>"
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

job

/

{job\_id}

/

status

试一试

Get job status

cURL

```
curl --request GET \
  --url https://cloud.comfy.org/api/job/{job_id}/status \
  --header 'X-API-Key: <api-key>'
```

```
import requests

url = "https://cloud.comfy.org/api/job/{job_id}/status"

headers = {"X-API-Key": "<api-key>"}

response = requests.get(url, headers=headers)

print(response.text)
```

```
const options = {method: 'GET', headers: {'X-API-Key': '<api-key>'}};

fetch('https://cloud.comfy.org/api/job/{job_id}/status', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/job/{job_id}/status",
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

	url := "https://cloud.comfy.org/api/job/{job_id}/status"

	req, _ := http.NewRequest("GET", url, nil)

	req.Header.Add("X-API-Key", "<api-key>")

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/job/{job_id}/status")
  .header("X-API-Key", "<api-key>")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/job/{job_id}/status")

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
  "created_at": "2023-11-07T05:31:56Z",
  "updated_at": "2023-11-07T05:31:56Z",
  "last_state_update": "2023-11-07T05:31:56Z",
  "assigned_inference": "<string>",
  "error_message": "<string>"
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

[​](https://docs.comfy.org/zh/api-reference/cloud/job/get-job-status#authorization-x-api-key)

X-API-Key

string

header

必填

API key authentication. Generate an API key from your account settings at [https://platform.comfy.org/profile/api-keys](https://platform.comfy.org/profile/api-keys). Pass the key in the X-API-Key header.

#### 路径参数

[​](https://docs.comfy.org/zh/api-reference/cloud/job/get-job-status#parameter-job-id)

job\_id

string<uuid>

必填

The unique ID of the job

#### 响应

200

application/json

Success - Job status returned

Job status information

[​](https://docs.comfy.org/zh/api-reference/cloud/job/get-job-status#response-id)

id

string<uuid>

必填

The job ID

[​](https://docs.comfy.org/zh/api-reference/cloud/job/get-job-status#response-status)

status

enum<string>

必填

Current job status

可用选项:

`waiting_to_dispatch`,

`pending`,

`in_progress`,

`completed`,

`error`,

`cancelled`

[​](https://docs.comfy.org/zh/api-reference/cloud/job/get-job-status#response-created-at)

created\_at

string<date-time>

必填

When the job was created

[​](https://docs.comfy.org/zh/api-reference/cloud/job/get-job-status#response-updated-at)

updated\_at

string<date-time>

必填

When the job was last updated

[​](https://docs.comfy.org/zh/api-reference/cloud/job/get-job-status#response-last-state-update)

last\_state\_update

string<date-time>

When the job status was last changed

[​](https://docs.comfy.org/zh/api-reference/cloud/job/get-job-status#response-assigned-inference-one-of-0)

assigned\_inference

string | null

The inference instance assigned to this job (if any)

[​](https://docs.comfy.org/zh/api-reference/cloud/job/get-job-status#response-error-message-one-of-0)

error\_message

string | null

Error message if the job failed

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/api-reference/cloud/job/get-job-status.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/api-reference/cloud/job/get-job-status)

[Interrupt currently running jobs\\ \\ 上一页](https://docs.comfy.org/zh/api-reference/cloud/job/interrupt-currently-running-jobs) [View a file\\ \\ 下一页](https://docs.comfy.org/zh/api-reference/cloud/file/view-a-file)

Ctrl+I