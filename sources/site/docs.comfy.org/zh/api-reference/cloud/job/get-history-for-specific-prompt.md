# Source: https://docs.comfy.org/zh/api-reference/cloud/job/get-history-for-specific-prompt

Get history for specific prompt

cURL

```
curl --request GET \
  --url https://cloud.comfy.org/api/history_v2/{prompt_id} \
  --header 'X-API-Key: <api-key>'
```

```
import requests

url = "https://cloud.comfy.org/api/history_v2/{prompt_id}"

headers = {"X-API-Key": "<api-key>"}

response = requests.get(url, headers=headers)

print(response.text)
```

```
const options = {method: 'GET', headers: {'X-API-Key': '<api-key>'}};

fetch('https://cloud.comfy.org/api/history_v2/{prompt_id}', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/history_v2/{prompt_id}",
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

	url := "https://cloud.comfy.org/api/history_v2/{prompt_id}"

	req, _ := http.NewRequest("GET", url, nil)

	req.Header.Add("X-API-Key", "<api-key>")

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/history_v2/{prompt_id}")
  .header("X-API-Key", "<api-key>")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/history_v2/{prompt_id}")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true

request = Net::HTTP::Get.new(url)
request["X-API-Key"] = '<api-key>'

response = http.request(request)
puts response.read_body
```

200

401

404

500

```
{}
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

history\_v2

/

{prompt\_id}

试一试

Get history for specific prompt

cURL

```
curl --request GET \
  --url https://cloud.comfy.org/api/history_v2/{prompt_id} \
  --header 'X-API-Key: <api-key>'
```

```
import requests

url = "https://cloud.comfy.org/api/history_v2/{prompt_id}"

headers = {"X-API-Key": "<api-key>"}

response = requests.get(url, headers=headers)

print(response.text)
```

```
const options = {method: 'GET', headers: {'X-API-Key': '<api-key>'}};

fetch('https://cloud.comfy.org/api/history_v2/{prompt_id}', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/history_v2/{prompt_id}",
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

	url := "https://cloud.comfy.org/api/history_v2/{prompt_id}"

	req, _ := http.NewRequest("GET", url, nil)

	req.Header.Add("X-API-Key", "<api-key>")

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/history_v2/{prompt_id}")
  .header("X-API-Key", "<api-key>")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/history_v2/{prompt_id}")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true

request = Net::HTTP::Get.new(url)
request["X-API-Key"] = '<api-key>'

response = http.request(request)
puts response.read_body
```

200

401

404

500

```
{}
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

[​](https://docs.comfy.org/zh/api-reference/cloud/job/get-history-for-specific-prompt#authorization-x-api-key)

X-API-Key

string

header

必填

API key authentication. Generate an API key from your account settings at [https://platform.comfy.org/profile/api-keys](https://platform.comfy.org/profile/api-keys). Pass the key in the X-API-Key header.

#### 路径参数

[​](https://docs.comfy.org/zh/api-reference/cloud/job/get-history-for-specific-prompt#parameter-prompt-id)

prompt\_id

string

必填

The prompt ID to retrieve history for

#### 响应

200

application/json

Success - History for prompt retrieved

Detailed execution history response for a specific prompt. Returns a dictionary with prompt\_id as key and full history data as value.

[​](https://docs.comfy.org/zh/api-reference/cloud/job/get-history-for-specific-prompt#response-additional-properties)

{key}

object

History entry with full prompt data

Show child attributes

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/api-reference/cloud/job/get-history-for-specific-prompt.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/api-reference/cloud/job/get-history-for-specific-prompt)

[Get execution history (v2)\\ \\ 上一页](https://docs.comfy.org/zh/api-reference/cloud/job/get-execution-history-v2) [List jobs with pagination and filtering\\ \\ 下一页](https://docs.comfy.org/zh/api-reference/cloud/job/list-jobs-with-pagination-and-filtering)

Ctrl+I