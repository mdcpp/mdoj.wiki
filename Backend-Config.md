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
log_level = 2
opentelemetry = true

[database]
path = "database/backend.sqlite"
salt = "be sure to change it"

[[judger]]
name = "mdoj-judger"
type = "swarm"

[grpc]
trust_x_forwarded_for = true
public_pem = "../cert/cert.pem"
private_pem = "../cert/key.pem"

[imgur]
client_id = "fffffffffffffff"
client_secret = "ffffffffffffffffffffffffffffffffffffffff"
```