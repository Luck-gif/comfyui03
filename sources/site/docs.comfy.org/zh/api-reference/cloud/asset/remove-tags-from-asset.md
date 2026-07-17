# Source: https://docs.comfy.org/zh/api-reference/cloud/asset/remove-tags-from-asset

Remove tags from asset

cURL

```
curl --request DELETE \
  --url https://cloud.comfy.org/api/assets/{id}/tags \
  --header 'Content-Type: application/json' \
  --header 'X-API-Key: <api-key>' \
  --data '
{
  "tags": [
    "<string>"
  ]
}
'
```

```
import requests

url = "https://cloud.comfy.org/api/assets/{id}/tags"

payload = { "tags": ["<string>"] }
headers = {
    "X-API-Key": "<api-key>",
    "Content-Type": "application/json"
}

response = requests.delete(url, json=payload, headers=headers)

print(response.text)
```

```
const options = {
  method: 'DELETE',
  headers: {'X-API-Key': '<api-key>', 'Content-Type': 'application/json'},
  body: JSON.stringify({tags: ['<string>']})
};

fetch('https://cloud.comfy.org/api/assets/{id}/tags', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/assets/{id}/tags",
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => "",
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 30,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => "DELETE",
  CURLOPT_POSTFIELDS => json_encode([
    'tags' => [
        '<string>'
    ]
  ]),
  CURLOPT_HTTPHEADER => [
    "Content-Type: application/json",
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
	"strings"
	"net/http"
	"io"
)

func main() {

	url := "https://cloud.comfy.org/api/assets/{id}/tags"

	payload := strings.NewReader("{\n  \"tags\": [\n    \"<string>\"\n  ]\n}")

	req, _ := http.NewRequest("DELETE", url, payload)

	req.Header.Add("X-API-Key", "<api-key>")
	req.Header.Add("Content-Type", "application/json")

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.delete("https://cloud.comfy.org/api/assets/{id}/tags")
  .header("X-API-Key", "<api-key>")
  .header("Content-Type", "application/json")
  .body("{\n  \"tags\": [\n    \"<string>\"\n  ]\n}")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/assets/{id}/tags")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true

request = Net::HTTP::Delete.new(url)
request["X-API-Key"] = '<api-key>'
request["Content-Type"] = 'application/json'
request.body = "{\n  \"tags\": [\n    \"<string>\"\n  ]\n}"

response = http.request(request)
puts response.read_body
```

200

400

401

404

500

```
{
  "total_tags": [
    "<string>"
  ],
  "added": [
    "<string>"
  ],
  "removed": [
    "<string>"
  ],
  "already_present": [
    "<string>"
  ],
  "not_present": [
    "<string>"
  ]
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

```
{
  "code": "<string>",
  "message": "<string>"
}
```

DELETE

/

api

/

assets

/

{id}

/

tags

试一试

Remove tags from asset

cURL

```
curl --request DELETE \
  --url https://cloud.comfy.org/api/assets/{id}/tags \
  --header 'Content-Type: application/json' \
  --header 'X-API-Key: <api-key>' \
  --data '
{
  "tags": [
    "<string>"
  ]
}
'
```

```
import requests

url = "https://cloud.comfy.org/api/assets/{id}/tags"

payload = { "tags": ["<string>"] }
headers = {
    "X-API-Key": "<api-key>",
    "Content-Type": "application/json"
}

response = requests.delete(url, json=payload, headers=headers)

print(response.text)
```

```
const options = {
  method: 'DELETE',
  headers: {'X-API-Key': '<api-key>', 'Content-Type': 'application/json'},
  body: JSON.stringify({tags: ['<string>']})
};

fetch('https://cloud.comfy.org/api/assets/{id}/tags', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/assets/{id}/tags",
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => "",
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 30,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => "DELETE",
  CURLOPT_POSTFIELDS => json_encode([
    'tags' => [
        '<string>'
    ]
  ]),
  CURLOPT_HTTPHEADER => [
    "Content-Type: application/json",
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
	"strings"
	"net/http"
	"io"
)

func main() {

	url := "https://cloud.comfy.org/api/assets/{id}/tags"

	payload := strings.NewReader("{\n  \"tags\": [\n    \"<string>\"\n  ]\n}")

	req, _ := http.NewRequest("DELETE", url, payload)

	req.Header.Add("X-API-Key", "<api-key>")
	req.Header.Add("Content-Type", "application/json")

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.delete("https://cloud.comfy.org/api/assets/{id}/tags")
  .header("X-API-Key", "<api-key>")
  .header("Content-Type", "application/json")
  .body("{\n  \"tags\": [\n    \"<string>\"\n  ]\n}")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/assets/{id}/tags")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true

request = Net::HTTP::Delete.new(url)
request["X-API-Key"] = '<api-key>'
request["Content-Type"] = 'application/json'
request.body = "{\n  \"tags\": [\n    \"<string>\"\n  ]\n}"

response = http.request(request)
puts response.read_body
```

200

400

401

404

500

```
{
  "total_tags": [
    "<string>"
  ],
  "added": [
    "<string>"
  ],
  "removed": [
    "<string>"
  ],
  "already_present": [
    "<string>"
  ],
  "not_present": [
    "<string>"
  ]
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

```
{
  "code": "<string>",
  "message": "<string>"
}
```

#### 授权

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/remove-tags-from-asset#authorization-x-api-key)

X-API-Key

string

header

必填

API key authentication. Generate an API key from your account settings at [https://platform.comfy.org/profile/api-keys](https://platform.comfy.org/profile/api-keys). Pass the key in the X-API-Key header.

#### 路径参数

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/remove-tags-from-asset#parameter-id)

id

string<uuid>

必填

Asset ID

#### 请求体

application/json

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/remove-tags-from-asset#body-tags)

tags

string\[\]

必填

Tags to remove from the asset

Minimum array length: `1`

#### 响应

200

application/json

Tags removed successfully

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/remove-tags-from-asset#response-total-tags)

total\_tags

string\[\]

必填

All tags on the asset after the operation

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/remove-tags-from-asset#response-added)

added

string\[\]

Tags that were successfully added (for add operation)

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/remove-tags-from-asset#response-removed)

removed

string\[\]

Tags that were successfully removed (for remove operation)

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/remove-tags-from-asset#response-already-present)

already\_present

string\[\]

Tags that were already present (for add operation)

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/remove-tags-from-asset#response-not-present)

not\_present

string\[\]

Tags that were not present (for remove operation)

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/api-reference/cloud/asset/remove-tags-from-asset.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/api-reference/cloud/asset/remove-tags-from-asset)

[Add tags to asset\\ \\ 上一页](https://docs.comfy.org/zh/api-reference/cloud/asset/add-tags-to-asset) [List all tags\\ \\ 下一页](https://docs.comfy.org/zh/api-reference/cloud/asset/list-all-tags)

⌘I