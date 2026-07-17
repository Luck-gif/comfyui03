# Source: https://docs.comfy.org/zh/api-reference/cloud/asset/list-user-assets

List user assets

cURL

```
curl --request GET \
  --url 'https://cloud.comfy.org/api/assets?limit=20&sort=created_at&order=desc&include_public=true' \
  --header 'X-API-Key: <api-key>'
```

```
import requests

url = "https://cloud.comfy.org/api/assets?limit=20&sort=created_at&order=desc&include_public=true"

headers = {"X-API-Key": "<api-key>"}

response = requests.get(url, headers=headers)

print(response.text)
```

```
const options = {method: 'GET', headers: {'X-API-Key': '<api-key>'}};

fetch('https://cloud.comfy.org/api/assets?limit=20&sort=created_at&order=desc&include_public=true', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/assets?limit=20&sort=created_at&order=desc&include_public=true",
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

	url := "https://cloud.comfy.org/api/assets?limit=20&sort=created_at&order=desc&include_public=true"

	req, _ := http.NewRequest("GET", url, nil)

	req.Header.Add("X-API-Key", "<api-key>")

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/assets?limit=20&sort=created_at&order=desc&include_public=true")
  .header("X-API-Key", "<api-key>")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/assets?limit=20&sort=created_at&order=desc&include_public=true")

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
  "assets": [
    {
      "id": "3c90c3cc-0d44-4b50-8888-8dd25736052a",
      "name": "<string>",
      "size": 123,
      "created_at": "2023-11-07T05:31:56Z",
      "updated_at": "2023-11-07T05:31:56Z",
      "asset_hash": "<string>",
      "mime_type": "<string>",
      "tags": [
        "<string>"
      ],
      "user_metadata": {},
      "preview_url": "<string>",
      "preview_id": "3c90c3cc-0d44-4b50-8888-8dd25736052a",
      "prompt_id": "3c90c3cc-0d44-4b50-8888-8dd25736052a",
      "last_access_time": "2023-11-07T05:31:56Z",
      "is_immutable": true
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

assets

试一试

List user assets

cURL

```
curl --request GET \
  --url 'https://cloud.comfy.org/api/assets?limit=20&sort=created_at&order=desc&include_public=true' \
  --header 'X-API-Key: <api-key>'
```

```
import requests

url = "https://cloud.comfy.org/api/assets?limit=20&sort=created_at&order=desc&include_public=true"

headers = {"X-API-Key": "<api-key>"}

response = requests.get(url, headers=headers)

print(response.text)
```

```
const options = {method: 'GET', headers: {'X-API-Key': '<api-key>'}};

fetch('https://cloud.comfy.org/api/assets?limit=20&sort=created_at&order=desc&include_public=true', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/assets?limit=20&sort=created_at&order=desc&include_public=true",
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

	url := "https://cloud.comfy.org/api/assets?limit=20&sort=created_at&order=desc&include_public=true"

	req, _ := http.NewRequest("GET", url, nil)

	req.Header.Add("X-API-Key", "<api-key>")

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/assets?limit=20&sort=created_at&order=desc&include_public=true")
  .header("X-API-Key", "<api-key>")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/assets?limit=20&sort=created_at&order=desc&include_public=true")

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
  "assets": [
    {
      "id": "3c90c3cc-0d44-4b50-8888-8dd25736052a",
      "name": "<string>",
      "size": 123,
      "created_at": "2023-11-07T05:31:56Z",
      "updated_at": "2023-11-07T05:31:56Z",
      "asset_hash": "<string>",
      "mime_type": "<string>",
      "tags": [
        "<string>"
      ],
      "user_metadata": {},
      "preview_url": "<string>",
      "preview_id": "3c90c3cc-0d44-4b50-8888-8dd25736052a",
      "prompt_id": "3c90c3cc-0d44-4b50-8888-8dd25736052a",
      "last_access_time": "2023-11-07T05:31:56Z",
      "is_immutable": true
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

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/list-user-assets#authorization-x-api-key)

X-API-Key

string

header

必填

API key authentication. Generate an API key from your account settings at [https://platform.comfy.org/profile/api-keys](https://platform.comfy.org/profile/api-keys). Pass the key in the X-API-Key header.

#### 查询参数

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/list-user-assets#parameter-include-tags)

include\_tags

string\[\]

Filter assets that have ALL of these tags

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/list-user-assets#parameter-exclude-tags)

exclude\_tags

string\[\]

Exclude assets that have ANY of these tags

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/list-user-assets#parameter-name-contains)

name\_contains

string

Filter assets where name contains this substring (case-insensitive)

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/list-user-assets#parameter-metadata-filter)

metadata\_filter

string

JSON object for filtering by metadata fields

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/list-user-assets#parameter-limit)

limit

integer

默认值:20

Maximum number of assets to return (1-500)

必填范围: `1 <= x <= 500`

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/list-user-assets#parameter-offset)

offset

integer

默认值:0

Number of assets to skip for pagination

必填范围: `x >= 0`

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/list-user-assets#parameter-sort)

sort

enum<string>

默认值:created\_at

Field to sort by

可用选项:

`name`,

`created_at`,

`updated_at`,

`size`,

`last_access_time`

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/list-user-assets#parameter-order)

order

enum<string>

默认值:desc

Sort order

可用选项:

`asc`,

`desc`

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/list-user-assets#parameter-include-public)

include\_public

boolean

默认值:true

Whether to include public/shared assets in results

#### 响应

200

application/json

Success - Assets returned

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/list-user-assets#response-assets)

assets

object\[\]

必填

List of assets matching the query

Show child attributes

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/list-user-assets#response-total)

total

integer

必填

Total number of assets matching the filters

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/list-user-assets#response-has-more)

has\_more

boolean

必填

Whether more assets are available beyond this page

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/api-reference/cloud/asset/list-user-assets.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/api-reference/cloud/asset/list-user-assets)

[Upload a mask image\\ \\ 上一页](https://docs.comfy.org/zh/api-reference/cloud/file/upload-a-mask-image) [Upload a new asset\\ \\ 下一页](https://docs.comfy.org/zh/api-reference/cloud/asset/upload-a-new-asset)

Ctrl+I