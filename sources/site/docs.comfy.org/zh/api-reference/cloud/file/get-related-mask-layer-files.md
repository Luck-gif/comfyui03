# Source: https://docs.comfy.org/zh/api-reference/cloud/file/get-related-mask-layer-files

Get related mask layer files

cURL

```
curl --request GET \
  --url https://cloud.comfy.org/api/files/mask-layers \
  --header 'X-API-Key: <api-key>'
```

```
import requests

url = "https://cloud.comfy.org/api/files/mask-layers"

headers = {"X-API-Key": "<api-key>"}

response = requests.get(url, headers=headers)

print(response.text)
```

```
const options = {method: 'GET', headers: {'X-API-Key': '<api-key>'}};

fetch('https://cloud.comfy.org/api/files/mask-layers', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/files/mask-layers",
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

	url := "https://cloud.comfy.org/api/files/mask-layers"

	req, _ := http.NewRequest("GET", url, nil)

	req.Header.Add("X-API-Key", "<api-key>")

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/files/mask-layers")
  .header("X-API-Key", "<api-key>")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/files/mask-layers")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true

request = Net::HTTP::Get.new(url)
request["X-API-Key"] = '<api-key>'

response = http.request(request)
puts response.read_body
```

200

404

```
{
  "mask": "<string>",
  "paint": "<string>",
  "painted": "<string>",
  "painted_masked": "<string>"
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

files

/

mask-layers

试一试

Get related mask layer files

cURL

```
curl --request GET \
  --url https://cloud.comfy.org/api/files/mask-layers \
  --header 'X-API-Key: <api-key>'
```

```
import requests

url = "https://cloud.comfy.org/api/files/mask-layers"

headers = {"X-API-Key": "<api-key>"}

response = requests.get(url, headers=headers)

print(response.text)
```

```
const options = {method: 'GET', headers: {'X-API-Key': '<api-key>'}};

fetch('https://cloud.comfy.org/api/files/mask-layers', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/files/mask-layers",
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

	url := "https://cloud.comfy.org/api/files/mask-layers"

	req, _ := http.NewRequest("GET", url, nil)

	req.Header.Add("X-API-Key", "<api-key>")

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/files/mask-layers")
  .header("X-API-Key", "<api-key>")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/files/mask-layers")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true

request = Net::HTTP::Get.new(url)
request["X-API-Key"] = '<api-key>'

response = http.request(request)
puts response.read_body
```

200

404

```
{
  "mask": "<string>",
  "paint": "<string>",
  "painted": "<string>",
  "painted_masked": "<string>"
}
```

```
{
  "code": "<string>",
  "message": "<string>"
}
```

#### 授权

[​](https://docs.comfy.org/zh/api-reference/cloud/file/get-related-mask-layer-files#authorization-x-api-key)

X-API-Key

string

header

必填

API key authentication. Generate an API key from your account settings at [https://platform.comfy.org/profile/api-keys](https://platform.comfy.org/profile/api-keys). Pass the key in the X-API-Key header.

#### 查询参数

[​](https://docs.comfy.org/zh/api-reference/cloud/file/get-related-mask-layer-files#parameter-filename)

filename

string

必填

Hash filename of any mask layer file

示例:

`"abc123def456.png"`

#### 响应

200

application/json

Success - Related mask layers returned

[​](https://docs.comfy.org/zh/api-reference/cloud/file/get-related-mask-layer-files#response-mask-one-of-0)

mask

string | null

Filename of the mask layer

[​](https://docs.comfy.org/zh/api-reference/cloud/file/get-related-mask-layer-files#response-paint-one-of-0)

paint

string | null

Filename of the paint strokes layer

[​](https://docs.comfy.org/zh/api-reference/cloud/file/get-related-mask-layer-files#response-painted-one-of-0)

painted

string | null

Filename of the painted image layer

[​](https://docs.comfy.org/zh/api-reference/cloud/file/get-related-mask-layer-files#response-painted-masked-one-of-0)

painted\_masked

string | null

Filename of the final composite layer

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/api-reference/cloud/file/get-related-mask-layer-files.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/api-reference/cloud/file/get-related-mask-layer-files)

[View a file\\ \\ 上一页](https://docs.comfy.org/zh/api-reference/cloud/file/view-a-file) [Upload an image file\\ \\ 下一页](https://docs.comfy.org/zh/api-reference/cloud/file/upload-an-image-file)

Ctrl+I