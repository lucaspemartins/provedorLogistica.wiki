# **Welcome to the provedorLogistica wiki!**

**This project is part of a REST API for logistics, for following the order deliveries**

### As part of CRUD, there are two operations, get and create.

1. Get the delivery by the order Id.

_GET: {apiroot}/logistica/rest/apiEntregas/entregaId/{orderId}_

Example:

localhost:8080/logistica/rest/apiEntregas/entregaId/1235

Request Headers: None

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

Possible responses: 200, 500, 404

2. Create Order with order number and customer id obligatorily.

_Create: {apiroot}logistica/rest/apiEntregas_

localhost:8080/logistica/rest/apiEntregas

Request Headers: None

Request Body: 

    {

        "id": "2",

        "numeroPedido": "1235",

        "idCliente": "2",

        "nomeRecebedor": "Thor",

        "cpfRecebedor": null,

        "dataHoraEntrega": null

    }

Possible responses: 200, 500, 400
