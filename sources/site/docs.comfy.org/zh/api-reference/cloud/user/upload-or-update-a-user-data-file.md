# Source: https://docs.comfy.org/zh/api-reference/cloud/user/upload-or-update-a-user-data-file

Upload or update a user data file

cURL

```
curl --request POST \
  --url 'https://cloud.comfy.org/api/userdata/{file}?overwrite=true&full_info=false' \
  --header 'Content-Type: application/octet-stream' \
  --header 'X-API-Key: <api-key>' \
  --data '"<string>"'
```

```
import requests

url = "https://cloud.comfy.org/api/userdata/{file}?overwrite=true&full_info=false"

payload = "<string>"
headers = {
    "X-API-Key": "<api-key>",
    "Content-Type": "application/octet-stream"
}

response = requests.post(url, json=payload, headers=headers)

print(response.text)
```

```
const options = {
  method: 'POST',
  headers: {'X-API-Key': '<api-key>', 'Content-Type': 'application/octet-stream'},
  body: JSON.stringify('<string>')
};

fetch('https://cloud.comfy.org/api/userdata/{file}?overwrite=true&full_info=false', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/userdata/{file}?overwrite=true&full_info=false",
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => "",
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 30,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => "POST",
  CURLOPT_POSTFIELDS => json_encode('<string>'),
  CURLOPT_HTTPHEADER => [
    "Content-Type: application/octet-stream",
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

	url := "https://cloud.comfy.org/api/userdata/{file}?overwrite=true&full_info=false"

	payload := strings.NewReader("\"<string>\"")

	req, _ := http.NewRequest("POST", url, payload)

	req.Header.Add("X-API-Key", "<api-key>")
	req.Header.Add("Content-Type", "application/octet-stream")

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.post("https://cloud.comfy.org/api/userdata/{file}?overwrite=true&full_info=false")
  .header("X-API-Key", "<api-key>")
  .header("Content-Type", "application/octet-stream")
  .body("\"<string>\"")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/userdata/{file}?overwrite=true&full_info=false")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true

request = Net::HTTP::Post.new(url)
request["X-API-Key"] = '<api-key>'
request["Content-Type"] = 'application/octet-stream'
request.body = "\"<string>\""

response = http.request(request)
puts response.read_body
```

200

400

401

403

409

500

```
{
  "path": "<string>",
  "size": 123,
  "modified": "2023-11-07T05:31:56Z"
}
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

```
"<string>"
```

POST

/

api

/

userdata

/

{file}

试一试

Upload or update a user data file

cURL

```
curl --request POST \
  --url 'https://cloud.comfy.org/api/userdata/{file}?overwrite=true&full_info=false' \
  --header 'Content-Type: application/octet-stream' \
  --header 'X-API-Key: <api-key>' \
  --data '"<string>"'
```

```
import requests

url = "https://cloud.comfy.org/api/userdata/{file}?overwrite=true&full_info=false"

payload = "<string>"
headers = {
    "X-API-Key": "<api-key>",
    "Content-Type": "application/octet-stream"
}

response = requests.post(url, json=payload, headers=headers)

print(response.text)
```

```
const options = {
  method: 'POST',
  headers: {'X-API-Key': '<api-key>', 'Content-Type': 'application/octet-stream'},
  body: JSON.stringify('<string>')
};

fetch('https://cloud.comfy.org/api/userdata/{file}?overwrite=true&full_info=false', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/userdata/{file}?overwrite=true&full_info=false",
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => "",
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 30,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => "POST",
  CURLOPT_POSTFIELDS => json_encode('<string>'),
  CURLOPT_HTTPHEADER => [
    "Content-Type: application/octet-stream",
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

	url := "https://cloud.comfy.org/api/userdata/{file}?overwrite=true&full_info=false"

	payload := strings.NewReader("\"<string>\"")

	req, _ := http.NewRequest("POST", url, payload)

	req.Header.Add("X-API-Key", "<api-key>")
	req.Header.Add("Content-Type", "application/octet-stream")

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.post("https://cloud.comfy.org/api/userdata/{file}?overwrite=true&full_info=false")
  .header("X-API-Key", "<api-key>")
  .header("Content-Type", "application/octet-stream")
  .body("\"<string>\"")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/userdata/{file}?overwrite=true&full_info=false")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true

request = Net::HTTP::Post.new(url)
request["X-API-Key"] = '<api-key>'
request["Content-Type"] = 'application/octet-stream'
request.body = "\"<string>\""

response = http.request(request)
puts response.read_body
```

200

400

401

403

409

500

```
{
  "path": "<string>",
  "size": 123,
  "modified": "2023-11-07T05:31:56Z"
}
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

```
"<string>"
```

#### 授权

[​](https://docs.comfy.org/zh/api-reference/cloud/user/upload-or-update-a-user-data-file#authorization-x-api-key)

X-API-Key

string

header

必填

API key authentication. Generate an API key from your account settings at [https://platform.comfy.org/profile/api-keys](https://platform.comfy.org/profile/api-keys). Pass the key in the X-API-Key header.

#### 路径参数

[​](https://docs.comfy.org/zh/api-reference/cloud/user/upload-or-update-a-user-data-file#parameter-file)

file

string

必填

The target file path (URL encoded if necessary).

#### 查询参数

[​](https://docs.comfy.org/zh/api-reference/cloud/user/upload-or-update-a-user-data-file#parameter-overwrite)

overwrite

enum<string>

默认值:true

If "false", prevents overwriting existing files. Defaults to "true".

可用选项:

`true`,

`false`

[​](https://docs.comfy.org/zh/api-reference/cloud/user/upload-or-update-a-user-data-file#parameter-full-info)

full\_info

enum<string>

默认值:false

If "true", returns detailed file info; if "false", returns only the relative path.

可用选项:

`true`,

`false`

#### 请求体

application/octet-stream

The body is of type `file`.

#### 响应

200

application/json

File uploaded successfully.

[​](https://docs.comfy.org/zh/api-reference/cloud/user/upload-or-update-a-user-data-file#response-path)

path

string

[​](https://docs.comfy.org/zh/api-reference/cloud/user/upload-or-update-a-user-data-file#response-size)

size

integer

[​](https://docs.comfy.org/zh/api-reference/cloud/user/upload-or-update-a-user-data-file#response-modified)

modified

string<date-time>

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/api-reference/cloud/user/upload-or-update-a-user-data-file.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/api-reference/cloud/user/upload-or-update-a-user-data-file)

[Get user data file\\ \\ 上一页](https://docs.comfy.org/zh/api-reference/cloud/user/get-user-data-file) [Delete a user data file\\ \\ 下一页](https://docs.comfy.org/zh/api-reference/cloud/user/delete-a-user-data-file)

Ctrl+I