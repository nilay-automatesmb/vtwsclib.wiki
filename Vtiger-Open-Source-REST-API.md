**Documentation for Vtiger Open Source REST API**

**Endpoint**

The endpoint for REST API is <your crm url>/webservice.php


**Authentication**

Vtiger Open Source has a step Login/Authentication process, for which the following  parameters are required:

1. url
2. Username
3. Access Key

URL would be your Webservice end point.
User Name would be the User's username with which you want to login.
Access key for the user can be obtained from CRM Settings > Users and Role Management > Users  under User Advanced options

While using the client libraries, doLogin operation should be called with the username and access key as the parameters.


**Operations**

Describe

This operation provides Metadata of a given module such as record-permissions, blocks, field configuration etc..

GET endpoint/describe?elementType=moduleName

While using client libraries use the doDescribe operation with the module name as parameter.


**ListTypes**

This operation will provide you list of all the Modules to which the authenticated user has access to.

GET endpoint/listtypes

While using client libraries use the doList operation.

**Create**

this operation is used to create records into the CRM.

POST endpoint/create

elementType=moduleName
element=convert_into_json_string ({field1: value1, field2=value2})

While using the client libraries use the doCreate operation with the module name and the JSON encoded field name => field value map.


**Retrieve**

This operation is used to fetch a particular record by its id.

GET endpoint/retrieve?id=record_id

While using the client libraries use the doRetrieve operation with the record ID as parameter.


**Update**

This operation is used to update the values of a particular Record.
Note: it is required that all the fields are included in the request, if a field is not included it values is overwritten to blank. TO update only specific fields, use the Revise operation.

POST endpoint/update

element=convert_into_json_string({id:record_id, field1:revalue1, field2:value2})


While using the client libraries use the doUpdate operation with the JSON encoded field name => field value map, it must contain "id" of the record as a key value pair.


**Revise**

Similar to Update operation this operation is used to update the values of a particular Record. Unlike update operation where all the fields should be mapped, in Revise operation key value map should be only for the specific fields that needs to be updated.

POST endpoint/revise

element=convert_into_json_string({id:record_id, field1:revalue1, field2:value2})


Note: id of the record is always required












