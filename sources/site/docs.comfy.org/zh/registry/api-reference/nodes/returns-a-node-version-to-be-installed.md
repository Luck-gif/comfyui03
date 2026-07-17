# Source: https://docs.comfy.org/zh/registry/api-reference/nodes/returns-a-node-version-to-be-installed

Returns a node version to be installed.

cURL

```
curl --request GET \
  --url https://api.comfy.org/nodes/{nodeId}/install
```

```
import requests

url = "https://api.comfy.org/nodes/{nodeId}/install"

response = requests.get(url)

print(response.text)
```

```
const options = {method: 'GET'};

fetch('https://api.comfy.org/nodes/{nodeId}/install', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://api.comfy.org/nodes/{nodeId}/install",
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

	url := "https://api.comfy.org/nodes/{nodeId}/install"

	req, _ := http.NewRequest("GET", url, nil)

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://api.comfy.org/nodes/{nodeId}/install")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://api.comfy.org/nodes/{nodeId}/install")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true

request = Net::HTTP::Get.new(url)

response = http.request(request)
puts response.read_body
```

200

400

403

404

500

```
{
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
}
```

```
{
  "error": "<string>",
  "message": "<string>"
}
```

```
{
  "error": "<string>",
  "message": "<string>"
}
```

```
{
  "error": "<string>",
  "message": "<string>"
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

/

{nodeId}

/

install

Try it

Returns a node version to be installed.

cURL

```
curl --request GET \
  --url https://api.comfy.org/nodes/{nodeId}/install
```

```
import requests

url = "https://api.comfy.org/nodes/{nodeId}/install"

response = requests.get(url)

print(response.text)
```

```
const options = {method: 'GET'};

fetch('https://api.comfy.org/nodes/{nodeId}/install', options)
  .then(res => res.json())
  .then(res => console.log(res))
  .catch(err => console.error(err));
```

```
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://api.comfy.org/nodes/{nodeId}/install",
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

	url := "https://api.comfy.org/nodes/{nodeId}/install"

	req, _ := http.NewRequest("GET", url, nil)

	res, _ := http.DefaultClient.Do(req)

	defer res.Body.Close()
	body, _ := io.ReadAll(res.Body)

	fmt.Println(string(body))

}
```

```
HttpResponse<String> response = Unirest.get("https://api.comfy.org/nodes/{nodeId}/install")
  .asString();
```

```
require 'uri'
require 'net/http'

url = URI("https://api.comfy.org/nodes/{nodeId}/install")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true

request = Net::HTTP::Get.new(url)

response = http.request(request)
puts response.read_body
```

200

400

403

404

500

```
{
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
}
```

```
{
  "error": "<string>",
  "message": "<string>"
}
```

```
{
  "error": "<string>",
  "message": "<string>"
}
```

```
{
  "error": "<string>",
  "message": "<string>"
}
```

```
{
  "error": "<string>",
  "message": "<string>"
}
```

#### Path Parameters

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/returns-a-node-version-to-be-installed#parameter-node-id)

nodeId

string

required

The unique identifier of the node.

#### Query Parameters

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/returns-a-node-version-to-be-installed#parameter-version)

version

string

Specific version of the node to retrieve. If omitted, the latest version is returned.

Pattern: `^\d+\.\d+\.\d+$`

#### Response

200

application/json

Node data returned successfully.

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/returns-a-node-version-to-be-installed#response-changelog)

changelog

string

Summary of changes made in this version

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/returns-a-node-version-to-be-installed#response-comfy-node-extract-status)

comfy\_node\_extract\_status

string

The status of comfy node extraction process.

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/returns-a-node-version-to-be-installed#response-created-at)

createdAt

string<date-time>

The date and time the version was created.

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/returns-a-node-version-to-be-installed#response-dependencies)

dependencies

string\[\]

A list of pip dependencies required by the node.

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/returns-a-node-version-to-be-installed#response-deprecated)

deprecated

boolean

Indicates if this version is deprecated.

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/returns-a-node-version-to-be-installed#response-download-url)

downloadUrl

string

\[Output Only\] URL to download this version of the node

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/returns-a-node-version-to-be-installed#response-id)

id

string

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/returns-a-node-version-to-be-installed#response-node-id)

node\_id

string

The unique identifier of the node.

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/returns-a-node-version-to-be-installed#response-status)

status

enum<string>

Available options:

`NodeVersionStatusActive`,

`NodeVersionStatusDeleted`,

`NodeVersionStatusBanned`,

`NodeVersionStatusPending`,

`NodeVersionStatusFlagged`

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/returns-a-node-version-to-be-installed#response-status-reason)

status\_reason

string

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/returns-a-node-version-to-be-installed#response-supported-accelerators)

supported\_accelerators

string\[\]

List of accelerators (e.g. CUDA, DirectML, ROCm) that this node supports

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/returns-a-node-version-to-be-installed#response-supported-comfyui-frontend-version)

supported\_comfyui\_frontend\_version

string

Supported versions of ComfyUI frontend

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/returns-a-node-version-to-be-installed#response-supported-comfyui-version)

supported\_comfyui\_version

string

Supported versions of ComfyUI

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/returns-a-node-version-to-be-installed#response-supported-os)

supported\_os

string\[\]

List of operating systems that this node supports

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/returns-a-node-version-to-be-installed#response-tags)

tags

string\[\]

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/returns-a-node-version-to-be-installed#response-tags-admin)

tags\_admin

string\[\]

Admin-only tags for security warnings and admin metadata

[​](https://docs.comfy.org/zh/registry/api-reference/nodes/returns-a-node-version-to-be-installed#response-version)

version

string

The version identifier, following semantic versioning. Must be unique for the node.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/zh/registry/api-reference/nodes/returns-a-node-version-to-be-installed.mdx) [Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue on docs&body=Path: /zh/registry/api-reference/nodes/returns-a-node-version-to-be-installed)

⌘I