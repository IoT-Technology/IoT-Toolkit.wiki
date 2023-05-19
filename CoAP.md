<p align="Center">
    <img height="250" src="https://user-images.githubusercontent.com/23117382/239459728-0324662e-bced-48f0-a787-5864da939f3b.png" alt="toolkit-CoAP">
</p>

## Synopsis

```bash
➜  ~ toolkit coap
CoAP Client Toolkit

usage:
toolkit coap [-h] [COMMAND]

user-friendly CoAP protocol client toolkit

Options are:
  -h, --help   Print version information and exit.

commands:
  describe, desc   introduction and description of CoAP protocol
  media-types, mt  List supported MIME types
  discover, disc   list available resources
  get              Request data from CoAP Resource
  post             Create/Update data in CoAP Resource
  put              Update data in CoAP Resource
  delete, del      Delete CoAP Resource

Copyright (c) 2019-2023, IoT Technology
Developed by mushuwei
```

- `toolkit coap desc`: introduction and description of CoAP protocol;

- `toolkit coap mt`: List supported MIME types;

- `toolkit coap disc`: list available resources;

- `toolkit coap get`: Request data from CoAP Resource;

- `toolkit coap post`: Create/Update data in CoAP Resource;

- `toolkit coap put`: Update data in CoAP Resource;

- `toolkit coap del`: Delete CoAP Resource;


---

## Introduce and description

```bash
➜  ~ toolkit coap desc
RFC7252 CoAP (Constrained Application Protocol)

The Constrained Application Protocol (CoAP) is a specialized web transfer protocol
for use with constrained nodes and constrained networks in the Internet of Things.
The protocol is designed for machine-to-machine (M2M) applications such as smart energy and building automation.

------------------------ protocol -------------------------------
|      0        |      1        |      2        |      3        |
|7 6 5 4 3 2 1 0|7 6 5 4 3 2 1 0|7 6 5 4 3 2 1 0|7 6 5 4 3 2 1 0|
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|Ver| T |  TKL  |     Code      |            Message ID         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|   Token (if any, TKL bytes) ...                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|   Options (if any) ...                                        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|1 1 1 1 1 1 1 1|   Payload (if any) ...                        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
The Official address: https://coap.technology/
The English reference: https://www.rfc-editor.org/rfc/rfc7252.html
```

---

## List available resources

**usage:**

| Option | Explanation                     |
| ------ | ------------------------------- |
| uri    | URI of the server to connect to |

[![asciicast](https://asciinema.org/a/585823.svg)](https://asciinema.org/a/585823)


---

## Request data from CoAP Resource

**usage:**

| Option | Long Version | Explanation                     |
| ------ | ------------ | ------------------------------- |
| uri    |              | URI of the server to connect to |
| -a     | --accept     | accepted response content-type  |

[![asciicast](https://asciinema.org/a/585825.svg)](https://asciinema.org/a/585825)

---

## Create/Update data in CoAP Resource

**usage:**

| Option | Long Version | Explanation                     |
| ------ | ------------ | ------------------------------- |
| uri    |              | URI of the server to connect to |
| -f     | --format     | Payload content-type            |
| -p     | --payload    |                                 |

[![asciicast](https://asciinema.org/a/585832.svg)](https://asciinema.org/a/585832)

---

## Update data in CoAP Resource

**usage:**

| Option | Long Version | Explanation                     |
| ------ | ------------ | ------------------------------- |
| uri    |              | URI of the server to connect to |
| -a     | --accept     | accepted response content-type  |
| -f     | --format     | Payload content-type            |
| -p     | --payload    |                                 |

[![asciicast](https://asciinema.org/a/585833.svg)](https://asciinema.org/a/585833)

---

## Delete CoAP Resource

**usage:**

| Option | Explanation                     |
| ------ | ------------------------------- |
| uri    | URI of the server to connect to |

[![asciicast](https://asciinema.org/a/585835.svg)](https://asciinema.org/a/585835)