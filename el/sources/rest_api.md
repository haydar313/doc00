
# 🌐 REST API Source (EL Framework)

The **REST API source** allows extracting data from any RESTful web service using a highly configurable and modular YAML structure. Built on top of [DLT’s `rest_api` source](https://dlthub.com/docs/dlt-ecosystem/verified-sources/rest_api/basic), it supports various authentication, pagination, and transformation strategies.

---

## 🔐 Credentials Configuration


Under **credentials**, you will define common params for different tables:

- **base_url** (*str*): The base URL of the API. This string is prepended to all endpoint paths.
- **auth** (*dict*, optional): A dict containing auth information, see different types of auth method below
- **resouce_defaults** (*dict*, optional): A dict containing resource defaults that will be applied to all tables unless overridden. See the resource defaults section for more details.
- **headers** (*dict*, optional): A dict containing headers information.

---

### Authentication types

#### BearerTokenAuth

Bearer token authentication.

**Parameters**:

- **type** (*str*): must be equal to **"bearer"**
- **token** (*str*)

---

#### HTTPBasicAuth

Basic HTTP authentication.

**Parameters**:

- **type** (*str*): must be equal to **"http_basic"**
- **username** (*str*)
- **password** (*str*)

---

#### APIKeyAuth

API key authentication with key defined in the query parameters or in the headers.

**Parameters**:

- **type** (*str*): must be equal to **"api_key"**
- **name** (*str*): the name of the query parameter or header
- **api_key** (*str*): the API key value
- **location** (*str*, optional): the location of the API key in the request. Can be **query** or **header**. Default is **header**

---

#### OAuth2ClientCredentials

OAuth 2.0 Client Credentials authorization for server-to-server communication without user consent.

**Parameters**:

- **type** (*str*): must be equal to **"oauth2_client_credentials"**
- **access_token** (*str*, optional): the temporary token. Usually not provided here because it is automatically obtained from the server by exchanging **client_id** and **client_secret**. Default is **None**
- **access_token_url** (*str*): the URL to request the **access_token** from
- **client_id** (*str*): identifier for your app. Usually issued via a developer portal
- **client_secret** (*str*): client credential to obtain authorization. Usually issued via a developer portal
- **access_token_request_data** (*dict*, optional): A dictionary with data required by the authorization server apart from the **client_id**, **client_secret**, and **"grant_type": "client_credentials"**. Defaults to **None**
- **default_token_expiration** (*int*, optional): The time in seconds after which the temporary access token expires. Defaults to **3600**

The **session** field is not supported.

---

#### CertCredentialsConfig

Custom use case with client certificate and key.

**Parameters**:

- **type** (*str*): must be equal to **"cert"**
- **client_cert** (*str*): the client certificate
- **client_key** (*str*): the client key
- **auth** (*List*, optional): additional authentication parameters, if needed


You can generate the b64 encoded string from your original cert/pem file using the following scirpt:

```python

from pathlib import Path

from el_fmk.local_mode.helpers import b64_encode_text_file


credentials_file_path = Path("path/to/credentials.pem")
b64_encoded_credentials = b64_encode_text_file(credentials_file_path)

print(b64_encoded_credentials)

```

---

## 📦 `resource_name: generic_rest_api`

The **generic_rest_api** is a direct wrap from dlt **rest_api** source, you will able to know more about it from [REST API source
](https://dlthub.com/docs/dlt-ecosystem/verified-sources/rest_api/basic).


**Parameters**:

- **table_name** (*str*): The name of the table.
- **endpoint** (*EndpointConfig*, optional): The endpoint configuration for the resource. It represents the endpoint settings. See the endpoint configuration section for more details. If endpoint is absent, **table_name** will be used as the endpoint.
- **write_disposition** (*str*, optional): The write disposition for the resource. It should be "append", "replace", or "merge"  
- **primary_key** (*str*, optional): The primary key for the resource.  
- **include_from_parent**(*str*, optional): A list of fields from the parent resource to be included in the resource output.
- **processing_steps**** (*List[ProcessingStepConfig]*, optional): A list of processing steps to filter and transform your data. See the processing steps section for more detail.  
- **selected** (*bool*, optional): A flag to indicate if the resource is selected for loading. This could be useful when you want to load data only from child resources and not from the parent resource. 

### Endpoint configuration

Configuration for the endpoint of the table.

**Parameters**:

- **path** (*str*, optional): The path to the API endpoint. By default, this path is appended to the given **base_url**. If this is a fully qualified URL starting with **http:** or **https:**, it will be used as-is and **base_url** will be ignored. If this field is absent, **table_name** will be used instead.
- **method** (*str*, optional): The HTTP method to be used. The default is **"GET"**.  
- **params** (*dict*, optional): Query parameters to be sent with each request. For example, **sort** to order the results or **since** to specify incremental loading. This may also be used to define resource relationships.  
- **json** (*dict*, optional): The JSON payload to be sent with the request (for **POST** and **PUT** requests).  
- **paginator** (*PaginatorConfig*, optional): Pagination configuration for the endpoint. See the pagination section for more details.  
- **data_selector** (*str*, optional): A JSONPath to select the data from the response. 
- **response_actions** (*List[ResponseActionConfig]*, optional) - A list of actions that define how to process the response data. See the response actions section for more details.  
- **incremental** (*IncrementalConfig*, optional): Configuration for incremental loading.  

--- 

### Paginator configuration

#### JSONLinkPaginator

The link to the next page is in the body (JSON) of the response.

**Parameters**:

- **type**: equal to **"json_link"**
- **next_url_path** (*str*) - the JSONPath to the next page URL  

---

#### HeaderLinkPaginator

The links to the next page are in the response headers.

**Parameters**:

- **type**: equal to **"header_link"**
- **links_next_key** (*str*): the name of the header containing the links. Default is **"next"**

---

#### OffsetPaginator

The pagination is based on an offset parameter, with the total items count either in the response body or explicitly provided.

**Parameters**:

- **type**: equal to **"offset"**
- **limit** (*int*): the maximum number of items to retrieve in each request  
- **offset** (*int*): the initial offset for the first request. Defaults to **0**  
- **offset_param** (*str*): the name of the query parameter used to specify the offset. Defaults to **"offset"**  
- **limit_param** (*str*): the name of the query parameter used to specify the limit. Defaults to **"limit"**  
- **total_path** (*str*): a JSONPath expression for the total number of items. If not provided, pagination is controlled by **maximum_offset** and **stop_after_empty_page**  
- **maximum_offset** (*int*): optional maximum offset value. Limits pagination even without total count  
- **stop_after_empty_page** (*bool*) - Whether pagination should stop when a page contains no result items. Defaults to **True**  

---

#### PageNumberPaginator

The pagination is based on a page number parameter, with the total pages count either in the response body or explicitly provided.

**Parameters**:

- **type**: equal to **"page_number"**
- **base_page** (*int*): the starting page number. Defaults to **0**  
- **page_param** (*str*): the query parameter name for the page number. Defaults to **"page"**  
- **total_path** (*str*): a JSONPath expression for the total number of pages. If not provided, pagination is controlled by **maximum_page** and **stop_after_empty_page**  
- **maximum_page** (*int*): optional maximum page number. Stops pagination once this page is reached  
- **stop_after_empty_page** (*bool*): Whether pagination should stop when a page contains no result items. Defaults to **True**  

---

#### JSONResponseCursorPaginator

The pagination is based on a cursor parameter, with the value of the cursor in the response body (JSON).

**Parameters**:

- **type**: equal to **"cursor"**
- **cursor_path** (*str*): the JSONPath to the cursor value. Defaults to **"cursors.next"**  
- **cursor_param** (*str*): the query parameter name for the cursor. Defaults to **"after"**  

---
#### JSONResponseCursorCompletePaginator

The pagination is based on a cursor parameter, with the value of the cursor in the response body (JSON). The pagination stops when the response contains a field for **complete_cursor_path**.

**Parameters**:

- **type**: equal to **"cursor_complete"**
- **cursor_path** (*str*): the JSONPath to the cursor value.  
- **cursor_param** (*str*): the query parameter name for the cursor.
- **complete_cursor_path** (*str*): path to the field indicating the pagination is complete.
- **initial_value** (*str*): initial value of the cursor.

---

#### SinglePagePaginator

The response will be interpreted as a single-page response, ignoring possible pagination metadata.

**Parameters**:

- **type**: equal to **"single_page"**

---

#### Auto Pagination

Explicitly specify that the source should automatically detect the pagination method.

**Parameters**:

- **type**: equal to **"auto"**

---

### Processing steps configuration

Configuration for processing steps to filter and transform fetched data. Import functions from files.

**Parameters**

- **type** (*str*): must be "map" or "filter"
- **folder_path** (*str*, optional): path to the folder containing the file.
- **file_name** (*str*): name of the file containing the function to import.
- **function_name** (*str*): name of the function to import.
- **modname** (*str*, optional): name of the module.

---

### Response actions configuration

Actions that define how to process the response data. Can import a function from another file.

**Parameters**

- **status_code** (*str*): status code of the response
- **action**: can be either the string **"ignore"** or a function defined by the following parameters: 
  - **folder_path** (*str*, optional): path to the folder containing the file.
  - **file_name** (*str*): name of the file containing the function to import.
  - **function_name** (*str*): name of the function to import.
  - **modname** (*str*, optional): name of the module.

---

## 📥 `resource_name: rest_api_with_incremental_cursor_complete`

This resource is used to cover use case:
an API is called with a cursor param, and this cursor param is used also for next_page. The condition of pagnition end are a seperated field (eg. Complete)

Available configs for this resource_name:

- **table_name**: Name of the root table.
- **cursor_param**: The query parameter name for the cursor.
- **cursor_path**: The JSONPath to the cursor value. 
- **complete_cursor_path**: The JSONPath to the value for completion check.
- **initial_value**: The initial value of cursor_path.
- **path**: The path to the API endpoint. By default this path is appended to the given base_url.
- **max_table_nesting**: Used to limit how deep the dlt library goes when generating nested tables and flattening dictionaries into columns. By default set to None, so dlt will descend and generate nested tables for all nested lists, without limit.
- **method**: The HTTP method to be used. The default is `GET`.
- **limit**: The max number of pages to get. The default is `None`
- **request_wait_seconds**: Optional. Number of seconds to wait between requests. Useful for APIs with rate limiting. The default is `60` seconds.

!!! note "max_table_nesting"
    - If max_table_nesting=0, no nested tables will be generated and dictionaries will not be flattened into columns. All nested data will be represented as JSON.
    - If max_table_nesting=1, nested tables of root tables will be generated and nothing more. All nested data in nested tables will be represented as JSON.

---

## 📘 Example Configs

### generic_rest_api

Below is an example of a configuration file for extracting data from `https://gutendex.com/`:

```yaml title="el/rest_api.yml"
auto_compile_prod_from_stage_target: False
stage:
  sources:
    rest_api:
      credentials:
        base_url: https://gutendex.com/
        resource_defaults:
          endpoint:
            paginator:
              type: "single_page"
        

      generic_rest_api:
        - table_name: books
          endpoint:
            path: books
            params:
              languages: it,fr
  
  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: local_dest
      region_code: ee
      application_data_source_code: rest_api_test
      business_domain_code: qlt
```

---

### rest_api_with_incremental_cursor_complete

Below is an example of a configuration file for rest_api_with_incremental_cursor_complete:

```yaml title="el/rest_api_incremental.yml"
stage:
  sources:
    rest_api:
      credentials:
        base_url: "https://your_base_url"
        auth:
          type: cert
          cert: "{{EL-MFG-STG--TEST-CAP-API-CERT-B64}}"
          pem: "{{EL-MFG-STG--TEST-CAP-API-PEM-B64}}"
          auth: ["cdi_psa_test", "xxxxxxxx"]

      rest_api_with_incremental_cursor_complete:
        - table_name: documents
          cursor_param: marker
          cursor_path: Marker
          complete_cursor_path: Complete
          initial_value: MTI2MzE5MTY4NSM0WzE3NDAwNDA3MDI5OTB8MjMxNDY4OTg5XQ==
          path: StellantisTest/documents
          max_table_nesting: 0


  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: local_dest
      region_code: ee
      application_data_source_code: el_test
      business_domain_code: ict
      schema_contract: add_new_column
```

---

## 🔗 Related pages

- 🆕 New to the framework? Start with the [ELT Framework Introduction](../../elt_introduction.md).
- [EL Introduction](../introduction.md) — how Extract-and-Load works
- [Config YML file explained](../yaml_config_file_explained.md) — how every source is configured
- [Supported sources — Summary](./summary.md) — the full connector list
