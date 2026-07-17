# Source: https://docs.comfy.org/zh/api-reference/cloud/asset/check-if-asset-exists-by-hash

Check if asset exists by hash

cURL

```
curl --request HEAD \
  --url https://cloud.comfy.org/api/assets/hash/{hash} \
  --header 'X-API-Key: <api-key>'
```

```
import requests

url = "https://cloud.comfy.org/api/assets/hash/{hash}"

headers = {"X-API-Key": "<api-key>"}

response = requests.head(url, headers=headers)

print(response.text)
```

```
const options = {method: 'HEAD', headers: {'X-API-Key': '<api-key>'}};

fetch('https://cloud.comfy.org/api/assets/hash/{hash}', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/assets/hash/{hash}",
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => "",
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 30,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => "HEAD",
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

	url := "https://cloud.comfy.org/api/assets/hash/{hash}"

	req, _ := http.NewRequest("HEAD", url, nil)

	req.Header.Add("X-API-Key", "<api-key>")

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.head("https://cloud.comfy.org/api/assets/hash/{hash}")
  .header("X-API-Key", "<api-key>")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/assets/hash/{hash}")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true

request = Net::HTTP::Head.new(url)
request["X-API-Key"] = '<api-key>'

response = http.request(request)
puts response.read_body
```

400

401

500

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

HEAD

/

api

/

assets

/

hash

/

{hash}

试一试

Check if asset exists by hash

cURL

```
curl --request HEAD \
  --url https://cloud.comfy.org/api/assets/hash/{hash} \
  --header 'X-API-Key: <api-key>'
```

```
import requests

url = "https://cloud.comfy.org/api/assets/hash/{hash}"

headers = {"X-API-Key": "<api-key>"}

response = requests.head(url, headers=headers)

print(response.text)
```

```
const options = {method: 'HEAD', headers: {'X-API-Key': '<api-key>'}};

fetch('https://cloud.comfy.org/api/assets/hash/{hash}', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/assets/hash/{hash}",
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => "",
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 30,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => "HEAD",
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

	url := "https://cloud.comfy.org/api/assets/hash/{hash}"

	req, _ := http.NewRequest("HEAD", url, nil)

	req.Header.Add("X-API-Key", "<api-key>")

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.head("https://cloud.comfy.org/api/assets/hash/{hash}")
  .header("X-API-Key", "<api-key>")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/assets/hash/{hash}")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true

request = Net::HTTP::Head.new(url)
request["X-API-Key"] = '<api-key>'

response = http.request(request)
puts response.read_body
```

400

401

500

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

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/check-if-asset-exists-by-hash#authorization-x-api-key)

X-API-Key

string

header

必填

API key authentication. Generate an API key from your account settings at [https://platform.comfy.org/profile/api-keys](https://platform.comfy.org/profile/api-keys). Pass the key in the X-API-Key header.

#### 路径参数

[​](https://docs.comfy.org/zh/api-reference/cloud/asset/check-if-asset-exists-by-hash#parameter-hash)

hash

string

必填

Blake3 hash of the asset in format 'blake3:hex\_digest'

Pattern: `^blake3:[a-f0-9]{64}$`

示例:

`"blake3:a1b2c3d4e5f6789012345678901234567890123456789012345678901234"`

#### 响应

200

Asset exists

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/api-reference/cloud/asset/check-if-asset-exists-by-hash.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/api-reference/cloud/asset/check-if-asset-exists-by-hash)

[Get tag histogram for filtered assets\\ \\ 上一页](https://docs.comfy.org/zh/api-reference/cloud/asset/get-tag-histogram-for-filtered-assets) [List user data files\\ \\ 下一页](https://docs.comfy.org/zh/api-reference/cloud/user/list-user-data-files)

⌘I