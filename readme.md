## pasarguard-compose
Panel and node in one docker-compose

### panel environments
```
UVICORN_PORT: 8000                                                              - panel port
UVICORN_HOST: "YOUR_DOMAIN"                                                     - panel domain
UVICORN_SSL_CERTFILE: "/var/lib/pasarguard-cert/certificate.crt"                - panel cert path (in docker)
UVICORN_SSL_KEYFILE: "/var/lib/pasarguard-cert/privateKey.key"                  - panel key path (in docker)
UVICORN_SSL_CA_TYPE: "private"                                                  - cert type: private - self-signed, public - CA-signed
SQLALCHEMY_DATABASE_URL: "sqlite+aiosqlite:////var/lib/pasarguard/db.sqlite3"   - database connect url
DEBUG: false                                                                    - debug mode
DOCS: false                                                                     - docs mode
```

### node environments
```
SERVICE_PORT: 62050                                                             - node port
SERVICE_PROTOCOL: "grpc"                                                        - node connect protocol
SSL_CERT_FILE: "/var/lib/pg-node/node_cert.pem"                                 - node cert path (in docker)
SSL_KEY_FILE: "/var/lib/pg-node/node_key.pem"                                   - node key path (in docker)
GENERATED_CONFIG_PATH: "/var/lib/pg-node"                                       - xray generated config path (in docker)
API_KEY: "YOUR_API_KEY"                                                         - node connect api key
```
