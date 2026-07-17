# Source: https://docs.comfy.org/zh/api-reference/cloud/model/get-available-model-folders

Get available model folders

cURL

```
curl --request GET \
  --url https://cloud.comfy.org/api/experiment/models
```

```
import requests

url = "https://cloud.comfy.org/api/experiment/models"

response = requests.get(url)

print(response.text)
```

```
const options = {method: 'GET'};

fetch('https://cloud.comfy.org/api/experiment/models', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/experiment/models",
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

	url := "https://cloud.comfy.org/api/experiment/models"

	req, _ := http.NewRequest("GET", url, nil)

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/experiment/models")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/experiment/models")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true

request = Net::HTTP::Get.new(url)

response = http.request(request)
puts response.read_body
```

200

500

```
[
  {
    "name": "checkpoints",
    "folders": [
      "checkpoints"
    ]
  }
]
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

experiment

/

models

试一试

Get available model folders

cURL

```
curl --request GET \
  --url https://cloud.comfy.org/api/experiment/models
```

```
import requests

url = "https://cloud.comfy.org/api/experiment/models"

response = requests.get(url)

print(response.text)
```

```
const options = {method: 'GET'};

fetch('https://cloud.comfy.org/api/experiment/models', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/experiment/models",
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

	url := "https://cloud.comfy.org/api/experiment/models"

	req, _ := http.NewRequest("GET", url, nil)

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/experiment/models")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/experiment/models")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true

request = Net::HTTP::Get.new(url)

response = http.request(request)
puts response.read_body
```

200

500

```
[
  {
    "name": "checkpoints",
    "folders": [
      "checkpoints"
    ]
  }
]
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

Success - List of model folders

[​](https://docs.comfy.org/zh/api-reference/cloud/model/get-available-model-folders#response-items-name)

name

string

必填

The name of the model folder

示例:

`"checkpoints"`

[​](https://docs.comfy.org/zh/api-reference/cloud/model/get-available-model-folders#response-items-folders)

folders

string\[\]

必填

List of paths where models of this type are stored

示例:

```
["checkpoints"]
```

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/api-reference/cloud/model/get-available-model-folders.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/api-reference/cloud/model/get-available-model-folders)

[Get server feature flags\\ \\ 上一页](https://docs.comfy.org/zh/api-reference/cloud/node/get-server-feature-flags) [Get models in a specific folder\\ \\ 下一页](https://docs.comfy.org/zh/api-reference/cloud/model/get-models-in-a-specific-folder)

Ctrl+I