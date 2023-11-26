# Backend

In this document, we will give detail for those who want to contribute.

## Setup

Install `cargo`, `just` and `docker`, then run ``just prepare``.

Then run `just run` when you are ready to run.

At the first run, it will generate default config file at `config/config.toml`, you can modify it to test it.

Then, at the second run, it will generate default database at `database/backend.sqlite` file.

## Config

Default config:

```toml
bind_address = "0.0.0.0:8081"
log_level = 0

[database]
path = "database/backend.sqlite"
salt = "be sure to change it"

[[judger]]
uri = "http://127.0.0.1:8080"

[grpc]
trust_x_forwarded_for = false
public_pem = "cert.pem"
private_pem = "key.pem"
```