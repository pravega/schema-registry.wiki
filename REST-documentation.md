# Pravega Schema Registry APIs


<a name="overview"></a>
## Overview
REST APIs for Pravega Schema Registry.


### Version information
*Version* : 0.0.1


### URI scheme
*BasePath* : /v1  
*Schemes* : HTTP


### Tags

* Group : Group related APIs
* Schema : Schema related APIs
* Encoding : Encoding related APIs



<a name="paths"></a>
## Paths

<a name="creategroup"></a>
### POST /groups

#### Description
Create a new Group


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Body**|**CreateGroupRequest**  <br>*required*|The Group configuration|[CreateGroupRequest](#creategroup-creategrouprequest)|

<a name="creategroup-creategrouprequest"></a>
**CreateGroupRequest**

|Name|Description|Schema|
|---|---|---|
|**groupName**  <br>*optional*|**Example** : `"string"`|string|
|**properties**  <br>*optional*|**Example** : `{<br>  "string" : "string"<br>}`|< string, string > map|
|**schemaType**  <br>*optional*|**Example** : `"[schematype](#schematype)"`|[SchemaType](#schematype)|
|**validationRules**  <br>*optional*|**Example** : `"[schemavalidationrules](#schemavalidationrules)"`|[SchemaValidationRules](#schemavalidationrules)|
|**versionBySchemaName**  <br>*optional*|**Example** : `true`|boolean|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**201**|Successfully added group|No Content|
|**409**|Group with given name already exists|No Content|
|**500**|Internal server error while creating a Group|No Content|


#### Consumes

* `application/json`


#### Tags

* Group


#### Example HTTP request

##### Request path
```
/groups
```


##### Request body
```json
{
  "groupName" : "string",
  "schemaType" : {
    "schemaType" : "string",
    "customTypeName" : "string"
  },
  "validationRules" : {
    "rules" : {
      "string" : "[schemavalidationrule](#schemavalidationrule)"
    }
  },
  "properties" : {
    "string" : "string"
  },
  "versionBySchemaName" : true
}
```


<a name="listgroups"></a>
### GET /groups

#### Description
List all groups


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Query**|**continuationToken**  <br>*optional*|Continuation token|string|
|**Query**|**limit**  <br>*optional*|The numbers of items to return|integer|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|List of all groups|[ListGroupsResponse](#listgroupsresponse)|
|**500**|Internal server error while fetching the list of Groups|No Content|


#### Produces

* `application/json`


#### Tags

* Group


#### Example HTTP request

##### Request path
```
/groups
```


#### Example HTTP response

##### Response 200
```json
{
  "groups" : {
    "string" : "[groupproperties](#groupproperties)"
  },
  "continuationToken" : "string"
}
```


<a name="getgroupproperties"></a>
### GET /groups/{groupName}

#### Description
Fetch the properties of an existing Group


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**groupName**  <br>*required*|Group name|string|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Found Group properties|[GroupProperties](#groupproperties)|
|**404**|Group with given name not found|No Content|
|**500**|Internal server error while fetching Group details|No Content|


#### Produces

* `application/json`


#### Tags

* Group


#### Example HTTP request

##### Request path
```
/groups/string
```


#### Example HTTP response

##### Response 200
```json
{
  "schemaValidationRules" : {
    "rules" : {
      "string" : "[schemavalidationrule](#schemavalidationrule)"
    }
  },
  "schemaType" : {
    "schemaType" : "string",
    "customTypeName" : "string"
  },
  "versionBySchemaName" : true,
  "properties" : {
    "string" : "string"
  }
}
```


<a name="deletegroup"></a>
### DELETE /groups/{groupName}

#### Description
Delete a Group


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**groupName**  <br>*required*|Group name|string|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**204**|Successfully deleted the Group|No Content|
|**500**|Internal server error while deleting the Group|No Content|


#### Tags

* Group


#### Example HTTP request

##### Request path
```
/groups/string
```


<a name="addcodec"></a>
### POST /groups/{groupName}/codecs

#### Description
Adds a new codec to the group


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**groupName**  <br>*required*|Group name|string|
|**Body**|**AddCodec**  <br>*required*|The codec|[AddCodec](#addcodec-addcodec)|

<a name="addcodec-addcodec"></a>
**AddCodec**

|Name|Description|Schema|
|---|---|---|
|**codec**  <br>*optional*|**Example** : `"[codectype](#codectype)"`|[CodecType](#codectype)|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**201**|Successfully added codec to group|No Content|
|**404**|Group not found|No Content|
|**500**|Internal server error while creating a Group|No Content|


#### Consumes

* `application/json`


#### Tags

* Group


#### Example HTTP request

##### Request path
```
/groups/string/codecs
```


##### Request body
```json
{
  "codec" : {
    "codecType" : "string",
    "customTypeName" : "string",
    "properties" : {
      "string" : "string"
    }
  }
}
```


<a name="getcodecslist"></a>
### GET /groups/{groupName}/codecs

#### Description
Fetch the properties of an existing Group


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**groupName**  <br>*required*|Group name|string|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Found Codecs|[CodecsList](#codecslist)|
|**404**|Group or encoding id with given name not found|No Content|
|**500**|Internal server error while fetching Group details|No Content|


#### Produces

* `application/json`


#### Tags

* Encoding


#### Example HTTP request

##### Request path
```
/groups/string/codecs
```


#### Example HTTP response

##### Response 200
```json
{
  "codecTypes" : [ {
    "codecType" : "string",
    "customTypeName" : "string",
    "properties" : {
      "string" : "string"
    }
  } ]
}
```


<a name="getencodingid"></a>
### PUT /groups/{groupName}/encodings

#### Description
Fetch the properties of an existing Group


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**groupName**  <br>*required*|Group name|string|
|**Body**|**GetEncodingIdRequest**  <br>*required*|Get schema corresponding to the version|[GetEncodingIdRequest](#getencodingid-getencodingidrequest)|

<a name="getencodingid-getencodingidrequest"></a>
**GetEncodingIdRequest**

|Name|Description|Schema|
|---|---|---|
|**codecType**  <br>*optional*|**Example** : `"[codectype](#codectype)"`|[CodecType](#codectype)|
|**versionInfo**  <br>*optional*|**Example** : `"[versioninfo](#versioninfo)"`|[VersionInfo](#versioninfo)|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Found Encoding|[EncodingId](#encodingid)|
|**404**|Group or encoding id with given name not found|No Content|
|**412**|Codec not registered|No Content|
|**500**|Internal server error while fetching Group details|No Content|


#### Consumes

* `application/json`


#### Produces

* `application/json`


#### Tags

* Encoding


#### Example HTTP request

##### Request path
```
/groups/string/encodings
```


##### Request body
```json
{
  "versionInfo" : {
    "schemaName" : "string",
    "version" : 0,
    "ordinal" : 0
  },
  "codecType" : {
    "codecType" : "string",
    "customTypeName" : "string",
    "properties" : {
      "string" : "string"
    }
  }
}
```


#### Example HTTP response

##### Response 200
```json
{
  "encodingId" : 0
}
```


<a name="getencodinginfo"></a>
### GET /groups/{groupName}/encodings/{encodingId}

#### Description
Fetch the properties of an existing Group


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**encodingId**  <br>*required*|Encoding id that identifies a unique combination of schema and codec|integer (int32)|
|**Path**|**groupName**  <br>*required*|Group name|string|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Found Encoding|[EncodingInfo](#encodinginfo)|
|**404**|Group or encoding id with given name not found|No Content|
|**500**|Internal server error while fetching Group details|No Content|


#### Produces

* `application/json`


#### Tags

* Encoding


#### Example HTTP request

##### Request path
```
/groups/string/encodings/0
```


#### Example HTTP response

##### Response 200
```json
{
  "schemaInfo" : {
    "schemaName" : "string",
    "schemaType" : {
      "schemaType" : "string",
      "customTypeName" : "string"
    },
    "schemaData" : "string",
    "properties" : {
      "string" : "string"
    }
  },
  "versionInfo" : {
    "schemaName" : "string",
    "version" : 0,
    "ordinal" : 0
  },
  "codecType" : {
    "codecType" : "string",
    "customTypeName" : "string",
    "properties" : {
      "string" : "string"
    }
  }
}
```


<a name="getgrouphistory"></a>
### GET /groups/{groupName}/history

#### Description
Fetch the history of schema evolution of a Group


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**groupName**  <br>*required*|Group name|string|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Found Group history|[GroupHistory](#grouphistory)|
|**404**|Group with given name not found|No Content|
|**500**|Internal server error while fetching Group details|No Content|


#### Produces

* `application/json`


#### Tags

* Group


#### Example HTTP request

##### Request path
```
/groups/string/history
```


#### Example HTTP response

##### Response 200
```json
{
  "history" : [ {
    "schemaInfo" : {
      "schemaName" : "string",
      "schemaType" : {
        "schemaType" : "string",
        "customTypeName" : "string"
      },
      "schemaData" : "string",
      "properties" : {
        "string" : "string"
      }
    },
    "version" : {
      "schemaName" : "string",
      "version" : 0,
      "ordinal" : 0
    },
    "validationRules" : {
      "rules" : {
        "string" : "[schemavalidationrule](#schemavalidationrule)"
      }
    },
    "timestamp" : 0,
    "schemaString" : "string"
  } ]
}
```


<a name="getschemavalidationrules"></a>
### GET /groups/{groupName}/rules

#### Description
Fetch the properties of an existing Group


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**groupName**  <br>*required*|Group name|string|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Found Group schema validation rules|[SchemaValidationRules](#schemavalidationrules)|
|**404**|Group with given name not found|No Content|
|**500**|Internal server error while fetching Group details|No Content|


#### Produces

* `application/json`


#### Tags

* Group


#### Example HTTP request

##### Request path
```
/groups/string/rules
```


#### Example HTTP response

##### Response 200
```json
{
  "rules" : {
    "string" : "[schemavalidationrule](#schemavalidationrule)"
  }
}
```


<a name="updateschemavalidationrules"></a>
### PUT /groups/{groupName}/rules

#### Description
update schema validation rules of an existing Group


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**groupName**  <br>*required*|Group name|string|
|**Body**|**UpdateValidationRulesPolicyRequest**  <br>*required*|update group policy|[UpdateValidationRulesPolicyRequest](#updateschemavalidationrules-updatevalidationrulespolicyrequest)|

<a name="updateschemavalidationrules-updatevalidationrulespolicyrequest"></a>
**UpdateValidationRulesPolicyRequest**

|Name|Description|Schema|
|---|---|---|
|**previousRules**  <br>*optional*|**Example** : `"[schemavalidationrules](#schemavalidationrules)"`|[SchemaValidationRules](#schemavalidationrules)|
|**validationRules**  <br>*optional*|**Example** : `"[schemavalidationrules](#schemavalidationrules)"`|[SchemaValidationRules](#schemavalidationrules)|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Updated schema validation policy|No Content|
|**404**|Group with given name not found|No Content|
|**409**|Write conflict|No Content|
|**500**|Internal server error while fetching Group details|No Content|


#### Consumes

* `application/json`


#### Tags

* Group


#### Example HTTP request

##### Request path
```
/groups/string/rules
```


##### Request body
```json
{
  "validationRules" : {
    "rules" : {
      "string" : "[schemavalidationrule](#schemavalidationrule)"
    }
  },
  "previousRules" : {
    "rules" : {
      "string" : "[schemavalidationrule](#schemavalidationrule)"
    }
  }
}
```


<a name="getschemanames"></a>
### GET /groups/{groupName}/schemas

#### Description
Fetch all different objects identified by schema names under a Group. This api will return schema types.


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**groupName**  <br>*required*|Group name|string|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|List of objects identified by schema names under the group|[SchemaNamesList](#schemanameslist)|
|**404**|Group with given name not found|No Content|
|**500**|Internal server error while fetching Group details|No Content|


#### Produces

* `application/json`


#### Tags

* Schema


#### Example HTTP request

##### Request path
```
/groups/string/schemas
```


#### Example HTTP response

##### Response 200
```json
{
  "objects" : [ "string" ]
}
```


<a name="addschematogroupifabsent"></a>
### POST /groups/{groupName}/schemas/versions

#### Description
adds a new schema to the group


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**groupName**  <br>*required*|Group name|string|
|**Body**|**AddSchemaToGroupRequest**  <br>*required*|Add new schema to group|[AddSchemaToGroupRequest](#addschematogroupifabsent-addschematogrouprequest)|

<a name="addschematogroupifabsent-addschematogrouprequest"></a>
**AddSchemaToGroupRequest**

|Name|Description|Schema|
|---|---|---|
|**schemaInfo**  <br>*optional*|**Example** : `"[schemainfo](#schemainfo)"`|[SchemaInfo](#schemainfo)|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**201**|Successfully added schema to the group|[VersionInfo](#versioninfo)|
|**404**|Group not found|No Content|
|**409**|Incompatible schema|No Content|
|**417**|Invalid schema type|No Content|
|**500**|Internal server error while creating a Group|No Content|


#### Consumes

* `application/json`


#### Produces

* `application/json`


#### Tags

* Schema


#### Example HTTP request

##### Request path
```
/groups/string/schemas/versions
```


##### Request body
```json
{
  "schemaInfo" : {
    "schemaName" : "string",
    "schemaType" : {
      "schemaType" : "string",
      "customTypeName" : "string"
    },
    "schemaData" : "string",
    "properties" : {
      "string" : "string"
    }
  }
}
```


#### Example HTTP response

##### Response 201
```json
{
  "schemaName" : "string",
  "version" : 0,
  "ordinal" : 0
}
```


<a name="getgroupschemas"></a>
### GET /groups/{groupName}/schemas/versions

#### Description
Fetch the properties of an existing Group


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**groupName**  <br>*required*|Group name|string|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Versioned history of schemas registered under the group|[SchemaVersionsList](#schemaversionslist)|
|**404**|Group with given name not found|No Content|
|**500**|Internal server error while fetching Group details|No Content|


#### Produces

* `application/json`


#### Tags

* Schema


#### Example HTTP request

##### Request path
```
/groups/string/schemas/versions
```


#### Example HTTP response

##### Response 200
```json
{
  "schemas" : [ {
    "schemaInfo" : {
      "schemaName" : "string",
      "schemaType" : {
        "schemaType" : "string",
        "customTypeName" : "string"
      },
      "schemaData" : "string",
      "properties" : {
        "string" : "string"
      }
    },
    "version" : {
      "schemaName" : "string",
      "version" : 0,
      "ordinal" : 0
    }
  } ]
}
```


<a name="canread"></a>
### POST /groups/{groupName}/schemas/versions/canRead

#### Description
check if given schema can be used for reads subject to compatibility policy in the schema validation rules.


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**groupName**  <br>*required*|Group name|string|
|**Body**|**CanReadRequest**  <br>*required*|Checks if schema can be used to read the data in the stream based on compatibility rules.|[CanReadRequest](#canread-canreadrequest)|

<a name="canread-canreadrequest"></a>
**CanReadRequest**

|Name|Description|Schema|
|---|---|---|
|**schemaInfo**  <br>*optional*|**Example** : `"[schemainfo](#schemainfo)"`|[SchemaInfo](#schemainfo)|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Schema can be used to read|No Content|
|**404**|Group with given name not found|No Content|
|**500**|Internal server error while fetching Group details|No Content|


#### Consumes

* `application/json`


#### Produces

* `application/json`


#### Tags

* Schema


#### Example HTTP request

##### Request path
```
/groups/string/schemas/versions/canRead
```


##### Request body
```json
{
  "schemaInfo" : {
    "schemaName" : "string",
    "schemaType" : {
      "schemaType" : "string",
      "customTypeName" : "string"
    },
    "schemaData" : "string",
    "properties" : {
      "string" : "string"
    }
  }
}
```


<a name="getlatestgroupschema"></a>
### GET /groups/{groupName}/schemas/versions/latest

#### Description
Fetch the properties of an existing Group


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**groupName**  <br>*required*|Group name|string|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Found Group properties|[SchemaWithVersion](#schemawithversion)|
|**404**|Group with given name not found|No Content|
|**500**|Internal server error while fetching Group details|No Content|


#### Produces

* `application/json`


#### Tags

* Schema


#### Example HTTP request

##### Request path
```
/groups/string/schemas/versions/latest
```


#### Example HTTP response

##### Response 200
```json
{
  "schemaInfo" : {
    "schemaName" : "string",
    "schemaType" : {
      "schemaType" : "string",
      "customTypeName" : "string"
    },
    "schemaData" : "string",
    "properties" : {
      "string" : "string"
    }
  },
  "version" : {
    "schemaName" : "string",
    "version" : 0,
    "ordinal" : 0
  }
}
```


<a name="validate"></a>
### POST /groups/{groupName}/schemas/versions/validate

#### Description
check if given schema is compatible with schemas in the registry for current policy setting.


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**groupName**  <br>*required*|Group name|string|
|**Body**|**ValidateRequest**  <br>*required*|Checks if schema is valid with respect to supplied validation rules|[ValidateRequest](#validate-validaterequest)|

<a name="validate-validaterequest"></a>
**ValidateRequest**

|Name|Description|Schema|
|---|---|---|
|**schemaInfo**  <br>*optional*|**Example** : `"[schemainfo](#schemainfo)"`|[SchemaInfo](#schemainfo)|
|**validationRules**  <br>*optional*|**Example** : `"[schemavalidationrules](#schemavalidationrules)"`|[SchemaValidationRules](#schemavalidationrules)|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Schema is valid|No Content|
|**404**|Group with given name not found|No Content|
|**500**|Internal server error while fetching Group details|No Content|


#### Consumes

* `application/json`


#### Produces

* `application/json`


#### Tags

* Schema


#### Example HTTP request

##### Request path
```
/groups/string/schemas/versions/validate
```


##### Request body
```json
{
  "schemaInfo" : {
    "schemaName" : "string",
    "schemaType" : {
      "schemaType" : "string",
      "customTypeName" : "string"
    },
    "schemaData" : "string",
    "properties" : {
      "string" : "string"
    }
  },
  "validationRules" : {
    "rules" : {
      "string" : "[schemavalidationrule](#schemavalidationrule)"
    }
  }
}
```


<a name="getschemaversion"></a>
### POST /groups/{groupName}/schemas/versions/version

#### Description
Get the version for the schema if it is registered.


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**groupName**  <br>*required*|Group name|string|
|**Body**|**GetSchemaVersion**  <br>*required*|Get schema corresponding to the version|[GetSchemaVersion](#getschemaversion-getschemaversion)|

<a name="getschemaversion-getschemaversion"></a>
**GetSchemaVersion**

|Name|Description|Schema|
|---|---|---|
|**schemaInfo**  <br>*optional*|**Example** : `"[schemainfo](#schemainfo)"`|[SchemaInfo](#schemainfo)|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Schema version|[VersionInfo](#versioninfo)|
|**404**|Group with given name not found|No Content|
|**500**|Internal server error while fetching Group details|No Content|


#### Consumes

* `application/json`


#### Produces

* `application/json`


#### Tags

* Schema


#### Example HTTP request

##### Request path
```
/groups/string/schemas/versions/version
```


##### Request body
```json
{
  "schemaInfo" : {
    "schemaName" : "string",
    "schemaType" : {
      "schemaType" : "string",
      "customTypeName" : "string"
    },
    "schemaData" : "string",
    "properties" : {
      "string" : "string"
    }
  }
}
```


#### Example HTTP response

##### Response 200
```json
{
  "schemaName" : "string",
  "version" : 0,
  "ordinal" : 0
}
```


<a name="getschemafromversion"></a>
### GET /groups/{groupName}/schemas/versions/{versionOrdinal}

#### Description
Fetch the properties of an existing Group


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**groupName**  <br>*required*|Group name|string|
|**Path**|**version**  <br>*required*|version ordinal|integer (int32)|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Schema corresponding to the version|[SchemaInfo](#schemainfo)|
|**404**|Group with given name not found|No Content|
|**500**|Internal server error while fetching Group details|No Content|


#### Produces

* `application/json`


#### Tags

* Schema


#### Example HTTP request

##### Request path
```
/groups/string/schemas/versions/{versionOrdinal}
```


#### Example HTTP response

##### Response 200
```json
{
  "schemaName" : "string",
  "schemaType" : {
    "schemaType" : "string",
    "customTypeName" : "string"
  },
  "schemaData" : "string",
  "properties" : {
    "string" : "string"
  }
}
```


<a name="getschemasforschemaname"></a>
### GET /groups/{groupName}/schemas/{schemaName}/versions

#### Description
Fetch all schemas registered with the given schema name


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**groupName**  <br>*required*|Group name|string|
|**Path**|**schemaName**  <br>*required*|Schema name|string|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Versioned history of schemas registered under the group of specified schema type|[SchemaVersionsList](#schemaversionslist)|
|**404**|Group with given name not found|No Content|
|**500**|Internal server error while fetching Group details|No Content|


#### Produces

* `application/json`


#### Tags

* Schema


#### Example HTTP request

##### Request path
```
/groups/string/schemas/string/versions
```


#### Example HTTP response

##### Response 200
```json
{
  "schemas" : [ {
    "schemaInfo" : {
      "schemaName" : "string",
      "schemaType" : {
        "schemaType" : "string",
        "customTypeName" : "string"
      },
      "schemaData" : "string",
      "properties" : {
        "string" : "string"
      }
    },
    "version" : {
      "schemaName" : "string",
      "version" : 0,
      "ordinal" : 0
    }
  } ]
}
```


<a name="getlatestschemaforschemaname"></a>
### GET /groups/{groupName}/schemas/{schemaName}/versions/latest

#### Description
Fetch the properties of an existing Group


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**groupName**  <br>*required*|Group name|string|
|**Path**|**schemaName**  <br>*required*|Schema name|string|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Found latest schema in name|[SchemaWithVersion](#schemawithversion)|
|**404**|Group with given name not found|No Content|
|**500**|Internal server error while fetching Group details|No Content|


#### Produces

* `application/json`


#### Tags

* Schema


#### Example HTTP request

##### Request path
```
/groups/string/schemas/string/versions/latest
```


#### Example HTTP response

##### Response 200
```json
{
  "schemaInfo" : {
    "schemaName" : "string",
    "schemaType" : {
      "schemaType" : "string",
      "customTypeName" : "string"
    },
    "schemaData" : "string",
    "properties" : {
      "string" : "string"
    }
  },
  "version" : {
    "schemaName" : "string",
    "version" : 0,
    "ordinal" : 0
  }
}
```



