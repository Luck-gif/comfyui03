# Source: https://docs.comfy.org/zh/api-reference/cloud/workflow/get-a-specific-subgraph-blueprint

Get a specific subgraph blueprint

cURL

```
curl --request GET \
  --url https://cloud.comfy.org/api/global_subgraphs/{id}
```

```
import requests

url = "https://cloud.comfy.org/api/global_subgraphs/{id}"

response = requests.get(url)

print(response.text)
```

```
const options = {method: 'GET'};

fetch('https://cloud.comfy.org/api/global_subgraphs/{id}', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/global_subgraphs/{id}",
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

	url := "https://cloud.comfy.org/api/global_subgraphs/{id}"

	req, _ := http.NewRequest("GET", url, nil)

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/global_subgraphs/{id}")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/global_subgraphs/{id}")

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
{
  "source": "<string>",
  "name": "<string>",
  "info": {
    "node_pack": "<string>"
  },
  "data": "<string>"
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

global\_subgraphs

/

{id}

试一试

Get a specific subgraph blueprint

cURL

```
curl --request GET \
  --url https://cloud.comfy.org/api/global_subgraphs/{id}
```

```
import requests

url = "https://cloud.comfy.org/api/global_subgraphs/{id}"

response = requests.get(url)

print(response.text)
```

```
const options = {method: 'GET'};

fetch('https://cloud.comfy.org/api/global_subgraphs/{id}', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://cloud.comfy.org/api/global_subgraphs/{id}",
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

	url := "https://cloud.comfy.org/api/global_subgraphs/{id}"

	req, _ := http.NewRequest("GET", url, nil)

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://cloud.comfy.org/api/global_subgraphs/{id}")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://cloud.comfy.org/api/global_subgraphs/{id}")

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
{
  "source": "<string>",
  "name": "<string>",
  "info": {
    "node_pack": "<string>"
  },
  "data": "<string>"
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

#### 路径参数

[​](https://docs.comfy.org/zh/api-reference/cloud/workflow/get-a-specific-subgraph-blueprint#parameter-id)

id

string

必填

The unique identifier of the subgraph blueprint

#### 响应

200

application/json

Success - Full subgraph data

Full data for a global subgraph blueprint

[​](https://docs.comfy.org/zh/api-reference/cloud/workflow/get-a-specific-subgraph-blueprint#response-source)

source

string

必填

Source type of the subgraph - "templates" for workflow templates or "custom\_node" for custom node subgraphs

[​](https://docs.comfy.org/zh/api-reference/cloud/workflow/get-a-specific-subgraph-blueprint#response-name)

name

string

必填

Display name of the subgraph blueprint

[​](https://docs.comfy.org/zh/api-reference/cloud/workflow/get-a-specific-subgraph-blueprint#response-info)

info

object

必填

Additional information about the subgraph

Show child attributes

[​](https://docs.comfy.org/zh/api-reference/cloud/workflow/get-a-specific-subgraph-blueprint#response-data)

data

string

必填

The full subgraph JSON data as a string

此页面对您有帮助吗？

是否

[建议编辑](https://github.com/comfy-org/docs/edit/main/zh/api-reference/cloud/workflow/get-a-specific-subgraph-blueprint.mdx) [提出问题](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/api-reference/cloud/workflow/get-a-specific-subgraph-blueprint)

[Get available subgraph blueprints\\ \\ 上一页](https://docs.comfy.org/zh/api-reference/cloud/workflow/get-available-subgraph-blueprints) [Get all node information\\ \\ 下一页](https://docs.comfy.org/zh/api-reference/cloud/node/get-all-node-information)

⌘I