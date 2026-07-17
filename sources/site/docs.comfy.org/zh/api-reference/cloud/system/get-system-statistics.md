# Source: https://docs.comfy.org/zh/api-reference/cloud/system/get-system-statistics

Get system statistics

cURL

```
curl --request GET \
  --url https://cloud.comfy.org/api/system_stats
```

```
import requests

url = "https://cloud.comfy.org/api/system_stats"

response = requests.get(url)

print(response.text)
```

```
const options = {method: 'GET'};

fetch('https://cloud.comfy.org/api/system_stats', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/system_stats",
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => "",
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 30,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => "GET",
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

	url := "https://cloud.comfy.org/api/system_stats"

	req, _ := http.NewRequest("GET", url, nil)

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/system_stats")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/system_stats")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true

request = Net::HTTP::Get.new(url)

response = http.request(request)
puts response.read_body
```

200

401

```
{
  "system": {
    "os": "<string>",
    "python_version": "<string>",
    "embedded_python": true,
    "comfyui_version": "<string>",
    "pytorch_version": "<string>",
    "argv": [
      "<string>"
    ],
    "ram_total": 123,
    "ram_free": 123,
    "comfyui_frontend_version": "<string>",
    "workflow_templates_version": "<string>",
    "cloud_version": "<string>"
  },
  "devices": [
    {
      "name": "<string>",
      "type": "<string>",
      "vram_total": 123,
      "vram_free": 123
    }
  ]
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

system\_stats

试一试

Get system statistics

cURL

```
curl --request GET \
  --url https://cloud.comfy.org/api/system_stats
```

```
import requests

url = "https://cloud.comfy.org/api/system_stats"

response = requests.get(url)

print(response.text)
```

```
const options = {method: 'GET'};

fetch('https://cloud.comfy.org/api/system_stats', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/system_stats",
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => "",
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 30,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => "GET",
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

	url := "https://cloud.comfy.org/api/system_stats"

	req, _ := http.NewRequest("GET", url, nil)

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/system_stats")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/system_stats")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true

request = Net::HTTP::Get.new(url)

response = http.request(request)
puts response.read_body
```

200

401

```
{
  "system": {
    "os": "<string>",
    "python_version": "<string>",
    "embedded_python": true,
    "comfyui_version": "<string>",
    "pytorch_version": "<string>",
    "argv": [
      "<string>"
    ],
    "ram_total": 123,
    "ram_free": 123,
    "comfyui_frontend_version": "<string>",
    "workflow_templates_version": "<string>",
    "cloud_version": "<string>"
  },
  "devices": [
    {
      "name": "<string>",
      "type": "<string>",
      "vram_total": 123,
      "vram_free": 123
    }
  ]
}
```

```
{
  "code": "<string>",
  "message": "<string>"
}
```

#### 响应

200

application/json

Success

System statistics response

[​](https://docs.comfy.org/zh/api-reference/cloud/system/get-system-statistics#response-system)

system

object

必填

Show child attributes

[​](https://docs.comfy.org/zh/api-reference/cloud/system/get-system-statistics#response-devices)

devices

object\[\]

必填

Show child attributes

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/api-reference/cloud/system/get-system-statistics.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/api-reference/cloud/system/get-system-statistics)

[Get current user information\\ \\ 上一页](https://docs.comfy.org/zh/api-reference/cloud/user/get-current-user-information)

⌘I