# Source: https://docs.comfy.org/zh/api-reference/cloud/asset/list-all-tags

List all tags

cURL

```
curl --request GET \
  --url 'https://cloud.comfy.org/api/tags?limit=100&order=count_desc&include_public=true' \
  --header 'X-API-Key: <api-key>'
```

```
import requests

url = "https://cloud.comfy.org/api/tags?limit=100&order=count_desc&include_public=true"

headers = {"X-API-Key": "<api-key>"}

response = requests.get(url, headers=headers)

print(response.text)
```

```
const options = {method: 'GET', headers: {'X-API-Key': '<api-key>'}};

fetch('https://cloud.comfy.org/api/tags?limit=100&order=count_desc&include_public=true', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/tags?limit=100&order=count_desc&include_public=true",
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

	url := "https://cloud.comfy.org/api/tags?limit=100&order=count_desc&include_public=true"

	req, _ := http.NewRequest("GET", url, nil)

	req.Header.Add("X-API-Key", "<api-key>")

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/tags?limit=100&order=count_desc&include_public=true")
  .header("X-API-Key", "<api-key>")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/tags?limit=100&order=count_desc&include_public=true")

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
  "tags": [
    {
      "name": "<string>",
      "count": 123
    }
  ],
  "total": 123,
  "has_more": true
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

tags

试一试

List all tags

cURL

```
curl --request GET \
  --url 'https://cloud.comfy.org/api/tags?limit=100&order=count_desc&include_public=true' \
  --header 'X-API-Key: <api-key>'
```

```
import requests

url = "https://cloud.comfy.org/api/tags?limit=100&order=count_desc&include_public=true"

headers = {"X-API-Key": "<api-key>"}

response = requests.get(url, headers=headers)

print(response.text)
```

```
const options = {method: 'GET', headers: {'X-API-Key': '<api-key>'}};

fetch('https://cloud.comfy.org/api/tags?limit=100&order=count_desc&include_public=true', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/tags?limit=100&order=count_desc&include_public=true",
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

	url := "https://cloud.comfy.org/api/tags?limit=100&order=count_desc&include_public=true"

	req, _ := http.NewRequest("GET", url, nil)

	req.Header.Add("X-API-Key", "<api-key>")

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/tags?limit=100&order=count_desc&include_public=true")
  .header("X-API-Key", "<api-key>")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/tags?limit=100&order=count_desc&include_public=true")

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
  "tags": [
    {
      "name": "<string>",
      "count": 123
    }
  ],
  "total": 123,
  "has_more": true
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

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/list-all-tags#authorization-x-api-key)

X-API-Key

string

header

必填

API key authentication. Generate an API key from your account settings at [https://platform.comfy.org/profile/api-keys](https://platform.comfy.org/profile/api-keys). Pass the key in the X-API-Key header.

#### 查询参数

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/list-all-tags#parameter-prefix)

prefix

string

Filter tags by prefix

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/list-all-tags#parameter-limit)

limit

integer

默认值:100

Maximum number of tags to return (1-1000)

必填范围: `1 <= x <= 1000`

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/list-all-tags#parameter-offset)

offset

integer

默认值:0

Number of tags to skip for pagination

必填范围: `x >= 0`

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/list-all-tags#parameter-order)

order

enum<string>

默认值:count\_desc

Sort order for tags

可用选项:

`count_desc`,

`name_asc`

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/list-all-tags#parameter-include-zero)

include\_zero

boolean

默认值:false

Include tags with zero usage count

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/list-all-tags#parameter-include-public)

include\_public

boolean

默认值:true

Whether to include public/shared assets when counting tags

#### 响应

200

application/json

Tags retrieved successfully

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/list-all-tags#response-tags)

tags

object\[\]

必填

List of tags

Show child attributes

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/list-all-tags#response-total)

total

integer

必填

Total number of tags

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/list-all-tags#response-has-more)

has\_more

boolean

必填

Whether more tags are available

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/api-reference/cloud/asset/list-all-tags.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/api-reference/cloud/asset/list-all-tags)

[Remove tags from asset\\ \\ 上一页](https://docs.comfy.org/zh/api-reference/cloud/asset/remove-tags-from-asset) [Get tag histogram for filtered assets\\ \\ 下一页](https://docs.comfy.org/zh/api-reference/cloud/asset/get-tag-histogram-for-filtered-assets)

Ctrl+I