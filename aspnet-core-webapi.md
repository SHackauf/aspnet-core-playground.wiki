# Customers
## GET
### http://localhost:58266/api/customers/
**Result: 200 Ok**
`[
    {
        "id": 1,
        "name": "Customer1"
    },
    {
        "id": 2,
        "name": "Customer2"
    },
    {
        "id": 3,
        "name": "Customer3"
    }
]`
### http://localhost:58266/api/customers/1/
**Result: 200 Ok**
`{
    "id": 1,
    "name": "Customer1"
}`

**Result: 404 NotFound**
## HEAD
### http://localhost:58266/api/customers/1/
**Result: 200 Ok**

**Result: 404 NotFound**
## POST
### http://localhost:58266/api/customers/
**Body:**
`{
    "id": 0,
    "name": "CustomerX"
}`

**Result: 200 Ok**
`{
    "id": 4,
    "name": "CustomerX"
}`

**Result: 400 BadRequest**
## PUT
### http://localhost:58266/api/customers/1/
**Body:**
`{
    "id": 1,
    "name": "Customer1Changed"
}`

**Result: 200 Ok**
`{
    "id": 1,
    "name": "Customer1Changed"
}`

**Result: 404 NotFound**

**Result: 400 BadRequest**
## DEL
### http://localhost:58266/api/customers/1/
**Result: 204 NoContent**

**Result: 404 NotFound**
# Products
## GET
### http://localhost:58266/api/customers/1/products/
**Result: 200 Ok**
`[
    {
        "id": 1,
        "customerId": 1,
        "name": "Product1"
    },
    {
        "id": 2,
        "customerId": 1,
        "name": "Product2"
    },
    {
        "id": 3,
        "customerId": 1,
        "name": "Product3"
    }
]`
### http://localhost:58266/api/customers/1/products/1/
**Result: 200 Ok**
'{
    "id": 1,
    "customerId": 1,
    "name": "Product1"
}'

**Result: 404 NotFound**
## HEAD
### http://localhost:58266/api/customers/1/products/1/
**Result: 200 Ok**

**Result: 404 NotFound**
## POST
## PUT
## DEL