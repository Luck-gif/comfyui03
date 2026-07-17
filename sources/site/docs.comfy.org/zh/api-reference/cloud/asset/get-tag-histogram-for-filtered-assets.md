# Source: https://docs.comfy.org/zh/api-reference/cloud/asset/get-tag-histogram-for-filtered-assets

Get tag histogram for filtered assets

cURL

```
curl --request GET \
  --url https://cloud.comfy.org/api/assets/tags/refine \
  --header 'X-API-Key: <api-key>'
```

```
import requests

url = "https://cloud.comfy.org/api/assets/tags/refine"

headers = {"X-API-Key": "<api-key>"}

response = requests.get(url, headers=headers)

print(response.text)
```

```
const options = {method: 'GET', headers: {'X-API-Key': '<api-key>'}};

fetch('https://cloud.comfy.org/api/assets/tags/refine', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/assets/tags/refine",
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

	url := "https://cloud.comfy.org/api/assets/tags/refine"

	req, _ := http.NewRequest("GET", url, nil)

	req.Header.Add("X-API-Key", "<api-key>")

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/assets/tags/refine")
  .header("X-API-Key", "<api-key>")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/assets/tags/refine")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true

request = Net::HTTP::Get.new(url)
request["X-API-Key"] = '<api-key>'

response = http.request(request)
puts response.read_body
```

200

400

401

500

```
{
  "tag_counts": {
    "checkpoint": 32,
    "lora": 193,
    "vae": 6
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

assets

/

tags

/

refine

试一试

Get tag histogram for filtered assets

cURL

```
curl --request GET \
  --url https://cloud.comfy.org/api/assets/tags/refine \
  --header 'X-API-Key: <api-key>'
```

```
import requests

url = "https://cloud.comfy.org/api/assets/tags/refine"

headers = {"X-API-Key": "<api-key>"}

response = requests.get(url, headers=headers)

print(response.text)
```

```
const options = {method: 'GET', headers: {'X-API-Key': '<api-key>'}};

fetch('https://cloud.comfy.org/api/assets/tags/refine', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/assets/tags/refine",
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

	url := "https://cloud.comfy.org/api/assets/tags/refine"

	req, _ := http.NewRequest("GET", url, nil)

	req.Header.Add("X-API-Key", "<api-key>")

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/assets/tags/refine")
  .header("X-API-Key", "<api-key>")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/assets/tags/refine")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true

request = Net::HTTP::Get.new(url)
request["X-API-Key"] = '<api-key>'

response = http.request(request)
puts response.read_body
```

200

400

401

500

```
{
  "tag_counts": {
    "checkpoint": 32,
    "lora": 193,
    "vae": 6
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

```
{
  "code": "<string>",
  "message": "<string>"
}
```

#### 授权

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/get-tag-histogram-for-filtered-assets#authorization-x-api-key)

X-API-Key

string

header

必填

API key authentication. Generate an API key from your account settings at [https://platform.comfy.org/profile/api-keys](https://platform.comfy.org/profile/api-keys). Pass the key in the X-API-Key header.

#### 查询参数

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/get-tag-histogram-for-filtered-assets#parameter-include-tags)

include\_tags

string\[\]

Filter assets that have ALL of these tags

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/get-tag-histogram-for-filtered-assets#parameter-exclude-tags)

exclude\_tags

string\[\]

Exclude assets that have ANY of these tags

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/get-tag-histogram-for-filtered-assets#parameter-name-contains)

name\_contains

string

Filter assets where name contains this substring (case-insensitive)

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/get-tag-histogram-for-filtered-assets#parameter-metadata-filter)

metadata\_filter

string

JSON object for filtering by metadata fields

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/get-tag-histogram-for-filtered-assets#parameter-limit)

limit

integer

默认值:100

Maximum number of tags to return (1-1000, default 100)

必填范围: `1 <= x <= 1000`

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/get-tag-histogram-for-filtered-assets#parameter-include-public)

include\_public

boolean

默认值:true

Whether to include public/shared assets in results

#### 响应

200

application/json

Success - Tag histogram returned

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/get-tag-histogram-for-filtered-assets#response-tag-counts)

tag\_counts

object

必填

Map of tag names to their occurrence counts on matching assets

Show child attributes

示例:

```
{ "checkpoint": 32, "lora": 193, "vae": 6 }
```

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/api-reference/cloud/asset/get-tag-histogram-for-filtered-assets.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/api-reference/cloud/asset/get-tag-histogram-for-filtered-assets)

[List all tags\\ \\ 上一页](https://docs.comfy.org/zh/api-reference/cloud/asset/list-all-tags) [Check if asset exists by hash\\ \\ 下一页](https://docs.comfy.org/zh/api-reference/cloud/asset/check-if-asset-exists-by-hash)

⌘I