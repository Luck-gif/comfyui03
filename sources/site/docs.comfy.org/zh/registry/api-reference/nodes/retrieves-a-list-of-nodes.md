# Source: https://docs.comfy.org/zh/registry/api-reference/nodes/retrieves-a-list-of-nodes

Retrieves a list of nodes

cURL

```
curl --request GET \
  --url 'https://api.comfy.org/nodes?page=1&limit=10'
```

```
import requests

url = "https://api.comfy.org/nodes?page=1&limit=10"

response = requests.get(url)

print(response.text)
```

```
const options = {method: 'GET'};

fetch('https://api.comfy.org/nodes?page=1&limit=10', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://api.comfy.org/nodes?page=1&limit=10",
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

	url := "https://api.comfy.org/nodes?page=1&limit=10"

	req, _ := http.NewRequest("GET", url, nil)

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://api.comfy.org/nodes?page=1&limit=10")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://api.comfy.org/nodes?page=1&limit=10")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true

request = Net::HTTP::Get.new(url)

response = http.request(request)
puts response.read_body
```

200

500

```
{
  "limit": 123,
  "nodes": [
    {
      "author": "<string>",
      "banner_url": "<string>",
      "category": "<string>",
      "created_at": "2023-11-07T05:31:56Z",
      "description": "<string>",
      "downloads": 123,
      "github_stars": 123,
      "icon": "<string>",
      "id": "<string>",
      "latest_version": {
        "changelog": "<string>",
        "comfy_node_extract_status": "<string>",
        "createdAt": "2023-11-07T05:31:56Z",
        "dependencies": [
          "<string>"
        ],
        "deprecated": true,
        "downloadUrl": "<string>",
        "id": "<string>",
        "node_id": "<string>",
        "status_reason": "<string>",
        "supported_accelerators": [
          "<string>"
        ],
        "supported_comfyui_frontend_version": "<string>",
        "supported_comfyui_version": "<string>",
        "supported_os": [
          "<string>"
        ],
        "tags": [
          "<string>"
        ],
        "tags_admin": [
          "<string>"
        ],
        "version": "<string>"
      },
      "license": "<string>",
      "name": "<string>",
      "preempted_comfy_node_names": [
        "<string>"
      ],
      "publisher": {
        "createdAt": "2023-11-07T05:31:56Z",
        "description": "<string>",
        "id": "<string>",
        "logo": "<string>",
        "members": [
          {
            "id": "<string>",
            "role": "<string>",
            "user": {
              "email": "<string>",
              "id": "<string>",
              "name": "<string>"
            }
          }
        ],
        "name": "<string>",
        "source_code_repo": "<string>",
        "support": "<string>",
        "website": "<string>"
      },
      "rating": 123,
      "repository": "<string>",
      "search_ranking": 123,
      "status_detail": "<string>",
      "supported_accelerators": [
        "<string>"
      ],
      "supported_comfyui_frontend_version": "<string>",
      "supported_comfyui_version": "<string>",
      "supported_os": [
        "<string>"
      ],
      "tags": [
        "<string>"
      ],
      "tags_admin": [
        "<string>"
      ],
      "translations": {}
    }
  ],
  "page": 123,
  "total": 123,
  "totalPages": 123
}
```

```
{
  "error": "<string>",
  "message": "<string>"
}
```

GET

/

nodes

Try it

Retrieves a list of nodes

cURL

```
curl --request GET \
  --url 'https://api.comfy.org/nodes?page=1&limit=10'
```

```
import requests

url = "https://api.comfy.org/nodes?page=1&limit=10"

response = requests.get(url)

print(response.text)
```

```
const options = {method: 'GET'};

fetch('https://api.comfy.org/nodes?page=1&limit=10', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://api.comfy.org/nodes?page=1&limit=10",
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

	url := "https://api.comfy.org/nodes?page=1&limit=10"

	req, _ := http.NewRequest("GET", url, nil)

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://api.comfy.org/nodes?page=1&limit=10")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://api.comfy.org/nodes?page=1&limit=10")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true

request = Net::HTTP::Get.new(url)

response = http.request(request)
puts response.read_body
```

200

500

```
{
  "limit": 123,
  "nodes": [
    {
      "author": "<string>",
      "banner_url": "<string>",
      "category": "<string>",
      "created_at": "2023-11-07T05:31:56Z",
      "description": "<string>",
      "downloads": 123,
      "github_stars": 123,
      "icon": "<string>",
      "id": "<string>",
      "latest_version": {
        "changelog": "<string>",
        "comfy_node_extract_status": "<string>",
        "createdAt": "2023-11-07T05:31:56Z",
        "dependencies": [
          "<string>"
        ],
        "deprecated": true,
        "downloadUrl": "<string>",
        "id": "<string>",
        "node_id": "<string>",
        "status_reason": "<string>",
        "supported_accelerators": [
          "<string>"
        ],
        "supported_comfyui_frontend_version": "<string>",
        "supported_comfyui_version": "<string>",
        "supported_os": [
          "<string>"
        ],
        "tags": [
          "<string>"
        ],
        "tags_admin": [
          "<string>"
        ],
        "version": "<string>"
      },
      "license": "<string>",
      "name": "<string>",
      "preempted_comfy_node_names": [
        "<string>"
      ],
      "publisher": {
        "createdAt": "2023-11-07T05:31:56Z",
        "description": "<string>",
        "id": "<string>",
        "logo": "<string>",
        "members": [
          {
            "id": "<string>",
            "role": "<string>",
            "user": {
              "email": "<string>",
              "id": "<string>",
              "name": "<string>"
            }
          }
        ],
        "name": "<string>",
        "source_code_repo": "<string>",
        "support": "<string>",
        "website": "<string>"
      },
      "rating": 123,
      "repository": "<string>",
      "search_ranking": 123,
      "status_detail": "<string>",
      "supported_accelerators": [
        "<string>"
      ],
      "supported_comfyui_frontend_version": "<string>",
      "supported_comfyui_version": "<string>",
      "supported_os": [
        "<string>"
      ],
      "tags": [
        "<string>"
      ],
      "tags_admin": [
        "<string>"
      ],
      "translations": {}
    }
  ],
  "page": 123,
  "total": 123,
  "totalPages": 123
}
```

```
{
  "error": "<string>",
  "message": "<string>"
}
```

#### Query Parameters

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/retrieves-a-list-of-nodes#parameter-page)

page

integer

default:1

Page number of the nodes list

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/retrieves-a-list-of-nodes#parameter-limit)

limit

integer

default:10

Number of nodes to return per page

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/retrieves-a-list-of-nodes#parameter-supported-os)

supported\_os

string

Filter nodes by supported operating systems

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/retrieves-a-list-of-nodes#parameter-supported-accelerator)

supported\_accelerator

string

Filter nodes by supported accelerator

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/retrieves-a-list-of-nodes#parameter-include-banned)

include\_banned

boolean

Number of nodes to return per page

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/retrieves-a-list-of-nodes#parameter-timestamp)

timestamp

string<date-time>

Retrieve nodes created or updated after this timestamp (ISO 8601 format)

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/retrieves-a-list-of-nodes#parameter-latest)

latest

boolean

Whether to fetch fresh result from database or use cached one if false

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/retrieves-a-list-of-nodes#parameter-sort)

sort

string\[\]

Database column to use as ascending ordering. Add `;desc` as suffix on each column for descending sort

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/retrieves-a-list-of-nodes#parameter-node-id)

node\_id

string\[\]

node\_id to use as filter

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/retrieves-a-list-of-nodes#parameter-comfyui-version)

comfyui\_version

string

Comfy UI version

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/retrieves-a-list-of-nodes#parameter-form-factor)

form\_factor

string

The platform requesting the nodes

#### Response

200

application/json

A paginated list of nodes

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/retrieves-a-list-of-nodes#response-limit)

limit

integer

Maximum number of nodes per page

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/retrieves-a-list-of-nodes#response-nodes)

nodes

object\[\]

Show child attributes

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/retrieves-a-list-of-nodes#response-page)

page

integer

Current page number

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/retrieves-a-list-of-nodes#response-total)

total

integer

Total number of nodes available

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/retrieves-a-list-of-nodes#response-total-pages)

totalPages

integer

Total number of pages available

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/zh/registry/api-reference/nodes/retrieves-a-list-of-nodes.mdx) [Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/registry/api-reference/nodes/retrieves-a-list-of-nodes)

Ctrl+I