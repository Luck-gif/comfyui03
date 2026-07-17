# Source: https://docs.comfy.org/zh/api-reference/cloud/asset/get-asset-details

Get asset details

cURL

```
curl --request GET \
  --url https://cloud.comfy.org/api/assets/{id} \
  --header 'X-API-Key: <api-key>'
```

```
import requests

url = "https://cloud.comfy.org/api/assets/{id}"

headers = {"X-API-Key": "<api-key>"}

response = requests.get(url, headers=headers)

print(response.text)
```

```
const options = {method: 'GET', headers: {'X-API-Key': '<api-key>'}};

fetch('https://cloud.comfy.org/api/assets/{id}', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/assets/{id}",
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

	url := "https://cloud.comfy.org/api/assets/{id}"

	req, _ := http.NewRequest("GET", url, nil)

	req.Header.Add("X-API-Key", "<api-key>")

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/assets/{id}")
  .header("X-API-Key", "<api-key>")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/assets/{id}")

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

{id}

试一试

Get asset details

cURL

```
curl --request GET \
  --url https://cloud.comfy.org/api/assets/{id} \
  --header 'X-API-Key: <api-key>'
```

```
import requests

url = "https://cloud.comfy.org/api/assets/{id}"

headers = {"X-API-Key": "<api-key>"}

response = requests.get(url, headers=headers)

print(response.text)
```

```
const options = {method: 'GET', headers: {'X-API-Key': '<api-key>'}};

fetch('https://cloud.comfy.org/api/assets/{id}', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/assets/{id}",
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

	url := "https://cloud.comfy.org/api/assets/{id}"

	req, _ := http.NewRequest("GET", url, nil)

	req.Header.Add("X-API-Key", "<api-key>")

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/assets/{id}")
  .header("X-API-Key", "<api-key>")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/assets/{id}")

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

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/get-asset-details#authorization-x-api-key)

X-API-Key

string

header

必填

API key authentication. Generate an API key from your account settings at [https://platform.comfy.org/profile/api-keys](https://platform.comfy.org/profile/api-keys). Pass the key in the X-API-Key header.

#### 路径参数

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/get-asset-details#parameter-id)

id

string<uuid>

必填

Asset ID

#### 响应

200

application/json

Asset details retrieved successfully

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/get-asset-details#response-id)

id

string<uuid>

必填

Unique identifier for the asset

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/get-asset-details#response-name)

name

string

必填

Name of the asset file

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/get-asset-details#response-size)

size

integer<int64>

必填

Size of the asset in bytes

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/get-asset-details#response-created-at)

created\_at

string<date-time>

必填

Timestamp when the asset was created

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/get-asset-details#response-updated-at)

updated\_at

string<date-time>

必填

Timestamp when the asset was last updated

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/get-asset-details#response-asset-hash)

asset\_hash

string

Blake3 hash of the asset content

Pattern: `^blake3:[a-f0-9]{64}$`

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/get-asset-details#response-mime-type)

mime\_type

string

MIME type of the asset

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/get-asset-details#response-tags)

tags

string\[\]

Tags associated with the asset

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/get-asset-details#response-user-metadata)

user\_metadata

object

Custom user metadata for the asset

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/get-asset-details#response-preview-url)

preview\_url

string<uri>

URL for asset preview/thumbnail

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/get-asset-details#response-preview-id-one-of-0)

preview\_id

string<uuid> | null

ID of the preview asset if available

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/get-asset-details#response-prompt-id-one-of-0)

prompt\_id

string<uuid> | null

ID of the job/prompt that created this asset, if available

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/get-asset-details#response-last-access-time)

last\_access\_time

string<date-time>

Timestamp when the asset was last accessed

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/get-asset-details#response-is-immutable)

is\_immutable

boolean

Whether this asset is immutable (cannot be modified or deleted)

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/api-reference/cloud/asset/get-asset-details.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/api-reference/cloud/asset/get-asset-details)

[Initiate background download for large files\\ \\ 上一页](https://docs.comfy.org/zh/api-reference/cloud/asset/initiate-background-download-for-large-files) [Update asset metadata\\ \\ 下一页](https://docs.comfy.org/zh/api-reference/cloud/asset/update-asset-metadata)

⌘I