# ssh protect odoo

using ssh tunneling to view odoo

```sh
ssh -i ~/.ssh/client_private_key \
    -N -L 8888:web:8069 \
    odoo@docker_host -p 2222
```
