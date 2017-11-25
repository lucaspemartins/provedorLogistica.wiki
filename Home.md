# **Welcome to the provedorLogistica wiki!**

**This project is part of a REST API for logistics, for following the order deliveries**

### As part of CRUD, there are two operations, get and create.
### In order to perform the operations, the authorization is needed.

A table "users" is created to fetch "username" and "password" columns and the operations is allowed in case of the fields match with the user name and password passed on authorization header.


1. Get the delivery by the order Id.

_GET: {apiroot}/logistica/rest/apiEntregas/entregaId/{orderId}_

Example:

localhost:8080/logistica/rest/apiEntregas/entregaId/1235

Request Headers: Basic Auth with Username and Password

Request Body: None

Response Body:

    {

        "id": 1,

        "numeroPedido": "1234",

        "idCliente": 1,

        "nomeRecebedor": "Hulk",

        "cpfRecebedor": "123456789",

        "dataHoraEntrega": "1970-01-01 02:00:00"

    }

Possible responses: 200, 500, 404, 401

2. Create Order with order number and customer id obligatorily.

_Create: {apiroot}logistica/rest/apiEntregas_

localhost:8080/logistica/rest/apiEntregas

Request Headers: Basic Auth with Username and Password

Request Body: 

    {

        "numeroPedido": "1235",

        "idCliente": "2",

        "nomeRecebedor": "Thor",

        "cpfRecebedor": null,

        "dataHoraEntrega": null

    }

Possible responses: 200, 500, 400, 401
