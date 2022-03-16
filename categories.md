categories resource type

Methods

| Method         | return type         | description |
|----------------|---------------------|-------------|
| list category  | category collection |             |
| create category| category            |             |
| get category   | category            |             |
| update category| category            |             |
| delete category| None                |             |

Properties
| Property     | type      | description|
|--------------|-----------|------------|
| id           | string    |            |
| name         | string    |            |
| parent id    | string    |            |
| goal target  | int       |            |
| goal type    | GoalType  |            |
| note         | string    |            |
| hidden       | bool      |            |
| deleted      | bool      |            |

# List

Namespace: []

Permissions
One of the following permissions is required to call this API. To learn more, including how to choose permissions, see [permissions](http://wwww.test.com)
| permission type | Permissions (from least to most privileged) |
|-----------------|---------------------------------------------|
|                 |                                             |

http request
```http
GET /categories
```

Request body
Do not supply a request body for this method.

Response

Examples

Example 1: Get all categories