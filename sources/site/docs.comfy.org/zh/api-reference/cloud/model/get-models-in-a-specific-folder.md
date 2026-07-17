# Source: https://docs.comfy.org/zh/api-reference/cloud/model/get-models-in-a-specific-folder

Get models in a specific folder

cURL

```
curl --request GET \
  --url https://cloud.comfy.org/api/experiment/models/{folder}
```

```
import requests

url = "https://cloud.comfy.org/api/experiment/models/{folder}"

response = requests.get(url)

print(response.text)
```

```
const options = {method: 'GET'};

fetch('https://cloud.comfy.org/api/experiment/models/{folder}', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/experiment/models/{folder}",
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

	url := "https://cloud.comfy.org/api/experiment/models/{folder}"

	req, _ := http.NewRequest("GET", url, nil)

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/experiment/models/{folder}")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/experiment/models/{folder}")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true

request = Net::HTTP::Get.new(url)

response = http.request(request)
puts response.read_body
```

200

404

500

```
[
  {
    "name": "model.safetensors",
    "pathIndex": 0
  }
]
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

experiment

/

models

/

{folder}

试一试

Get models in a specific folder

cURL

```
curl --request GET \
  --url https://cloud.comfy.org/api/experiment/models/{folder}
```

```
import requests

url = "https://cloud.comfy.org/api/experiment/models/{folder}"

response = requests.get(url)

print(response.text)
```

```
const options = {method: 'GET'};

fetch('https://cloud.comfy.org/api/experiment/models/{folder}', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/experiment/models/{folder}",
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

	url := "https://cloud.comfy.org/api/experiment/models/{folder}"

	req, _ := http.NewRequest("GET", url, nil)

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/experiment/models/{folder}")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/experiment/models/{folder}")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true

request = Net::HTTP::Get.new(url)

response = http.request(request)
puts response.read_body
```

200

404

500

```
[
  {
    "name": "model.safetensors",
    "pathIndex": 0
  }
]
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

#### 路径参数

[​](https://docs.comfy.org/zh/api-reference/cloud/model/get-models-in-a-specific-folder#parameter-folder)

folder

string

必填

The folder name to list models from

示例:

`"checkpoints"`

#### 响应

200

application/json

Success - List of models in the folder

[​](https://docs.comfy.org/zh/api-reference/cloud/model/get-models-in-a-specific-folder#response-items-name)

name

string

必填

The filename of the model

示例:

`"model.safetensors"`

[​](https://docs.comfy.org/zh/api-reference/cloud/model/get-models-in-a-specific-folder#response-items-path-index)

pathIndex

integer

必填

Index of the path where this model is located

示例:

`0`

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/api-reference/cloud/model/get-models-in-a-specific-folder.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/api-reference/cloud/model/get-models-in-a-specific-folder)

[Get available model folders\\ \\ 上一页](https://docs.comfy.org/zh/api-reference/cloud/model/get-available-model-folders) [Get model preview image\\ \\ 下一页](https://docs.comfy.org/zh/api-reference/cloud/model/get-model-preview-image)

Ctrl+I