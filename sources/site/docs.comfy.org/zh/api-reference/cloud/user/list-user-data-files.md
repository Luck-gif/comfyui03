# Source: https://docs.comfy.org/zh/api-reference/cloud/user/list-user-data-files

List user data files

cURL

```
curl --request GET \
  --url https://cloud.comfy.org/api/userdata \
  --header 'X-API-Key: <api-key>'
```

```
import requests

url = "https://cloud.comfy.org/api/userdata"

headers = {"X-API-Key": "<api-key>"}

response = requests.get(url, headers=headers)

print(response.text)
```

```
const options = {method: 'GET', headers: {'X-API-Key': '<api-key>'}};

fetch('https://cloud.comfy.org/api/userdata', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/userdata",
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

	url := "https://cloud.comfy.org/api/userdata"

	req, _ := http.NewRequest("GET", url, nil)

	req.Header.Add("X-API-Key", "<api-key>")

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/userdata")
  .header("X-API-Key", "<api-key>")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/userdata")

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

404

500

```
[
  {
    "path": "<string>",
    "size": 123,
    "modified": 123
  }
]
```

```
"<string>"
```

```
"<string>"
```

```
"<string>"
```

```
"<string>"
```

GET

/

api

/

userdata

试一试

List user data files

cURL

```
curl --request GET \
  --url https://cloud.comfy.org/api/userdata \
  --header 'X-API-Key: <api-key>'
```

```
import requests

url = "https://cloud.comfy.org/api/userdata"

headers = {"X-API-Key": "<api-key>"}

response = requests.get(url, headers=headers)

print(response.text)
```

```
const options = {method: 'GET', headers: {'X-API-Key': '<api-key>'}};

fetch('https://cloud.comfy.org/api/userdata', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/userdata",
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

	url := "https://cloud.comfy.org/api/userdata"

	req, _ := http.NewRequest("GET", url, nil)

	req.Header.Add("X-API-Key", "<api-key>")

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/userdata")
  .header("X-API-Key", "<api-key>")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/userdata")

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

404

500

```
[
  {
    "path": "<string>",
    "size": 123,
    "modified": 123
  }
]
```

```
"<string>"
```

```
"<string>"
```

```
"<string>"
```

```
"<string>"
```

#### 授权

[​](https://docs.comfy.org/zh/api-reference/cloud/user/list-user-data-files#authorization-x-api-key)

X-API-Key

string

header

必填

API key authentication. Generate an API key from your account settings at [https://platform.comfy.org/profile/api-keys](https://platform.comfy.org/profile/api-keys). Pass the key in the X-API-Key header.

#### 查询参数

[​](https://docs.comfy.org/zh/api-reference/cloud/user/list-user-data-files#parameter-dir)

dir

string

必填

The directory path to list files from. Must include trailing slash. Example: "workflows/" or "settings/"

[​](https://docs.comfy.org/zh/api-reference/cloud/user/list-user-data-files#parameter-recurse)

recurse

boolean

默认值:false

If true, include files in subdirectories. Otherwise only lists files directly in the specified directory.

[​](https://docs.comfy.org/zh/api-reference/cloud/user/list-user-data-files#parameter-split)

split

boolean

默认值:false

Whether to split file information by type. Note: Accepted for ComfyUI API compatibility but currently ignored.

[​](https://docs.comfy.org/zh/api-reference/cloud/user/list-user-data-files#parameter-full-info)

full\_info

boolean

默认值:false

Whether to return full file metadata. Note: Accepted for ComfyUI API compatibility but currently ignored (always returns full info).

#### 响应

200

application/json

A list of user data files.

[​](https://docs.comfy.org/zh/api-reference/cloud/user/list-user-data-files#response-items-path)

path

string

File name or path relative to the user directory.

[​](https://docs.comfy.org/zh/api-reference/cloud/user/list-user-data-files#response-items-size)

size

integer

File size in bytes.

[​](https://docs.comfy.org/zh/api-reference/cloud/user/list-user-data-files#response-items-modified)

modified

number<float>

UNIX timestamp of the last modification.

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/api-reference/cloud/user/list-user-data-files.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/api-reference/cloud/user/list-user-data-files)

[Check if asset exists by hash\\ \\ 上一页](https://docs.comfy.org/zh/api-reference/cloud/asset/check-if-asset-exists-by-hash) [Get user data file\\ \\ 下一页](https://docs.comfy.org/zh/api-reference/cloud/user/get-user-data-file)

⌘I