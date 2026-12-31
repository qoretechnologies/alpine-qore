# Qore 3.0 Alpine Linux Repository (`alpine-qore`)

APKBUILDs and signed Alpine Linux 3.25 (`x86_64` and `aarch64`) APK packages for **Qore 3.0** (built with ONNX Runtime, tokenizer, HTTP/2, HTTP/3, and LLVM JIT) and all 35 Qore 3.0 binary modules.

## Installing on Alpine 3.25 (`x86_64` and `aarch64`)

1. Install the repository public signing key:

```sh
wget -qO /etc/apk/keys/qore-alpine@qore.org.rsa.pub \
  https://raw.githubusercontent.com/qoretechnologies/alpine-qore/main/keys/qore-alpine@qore.org.rsa.pub
```

2. Add the Qore Alpine repository to `/etc/apk/repositories`:

```sh
echo "https://github.com/qoretechnologies/alpine-qore/releases/download" >> /etc/apk/repositories
```

3. Update the index and install Qore and any desired modules:

```sh
apk update
apk add qore
# Example modules:
apk add qore-pgsql-module qore-mysql-module qore-xml-module qore-ssh2-module qore-python-module
```

## Included Packages (`v3.25` / `x86_64` & `aarch64`)

- `qore` (3.0 with ONNX Runtime), `qore-dev`, `qore-doc`, `qore-tools`
- `qpid-proton`, `qpid-proton-dev` (for `qore-amqp-module`)
- All 35 Qore 3.0 binary modules:
  `amqp`, `cairo`, `fsevent`, `geos`, `git`, `grpc`, `imagemagick`, `jni`, `kalman`, `magic`, `markdown`, `msgpack`, `mysql`, `nats`, `ncurses`, `odbc`, `openldap`, `pdf`, `pgsql`, `process`, `proj`, `python`, `sqlite3`, `ssh`, `ssh2`, `sybase`, `sysconf`, `tar`, `treesitter`, `uuid`, `vss`, `xml`, `xmlsec`, `zip`, `zmq`

## Signing Key Fingerprint

- Public key: [`keys/qore-alpine@qore.org.rsa.pub`](keys/qore-alpine@qore.org.rsa.pub)
- SHA-256: `837282c446a23761f6f6c9cbee294fdd1a2fa2d3f7a90994dc67631233de8d87`
