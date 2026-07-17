# Source: https://docs.comfy.org/zh/api-reference/cloud/model/get-model-preview-image

Get model preview image

cURL

```
curl --request GET \
  --url https://cloud.comfy.org/api/experiment/models/preview/{folder}/{path_index}/{filename}
```

```
import requests

url = "https://cloud.comfy.org/api/experiment/models/preview/{folder}/{path_index}/{filename}"

response = requests.get(url)

print(response.text)
```

```
const options = {method: 'GET'};

fetch('https://cloud.comfy.org/api/experiment/models/preview/{folder}/{path_index}/{filename}', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/experiment/models/preview/{folder}/{path_index}/{filename}",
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

	url := "https://cloud.comfy.org/api/experiment/models/preview/{folder}/{path_index}/{filename}"

	req, _ := http.NewRequest("GET", url, nil)

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/experiment/models/preview/{folder}/{path_index}/{filename}")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/experiment/models/preview/{folder}/{path_index}/{filename}")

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
"<string>"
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

preview

/

{folder}

/

{path\_index}

/

{filename}

试一试

Get model preview image

cURL

```
curl --request GET \
  --url https://cloud.comfy.org/api/experiment/models/preview/{folder}/{path_index}/{filename}
```

```
import requests

url = "https://cloud.comfy.org/api/experiment/models/preview/{folder}/{path_index}/{filename}"

response = requests.get(url)

print(response.text)
```

```
const options = {method: 'GET'};

fetch('https://cloud.comfy.org/api/experiment/models/preview/{folder}/{path_index}/{filename}', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/experiment/models/preview/{folder}/{path_index}/{filename}",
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

	url := "https://cloud.comfy.org/api/experiment/models/preview/{folder}/{path_index}/{filename}"

	req, _ := http.NewRequest("GET", url, nil)

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/experiment/models/preview/{folder}/{path_index}/{filename}")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/experiment/models/preview/{folder}/{path_index}/{filename}")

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
"<string>"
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

[​](https://docs.comfy.org/zh/api-reference/cloud/model/get-model-preview-image#parameter-folder)

folder

string

必填

The folder name containing the model

示例:

`"checkpoints"`

[​](https://docs.comfy.org/zh/api-reference/cloud/model/get-model-preview-image#parameter-path-index)

path\_index

integer

必填

The path index (usually 0 for cloud service)

示例:

`0`

[​](https://docs.comfy.org/zh/api-reference/cloud/model/get-model-preview-image#parameter-filename)

filename

string

必填

The model filename (with or without .webp extension)

示例:

`"model.safetensors"`

#### 响应

200

image/webp

Success - Model preview image

The response is of type `file`.

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/api-reference/cloud/model/get-model-preview-image.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/api-reference/cloud/model/get-model-preview-image)

[Get models in a specific folder\\ \\ 上一页](https://docs.comfy.org/zh/api-reference/cloud/model/get-models-in-a-specific-folder) [Manage execution history\\ \\ 下一页](https://docs.comfy.org/zh/api-reference/cloud/job/manage-execution-history)

⌘I