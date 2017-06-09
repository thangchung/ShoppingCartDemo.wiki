### RabbitMQ

- Make sure installing the RabbitMQ for Windows at https://www.rabbitmq.com/install-windows.html
- Enable the management UI at https://www.rabbitmq.com/management.html
- Create the `root` / `root` user
- Create the `shopping_cart` queue and `shopping_cart` vhost (assign the `root` user to this vhost)

### Service discovery

- Open the Command Prompt on your development box, then run [Consul](https://www.consul.io/downloads.html) in development mode `consul.exe agent -dev`

![Discovery Service](https://github.com/thangchung/ShoppingCartDemo/blob/master/docs/ServiceDiscovery.png)

### Build and run services

- `cd` to `builds` folder, and run `start_all_services.ps1` in Powershell window

Then we can access to services as below

- Customer Service: http://localhost:8801
- Order Service: http://localhost:8802
- Catalog Service: http://localhost:8803
- Checkout Service: http://localhost:8804
- Payment Service: http://localhost:8805
- Audit Service (core): http://localhost:8806
- API Gateway (core): http://localhost:8888/swagger
- Security Service (core): http://localhost:9999/.well-known/openid-configuration (`root@shoppingcart.com` / `root`)
- RabbitMQ endpoint (core): http://localhost:15672 (`guest` / `guest`)
- Discovery Service (core): http://localhost:8500

### Website

- Open the website at `http://localhost:3000`, then log in with `root@shoppingcart.com` / `root`

**Note**: Should run in **Administrator mode**