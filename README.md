# dokku rabbitmq [![Build Status](https://img.shields.io/github/actions/workflow/status/dokku/dokku-rabbitmq/ci.yml?branch=master&style=flat-square "Build Status")](https://github.com/dokku/dokku-rabbitmq/actions/workflows/ci.yml?query=branch%3Amaster) [![IRC Network](https://img.shields.io/badge/irc-libera-blue.svg?style=flat-square "IRC Libera")](https://webchat.libera.chat/?channels=dokku)

Official rabbitmq plugin for dokku. Currently defaults to installing [rabbitmq 4.4.2-management](https://hub.docker.com/_/rabbitmq/).

## Requirements

- dokku 0.35.x+
- docker 1.8.x

## Installation

```shell
# on 0.35.x+
sudo dokku plugin:install https://github.com/dokku/dokku-rabbitmq.git --name rabbitmq
```

## Commands

```
rabbitmq:app-links [<app>]                         # list all RabbitMQ service links for a given app
rabbitmq:certificate <service>                     # print the certificate the RabbitMQ service encrypts connections with
rabbitmq:create <service> [--create-flags...]      # create a RabbitMQ service
rabbitmq:create-database <service> <database>      # create a database in the RabbitMQ service
rabbitmq:create-user <service> <user> [<password>] # create a user in the RabbitMQ service
rabbitmq:destroy <service> [-f|--force]            # delete the RabbitMQ service/data/container if there are no links left
rabbitmq:destroy-database <service> <database> [-f|--force] # destroy a database created in the RabbitMQ service
rabbitmq:destroy-user <service> <user> [-f|--force] # destroy a user created in the RabbitMQ service
rabbitmq:enter <service>                           # enter or run a command in a running RabbitMQ service container
rabbitmq:exists <service>                          # check if the RabbitMQ service exists
rabbitmq:expose <service> <ports...>               # expose a RabbitMQ service on custom host:port if provided (random port on the 0.0.0.0 interface if otherwise unspecified)
rabbitmq:info [<service>] [--info-flags...]        # print the service information
rabbitmq:label <service> <key=value>...            # add docker labels to the service container
rabbitmq:link <service> [<app>] [--link-flags...]  # link the RabbitMQ service to the app
rabbitmq:link-migrate <service> [<app>]            # move apps linked to the RabbitMQ service off the deprecated docker link and onto a network
rabbitmq:linked <service> [<app>]                  # check if the RabbitMQ service is linked to an app
rabbitmq:links <service>                           # list all apps linked to the RabbitMQ service
rabbitmq:list                                      # list all RabbitMQ services
rabbitmq:logs <service> [-t|--tail [<tail-num>]]   # print the most recent log(s) for this service
rabbitmq:mount [--replace] <service> <source:container-dir[:options]>... # mount a host path or docker volume into the service container
rabbitmq:pause <service>                           # pause a running RabbitMQ service
rabbitmq:promote <service> [<app>]                 # promote service <service> as RABBITMQ_URL in <app>
rabbitmq:reexpose <service>                        # reexpose a RabbitMQ service, applying its expose settings
rabbitmq:reset <service> [-f|--force] [--database <database>] # delete all data in the RabbitMQ service, keeping the service and its links
rabbitmq:restart <service>                         # graceful shutdown and restart of the RabbitMQ service container
rabbitmq:set <service> <key> [<value>] [--id <id>] # set or clear a property for a service
rabbitmq:set-user-password <service> <user> [<password>] [-n|--no-restart] # change the password of a user created in the RabbitMQ service
rabbitmq:start <service>                           # start a previously stopped RabbitMQ service
rabbitmq:stop <service>                            # stop a running RabbitMQ service
rabbitmq:unexpose <service>                        # unexpose a previously exposed RabbitMQ service
rabbitmq:unlabel [--all] <service> [<key>...]      # remove one or all docker labels from the service container
rabbitmq:unlink <service> [<app>] [-n|--no-restart] # unlink the RabbitMQ service from the app
rabbitmq:unmount [--all] <service> [<source:container-dir>...] # remove one or all mounts from the service container
rabbitmq:upgrade <service> [--upgrade-flags...]    # upgrade service <service> to the specified versions
```

## Usage

Help for any commands can be displayed by specifying the command as an argument to rabbitmq:help. Plugin help output in conjunction with any files in the `docs/` folder is used to generate the plugin documentation. Please consult the `rabbitmq:help` command for any undocumented commands.

### Basic Usage

### create a RabbitMQ service

```shell
# usage
dokku rabbitmq:create <service> [--create-flags...]
```

flags:

- `--backend <string>`: the execution backend to create the service with, docker or compose (default: docker)
- `-c|--config-options <string>`: extra arguments for the process the service container runs, not docker flags; use mount for mounts
- `-C|--custom-env <string>`: semi-colon delimited environment variables to start the service with
- `--definition <string>`: the definition to run the service on, instead of the one its image and version resolve to
- `--enabled-plugins <string>`: a comma-separated list of the plugins the datastore runs, or all for every plugin its image ships, for datastores that choose their plugins (default: the datastore's default list)
- `-i|--image <string>`: the image name to start the service with
- `-I|--image-version <string>`: the image version to start the service with
- `-N|--initial-network <string>`: the initial network to attach the service to
- `--label <stringArray>`: a docker label to put on the service container, as <key>=<value>, repeatable
- `--log-driver <string>`: the docker logging driver to run the service container with (default: the daemon's own)
- `--log-opt <strings>`: a comma-separated list of key=value docker log options for the service container
- `-m|--memory <int>`: container memory limit in megabytes (default: unlimited)
- `-p|--password <string>`: override the user-level service password, for datastores that have one
- `-P|--post-create-network <strings>`: a comma-separated list of networks to attach the service container to after service creation
- `-S|--post-start-network <strings>`: a comma-separated list of networks to attach the service container to after service start
- `--restart <string>`: the docker restart policy to run the service container with (default: always)
- `-r|--root-password <string>`: override the root-level service password, for datastores that have one
- `--service-memory <string>`: memory in megabytes the datastore itself is told to use, such as a cache size or a heap, for datastores that support it (default: the datastore's own)
- `-s|--shm-size <string>`: override shared memory size for the service docker container
- `--volume <stringArray>`: a host path or docker volume to mount into the service container, as <source>:<container-dir>[:<options>], repeatable
- `--volume-target <stringArray>`: mount one of the definition's volumes at another container path, as <volume>=<container-dir>, repeatable
- `--wait-timeout <string>`: seconds to wait for the service to become ready (default: the datastore's own)

Create a rabbitmq service named lollipop:

```shell
dokku rabbitmq:create lollipop
```

You can also specify the image and image version to use for the service. It *must* be compatible with the rabbitmq image.

```shell
dokku rabbitmq:create lollipop --image "rabbitmq" --image-version "4.4.2-management"
```

An image other than rabbitmq has no version to fall back on, because the version this plugin pins belongs to rabbitmq, so name one alongside it.

```shell
dokku rabbitmq:create lollipop --image <image> --image-version <version>
```

You can also specify custom environment variables to start the rabbitmq service in semicolon-separated form.

```shell
dokku rabbitmq:create lollipop --custom-env "USER=alpha;HOST=beta"
```

The container log is bounded by whatever `dokku logs:set --global max-size` says, and by dokku's own default where it says nothing, which a service may override for itself.

```shell
dokku rabbitmq:create lollipop --log-opt max-size=20m,max-file=3
```

The container is restarted by docker whenever it stops, which a service may change for itself.

```shell
dokku rabbitmq:create lollipop --restart unless-stopped
```

The container carries a docker label for each --label, which may be repeated, beyond the ones dokku puts on it. Keys starting with `dokku.` or `com.dokku.` are dokku's own and are refused.

```shell
dokku rabbitmq:create lollipop --label traefik.enable=true --label com.example.team=data
```

The service is waited on until it answers, for as long as the datastore's own default, which a slow host may raise for every service with `dokku rabbitmq:set --global wait-timeout` or a service may raise for itself.

```shell
dokku rabbitmq:create lollipop --wait-timeout 120
```

The config options are handed to the process the container runs, not to docker, so a host path or docker volume is mounted with --volume, which may be repeated.

```shell
dokku rabbitmq:create lollipop --volume /var/lib/dokku/data/storage/lollipop:/opt/extra:ro
```

The definition's own volumes can be mounted at another path in the container, for an image that keeps its data somewhere else, with --volume-target, which may be repeated.

```shell
dokku rabbitmq:create lollipop --volume-target data=/srv/rabbitmq
```

The service passwords are generated unless they are given. A datastore without a root password refuses --root-password rather than dropping it.

```shell
dokku rabbitmq:create lollipop --password <password> --root-password <root-password>
```

### delete the RabbitMQ service/data/container if there are no links left

```shell
# usage
dokku rabbitmq:destroy <service> [-f|--force]
```

flags:

- `-f|--force`: force the destruction of the service

Destroy the service, it's data, and the running container:

```shell
dokku rabbitmq:destroy lollipop
```

A service that is still linked to an app is not destroyed, and the apps it is linked to are named. Unlink them first.

### print the service information

```shell
# usage
dokku rabbitmq:info [<service>] [--info-flags...]
```

flags:

- `--backend`: show the execution backend the service was created with
- `--backup-access-key-id-fingerprint`: show a sha256 fingerprint of the stored backup access key id
- `--backup-all-databases`: show whether backups hold every database in the service rather than only the one named for it
- `--backup-auth-fingerprint`: show a sha256 fingerprint of the stored backup access key id and secret
- `--backup-authenticated`: show whether backup credentials are stored for the service
- `--backup-bucket`: show the bucket scheduled backups are shipped to
- `--backup-default-region`: show the region backups authenticate against
- `--backup-encrypted`: show whether scheduled backups are encrypted with a passphrase
- `--backup-encryption-fingerprint`: show a sha256 fingerprint of the stored backup passphrase
- `--backup-endpoint-url`: show the s3-compatible endpoint backups are shipped to
- `--backup-keyserver`: show the keyserver backup public keys are fetched from
- `--backup-mailto`: show who cron mails the output of scheduled backups to in place of the global MAILTO
- `--backup-object-name`: show the name backups are uploaded under in place of the default
- `--backup-public-key-id`: show the gpg public key id backups are encrypted with
- `--backup-schedule`: show the cron schedule backups run on
- `--backup-schedules`: show every scheduled backup, as id, schedule, bucket and use-iam
- `--backup-secret-access-key-fingerprint`: show a sha256 fingerprint of the stored backup secret access key
- `--backup-signature-version`: show the signature version backups authenticate with
- `--backup-storage-class`: show the s3 storage class backups are uploaded with
- `--backup-timestamp`: show whether backups are uploaded under a key ending in the time they started
- `--backup-use-iam`: show whether scheduled backups authenticate with an instance role
- `--config-dir`: show the service configuration directory
- `--config-options`: show the config options the service container is run with
- `--custom-env`: show the custom environment the service container is run with
- `--data-dir`: show the service data directory
- `--database-name`: show the name of the database inside the service
- `--databases`: show the databases an app can be linked to in the service, space separated
- `--definition`: show the definition the service was created with
- `--dsn`: show the service DSN
- `--enabled-plugins`: show the plugins the service runs, all when it runs every plugin its image ships
- `--export-args`: show the extra arguments every export of the service is run with
- `--expose-host`: show the host the exposed DSN names
- `--expose-mode`: show whether exposed ports are published through an ambassador or directly by the service container
- `--exposed-dsn`: show the DSN the service is reached at through its exposed ports
- `--exposed-ports`: show service exposed ports
- `--id`: show the service container id
- `--image`: show the image the service runs
- `--image-version`: show the image version the service was created with
- `--import-args`: show the extra arguments every import into the service is run with
- `--initial-network`: show the initial network being connected to
- `--internal-ip`: show the service internal ip
- `--labels`: show the docker labels the service container is made with beyond dokku's own, as a json object
- `--links`: show the service app links
- `--log-driver`: show the docker logging driver the service container is run with
- `--log-opt`: show the docker log options the service container is run with
- `--memory`: show the memory limit the service container is run with
- `--mounts`: show the host paths and docker volumes mounted into the service container
- `--password-fingerprint`: show a sha256 fingerprint of the service password
- `--port-bind-address`: show the address exposed ports without one of their own are bound on
- `--port-source-range`: show the only range of client addresses the exposed ports accept
- `--post-create-network`: show the networks to attach to after service container creation
- `--post-start-network`: show the networks to attach to after service container start
- `--restart-policy`: show the restart policy the service container is run with
- `--root-password-fingerprint`: show a sha256 fingerprint of the service root password
- `--service`: show the name of the service
- `--service-memory`: show the memory in megabytes the datastore itself is told to use
- `--service-root`: show the service root directory
- `--shm-size`: show the shared memory size the service container is run with
- `--status`: show the service running status
- `--users`: show the users an app can be linked as in the service, space separated
- `--version`: show the service image version
- `--volume-targets`: show the container paths the service's volumes are mounted at in place of the definition's
- `--wait-timeout`: show the seconds the service is waited on to become ready

Get connection information as follows:

```shell
dokku rabbitmq:info lollipop
```

Alongside the connection information this reports the properties set on the service, the state it was created with, and its backup settings. A property that was never set, or that was unset, reports as empty. Omit the service to report on every rabbitmq service:

```shell
dokku rabbitmq:info
```

The information can be read by machine, one json object per service:

```shell
dokku rabbitmq:info lollipop --format json
```

You can also retrieve a specific piece of service info via a flag, which prints it on its own:

```shell
dokku rabbitmq:info lollipop --dsn
dokku rabbitmq:info lollipop --status
dokku rabbitmq:info lollipop --internal-ip
dokku rabbitmq:info lollipop --initial-network
dokku rabbitmq:info lollipop --databases
dokku rabbitmq:info lollipop --users
```

> NOTE: a flag cannot be combined with --format, and only one may be given

The exposed dsn is the one a client off the host connects with. It names the expose-host, or the first global domain without one, and is empty until the service is exposed and there is a host to name:

```shell
dokku rabbitmq:info lollipop --exposed-dsn
```

The properties rabbitmq:set writes are reported under the names it takes, so a value read here can be written back:

```shell
dokku rabbitmq:set lollipop initial-network my-network
```

The stored backup credentials and passphrase are never printed. Each is reported as a lowercase hex sha256 fingerprint of that stored value, with surrounding whitespace trimmed, so a copy of one value can be compared against it:

```shell
dokku rabbitmq:info lollipop --backup-access-key-id-fingerprint
dokku rabbitmq:info lollipop --backup-secret-access-key-fingerprint
dokku rabbitmq:info lollipop --backup-encryption-fingerprint
```

A fingerprint is empty when that value is not stored. The access key id and the secret are also reported as one fingerprint of the pair, which is empty until both are stored and is what backup-auth writes in one call:

```shell
dokku rabbitmq:info lollipop --backup-auth-fingerprint
```

The service's passwords are reported the same way, and are empty for a password the datastore does not have:

```shell
dokku rabbitmq:info lollipop --password-fingerprint
```

The same fingerprints can be computed from the values that were passed to set, backup-auth and backup-set-encryption:

```
printf '%s' "$AWS_ACCESS_KEY_ID" | sha256sum
printf '%s' "$AWS_SECRET_ACCESS_KEY" | sha256sum
printf '%s\n%s' "$AWS_ACCESS_KEY_ID" "$AWS_SECRET_ACCESS_KEY" | sha256sum
printf '%s' "$PASSPHRASE" | sha256sum
printf '%s' "$PASSWORD" | sha256sum
```

### list all RabbitMQ services

```shell
# usage
dokku rabbitmq:list
```

List all services:

```shell
dokku rabbitmq:list
```

### print the most recent log(s) for this service

```shell
# usage
dokku rabbitmq:logs <service> [-t|--tail [<tail-num>]]
```

flags:

- `-t|--tail <int>`: tail the logs, optionally showing this many lines

You can tail logs for a particular service:

```shell
dokku rabbitmq:logs lollipop
```

By default, logs will not be tailed, but you can do this with the --tail flag:

```shell
dokku rabbitmq:logs lollipop --tail
```

By default the last 100 lines are shown, but a different count can be specified:

```shell
dokku rabbitmq:logs lollipop --tail=5
```

### link the RabbitMQ service to the app

```shell
# usage
dokku rabbitmq:link <service> [<app>] [--link-flags...]
```

flags:

- `-a|--alias <string>`: the prefix of the config variable the service url is set as on the app, which is suffixed with _URL
- `--database <string>`: the database in the service to link the app to, in place of the one named for the service
- `-e|--env-var <string>`: the full name of the config variable the service url is set as on the app, used instead of an alias and not suffixed with _URL
- `-n|--no-restart`: whether to skip restarting the app
- `-q|--querystring <string>`: ampersand delimited querystring arguments to append to the service url after a ?
- `--user <string>`: the user in the service to link the app as, in place of the one the service was created with

A rabbitmq service can be linked to a container. The app and the service are put on a private docker network made for that link alone, so the app reaches the service as dokku-rabbitmq-lollipop, and two apps linked to the same service cannot reach each other through it. The app's running containers join it straight away, and the containers it is built, deployed and run in from then on join it when they are made. Here we link it to our `playground` app.

> NOTE: this will restart your app

```shell
dokku rabbitmq:link lollipop playground
```

The following will be set on the linked application by default:

```
RABBITMQ_URL=amqp://:SOME_PASSWORD@dokku-rabbitmq-lollipop:5672
```

The host exposed here only works internally in docker containers. If you want your container to be reachable from outside, you should use the `expose` subcommand. Earlier versions of the plugin linked an app with a docker link, which docker has deprecated, and which set `DOKKU_RABBITMQ_LOLLIPOP_PORT` style variables on the app's containers. Docker 29 no longer sets them, so an app reading them should read `RABBITMQ_URL` instead. An app linked that way keeps its docker link, and updating the plugin warns about it, until it is moved onto a network with rabbitmq:link-migrate.

> NOTE: every link uses a docker network of its own. docker's default address pools hold about 31 networks, so a server with many links may need a larger default-address-pools setting in /etc/docker/daemon.json, which only applies once docker is restarted. A link that cannot get a network fails and says what to change, and nothing is set on the app.

Another service can be linked to your app:

```shell
dokku rabbitmq:link other_service playground
```

The url can be set under another name with the `--alias` flag. The value given is the prefix of the config variable, which is suffixed with `_URL` and holds the same url:

```shell
dokku rabbitmq:link lollipop playground --alias BLUE_RABBITMQ
```

This will set the following on the linked application instead of `RABBITMQ_URL`:

```
BLUE_RABBITMQ_URL=amqp://:SOME_PASSWORD@dokku-rabbitmq-lollipop:5672
```

An alias whose variable is already set on the app is refused, and unlink removes the variable whatever alias it was set under. An app that expects the url under a name that does not end in `_URL` can be given that name in full with the `--env-var` flag, which cannot be combined with `--alias`:

```shell
dokku rabbitmq:link lollipop playground --env-var MB_DB_CONNECTION_URI
```

This will set the following on the linked application instead of `RABBITMQ_URL`:

```
MB_DB_CONNECTION_URI=amqp://:SOME_PASSWORD@dokku-rabbitmq-lollipop:5672
```

A name already set on the app is refused. Arguments can be appended to the url as a querystring with the `--querystring` flag:

```shell
dokku rabbitmq:link lollipop playground --querystring "foo=bar&baz=qux"
```

This will cause `RABBITMQ_URL` to be set as:

```
amqp://:SOME_PASSWORD@dokku-rabbitmq-lollipop:5672?foo=bar&baz=qux
```

It is possible to change the protocol for `RABBITMQ_URL` by setting the environment variable `RABBITMQ_DATABASE_SCHEME` on the app. Link records the variable it set, so unlink still removes it after the scheme or querystring on it changes. A link made by an earlier version of the plugin is recorded the next time link or promote runs for it, and until then we advise you to unlink before changing the scheme.

```shell
dokku config:set playground RABBITMQ_DATABASE_SCHEME=amqp2
dokku rabbitmq:link lollipop playground
```

This will cause `RABBITMQ_URL` to be set as:

```
amqp2://:SOME_PASSWORD@dokku-rabbitmq-lollipop:5672
```

An app can be linked to a database made with create-database rather than the one named for the service with the `--database` flag:

```shell
dokku rabbitmq:link lollipop playground --database paintshop
```

An app can be linked as a user made with create-user rather than as the service's own with the `--user` flag, which can be combined with the `--database` flag:

```shell
dokku rabbitmq:link lollipop playground --user painter
```

The database and user a link was made on are recorded, so unlink, promote and a password change find the url they gave the app. An app that is already linked has to be unlinked and linked again to move it to another database or user.

### move apps linked to the RabbitMQ service off the deprecated docker link and onto a network

```shell
# usage
dokku rabbitmq:link-migrate <service> [<app>]
```

Earlier versions of the plugin, and the bash plugins before them, linked an app with a docker link, which docker 30.0 removes. Such a link keeps working until it is moved, and updating the plugin and deploying the app warn about it. Move every app linked to the lollipop rabbitmq service onto the network of its link:

```shell
dokku rabbitmq:link-migrate lollipop
```

Move only the `playground` app:

```shell
dokku rabbitmq:link-migrate lollipop playground
```

The network is made and the app's running containers join it before the docker link is removed, so nothing is restarted, and the app's config is not changed, since the service answers to the same host on the network. An app that cannot be moved keeps its docker link, the error says why, and the other apps are still moved. An app that was already moved is put back on its network, which repairs a network that went missing.

> NOTE: every link uses a docker network of its own. a host that runs out of docker's address pools is told the default-address-pools setting to add to /etc/docker/daemon.json. it only applies once docker is restarted, as a reload does not apply it, and then the command can be run again.

### unlink the RabbitMQ service from the app

```shell
# usage
dokku rabbitmq:unlink <service> [<app>] [-n|--no-restart]
```

flags:

- `-n|--no-restart`: whether to skip restarting the app

You can unlink a rabbitmq service:

> NOTE: this will restart your app and unset related environment variables

```shell
dokku rabbitmq:unlink lollipop playground
```

The network the link ran over is removed straight away, so the app's running containers can no longer reach the service, even with `--no-restart`. An app is still linked after its `RABBITMQ_URL` is changed to point elsewhere, and is unlinked the same way. The variable it now holds is not the service's, so it is left alone, nothing is unset, the app is not restarted, and a warning says so. A variable link set that has only had its scheme or querystring changed still points at the service, and is unset.

### set or clear a property for a service

```shell
# usage
dokku rabbitmq:set <service> <key> [<value>] [--id <id>]
```

flags:

- `--allow-restart`: restart or reexpose the service when the property only takes effect that way and its value changed
- `--ambassador-image <string>`: the image to make the ambassador from, with a tag or digest, overriding the ambassador-image global property
- `--global`: set the property for every service of the datastore, taking <datastore-type> <key> [<value>] with no service name
- `--id <string>`: record the property on this backup schedule instead of on the service
- `--no-restart`: do not restart the linked apps when a password change updates the url they hold

Set the network to attach after the service container is started:

```shell
dokku rabbitmq:set lollipop post-create-network custom-network
```

Set multiple networks:

```shell
dokku rabbitmq:set lollipop post-create-network custom-network,other-network
```

Unset the post-create-network value:

```shell
dokku rabbitmq:set lollipop post-create-network
```

Limit the container to 512 megabytes of memory, or go back to no limit with 0:

```shell
dokku rabbitmq:set lollipop memory 512
```

Give the container a shared memory size of its own:

```shell
dokku rabbitmq:set lollipop shm-size 256m
```

Start the container with semi-colon delimited environment variables of your own:

```shell
dokku rabbitmq:set lollipop custom-env "TZ=UTC;LANG=C.UTF-8"
```

Pass extra arguments to the process the service container runs. These are not docker flags, so use mount for mounts. The value follows -- so that its leading dash is not read as a flag:

```shell
dokku rabbitmq:set lollipop config-options -- "<config-options...>"
```

Go back to running the process with the datastore's own arguments alone:

```shell
dokku rabbitmq:set lollipop config-options
```

Change the password in the datastore and in the url every linked app holds, restarting the apps. The value is never printed back, and info reports a fingerprint of it:

```shell
dokku rabbitmq:set lollipop password "<new-password>"
```

Give the linked apps the new url without restarting them:

```shell
dokku rabbitmq:set --no-restart lollipop password "<new-password>"
```

Cap the container log at a size of your own rather than the one it inherits:

```shell
dokku rabbitmq:set lollipop log-opt max-size=20m,max-file=3
```

Keep the log unbounded, which is what a service had before there was anything to say here:

```shell
dokku rabbitmq:set lollipop log-opt max-size=unlimited
```

Send the container log somewhere other than the daemon's own driver:

```shell
dokku rabbitmq:set lollipop log-driver journald
```

Restart the container unless it was stopped on purpose, including across a docker restart:

```shell
dokku rabbitmq:set lollipop restart-policy unless-stopped
```

Go back to always restarting the container:

```shell
dokku rabbitmq:set lollipop restart-policy
```

Wait up to two minutes for the service to answer, used the next time it is started:

```shell
dokku rabbitmq:set lollipop wait-timeout 120
```

Go back to the wait timeout the host or the datastore sets:

```shell
dokku rabbitmq:set lollipop wait-timeout
```

Publish exposed ports that have no address of their own on one address rather than on every interface:

```shell
dokku rabbitmq:set lollipop port-bind-address 10.0.0.5
```

Only accept connections to the exposed ports from clients in one `IP` address or `CIDR`:

```shell
dokku rabbitmq:set lollipop port-source-range 10.0.0.0/8
```

Go back to accepting every client:

```shell
dokku rabbitmq:set lollipop port-source-range
```

Name the host the exposed dsn points clients at, when they reach the server by a name or address other than its global domain. It does not change where the ports are bound:

```shell
dokku rabbitmq:set lollipop expose-host db.example.com
```

Go back to naming the first global domain:

```shell
dokku rabbitmq:set lollipop expose-host
```

Publish the exposed ports on the service container itself rather than through an ambassador container, which relays every connection. A port-source-range cannot be used with it:

```shell
dokku rabbitmq:set lollipop expose-mode direct
```

Go back to publishing the exposed ports through an ambassador container:

```shell
dokku rabbitmq:set lollipop expose-mode
```

Mount one of the definition's volumes at another path in the container, for an image that keeps its data somewhere else. Each volume is named by where it lives in the service directory (config/rabbitmq.conf, data, certs, config/tls.conf), and several are separated by spaces:

```shell
dokku rabbitmq:set lollipop volume-targets data=/srv/rabbitmq
```

Go back to mounting every volume where the definition does:

```shell
dokku rabbitmq:set lollipop volume-targets
```

> NOTE: a network, a log setting, a restart policy, a volume target, the config options, the custom environment, the memory limit or the shared memory size reaches the container the next time one is built, and set warns that it does. rabbitmq:restart keeps the container it has, so use rabbitmq:stop and then rabbitmq:start on a service that is already running.
> NOTE: a port-bind-address or port-source-range reaches an exposed service with rabbitmq:reexpose, which replaces the container publishing its ports and leaves the service container running.
> NOTE: an expose-mode, or a port-bind-address for a service exposed directly, reaches an exposed service with rabbitmq:reexpose, which stops and starts a running service after asking. It also reaches the service the next time it is restarted, or stopped and started.

### mount a host path or docker volume into the service container

```shell
# usage
dokku rabbitmq:mount [--replace] <service> <source:container-dir[:options]>...
```

flags:

- `--replace`: replace the service's entire set of mounts with the ones given
- `--volume-chown <string>`: who to hand the mounted directory to, for a host path inside the service's directory; not valid with --replace
- `--volume-options <string>`: comma-separated docker mount options, such as z or nocopy; not valid with --replace
- `--volume-readonly`: mount the volume read only; not valid with --replace
- `--volume-subpath <string>`: a subpath within the source to mount rather than the source itself; not valid with --replace

Mount a host directory into the service container:

```shell
dokku rabbitmq:mount lollipop /var/lib/dokku/data/storage/lollipop:/opt/extra
```

The source is an absolute host path, which must already exist, or the name of a docker volume. Options follow a second colon: ro or rw, docker's own mount options, volume-subpath=<path> and volume-chown=<option>:

```shell
dokku rabbitmq:mount lollipop /var/lib/dokku/data/storage/lollipop:/opt/extra:ro,z
```

A subpath mounts a directory within the source rather than the source itself. A docker volume mounted from a subpath needs Docker Engine 26.0 or newer, and takes no mount option but nocopy.

```shell
dokku rabbitmq:mount lollipop my-volume:/opt/extra:volume-subpath=uploads
```

A chown hands the mounted directory to a user before the container is made: herokuish, heroku, paketo, root or a uid. It is only taken for a host path inside the service's own directory.

```shell
dokku rabbitmq:mount lollipop /var/lib/dokku/services/rabbitmq/lollipop/extra:/opt/extra:volume-chown=heroku
```

The same can be said with flags instead:

```shell
dokku rabbitmq:mount lollipop /var/lib/dokku/data/storage/lollipop:/opt/extra --volume-readonly --volume-options z
```

Mounting the same source at the same directory again rewrites its options:

```shell
dokku rabbitmq:mount lollipop /var/lib/dokku/data/storage/lollipop:/opt/extra
```

Replace every mount the service has with the ones given:

```shell
dokku rabbitmq:mount --replace lollipop /srv/a:/opt/a:ro /srv/b:/opt/b
```

> NOTE: a mount cannot land where one of the definition's volumes is mounted, which for a volume moved with the volume-targets property is where it was moved to.
> NOTE: a mount reaches the container the next time one is built. rabbitmq:restart keeps the container it has, so use rabbitmq:stop and then rabbitmq:start on a service that is already running.

### remove one or all mounts from the service container

```shell
# usage
dokku rabbitmq:unmount [--all] <service> [<source:container-dir>...]
```

flags:

- `--all`: remove every mount the service has

Remove a mount, naming it the way it was mounted:

```shell
dokku rabbitmq:unmount lollipop /var/lib/dokku/data/storage/lollipop:/opt/extra
```

Remove every mount the service has:

```shell
dokku rabbitmq:unmount --all lollipop
```

> NOTE: the mount is removed from the container the next time one is built. rabbitmq:restart keeps the container it has, so use rabbitmq:stop and then rabbitmq:start on a service that is already running.

### add docker labels to the service container

```shell
# usage
dokku rabbitmq:label <service> <key=value>...
```

Add a label to the service container:

```shell
dokku rabbitmq:label lollipop traefik.enable=true
```

Several may be given at once, and a value may hold commas and spaces:

```shell
dokku rabbitmq:label lollipop com.example.team=data "traefik.http.routers.lollipop.middlewares=auth,compress"
```

Labelling a key the service already has replaces its value. Keys starting with `dokku.` or `com.dokku.` are dokku's own and are refused.

> NOTE: a label reaches the container the next time one is built. rabbitmq:restart keeps the container it has, so use rabbitmq:stop and then rabbitmq:start on a service that is already running.

### remove one or all docker labels from the service container

```shell
# usage
dokku rabbitmq:unlabel [--all] <service> [<key>...]
```

flags:

- `--all`: remove every label the service has

Remove a label, naming it by its key:

```shell
dokku rabbitmq:unlabel lollipop traefik.enable
```

Remove every label the service was given:

```shell
dokku rabbitmq:unlabel --all lollipop
```

> NOTE: the label is removed from the container the next time one is built. rabbitmq:restart keeps the container it has, so use rabbitmq:stop and then rabbitmq:start on a service that is already running.

### Service Lifecycle

The lifecycle of each service can be managed through the following commands:

### enter or run a command in a running RabbitMQ service container

```shell
# usage
dokku rabbitmq:enter <service>
```

A shell can be opened against a running service. Filesystem changes will not be saved to disk.

> NOTE: disconnecting from ssh while running this command may leave zombie processes due to moby/moby#9098

```shell
dokku rabbitmq:enter lollipop
```

You may also run a command directly against the service. Filesystem changes will not be saved to disk.

```shell
dokku rabbitmq:enter lollipop touch /tmp/test
```

### expose a RabbitMQ service on custom host:port if provided (random port on the 0.0.0.0 interface if otherwise unspecified)

```shell
# usage
dokku rabbitmq:expose <service> <ports...>
```

flags:

- `--ambassador-image <string>`: the image to make the ambassador from, with a tag or digest, overriding the ambassador-image global property
- `-f|--force`: stop and start a running service without asking when its container has to publish other ports

Expose the service on the service's normal ports, allowing access to it from the public interface (`0.0.0.0`):

```shell
dokku rabbitmq:expose lollipop 5672 4369 35197 15672 5671 15671
```

Expose the service on the service's normal ports, with the first on a specified ip address (127.0.0.1):

```shell
dokku rabbitmq:expose lollipop 127.0.0.1:5672 4369 35197 15672 5671 15671
```

Expose the service on random ports on a single address, and only to clients in one network:

```shell
dokku rabbitmq:set lollipop port-bind-address 10.0.0.5
dokku rabbitmq:set lollipop port-source-range 10.0.0.0/8
dokku rabbitmq:expose lollipop
```

Expose the service by publishing its ports on the service container itself rather than through an ambassador container. A running service is stopped and started to publish them, after asking, or without asking when --force is given:

```shell
dokku rabbitmq:set lollipop expose-mode direct
dokku rabbitmq:expose lollipop --force
```

Expose the service through an ambassador made from another image:

```shell
dokku rabbitmq:expose lollipop --ambassador-image dokku/ambassador:0.8.4
```

Print the dsn a client off the host connects with, which names the expose-host or the first global domain:

```shell
dokku rabbitmq:info lollipop --exposed-dsn
```

### unexpose a previously exposed RabbitMQ service

```shell
# usage
dokku rabbitmq:unexpose <service>
```

flags:

- `-f|--force`: stop and start a running service without asking when its container has to publish other ports

Unexpose the service, removing access to it from the public interface (`0.0.0.0`):

```shell
dokku rabbitmq:unexpose lollipop
```

Unexpose a running service exposed directly, stopping and starting it without asking so that its container stops publishing the ports:

```shell
dokku rabbitmq:unexpose lollipop --force
```

### reexpose a RabbitMQ service, applying its expose settings

```shell
# usage
dokku rabbitmq:reexpose <service>
```

flags:

- `--ambassador-image <string>`: the image to make the ambassador from, with a tag or digest, overriding the ambassador-image global property
- `-f|--force`: stop and start a running service without asking when its container has to publish other ports

Apply a changed port-bind-address or port-source-range to an exposed service, on the ports it is already exposed on:

```shell
dokku rabbitmq:set lollipop port-source-range 10.0.0.0/8
dokku rabbitmq:reexpose lollipop
```

Move an exposed service between being published through an ambassador and directly, stopping and starting it without asking:

```shell
dokku rabbitmq:set lollipop expose-mode direct
dokku rabbitmq:reexpose lollipop --force
```

Replace the ambassador with one made from another image, for this command with --ambassador-image or for every service with the ambassador-image global property. The flag wins over the global property:

```shell
dokku rabbitmq:reexpose lollipop --ambassador-image dokku/ambassador:0.8.4
dokku rabbitmq:set --global ambassador-image dokku/ambassador:0.8.4
```

> NOTE: a service published through an ambassador only has the ambassador replaced, so the service keeps running, though connections made through the exposed ports are dropped. An ambassador that already matches the service's settings and is publishing is left alone.
> NOTE: a service whose container has to publish other ports, because it is exposed directly or is being moved between expose modes, is stopped and started. A running service is asked about first, and nothing is changed if the answer is no.
> NOTE: A service that is not exposed is refused, as is one published through an ambassador that is not running.

### promote service <service> as RABBITMQ_URL in <app>

```shell
# usage
dokku rabbitmq:promote <service> [<app>]
```

If you have a rabbitmq service linked to an app and try to link another rabbitmq service another link environment variable will be generated automatically:

```
DOKKU_RABBITMQ_AQUA_URL=amqp://:ANOTHER_PASSWORD@dokku-rabbitmq-other-service:5672/other_service
```

You can promote the new service to be the primary one:

> NOTE: this will restart your app

```shell
dokku rabbitmq:promote other_service playground
```

This will replace `RABBITMQ_URL` with the url from other_service and generate another environment variable to hold the previous value if necessary. You could end up with the following for example:

```
RABBITMQ_URL=amqp://:ANOTHER_PASSWORD@dokku-rabbitmq-other-service:5672/other_service
DOKKU_RABBITMQ_AQUA_URL=amqp://:ANOTHER_PASSWORD@dokku-rabbitmq-other-service:5672/other_service
DOKKU_RABBITMQ_BLACK_URL=amqp://:SOME_PASSWORD@dokku-rabbitmq-lollipop:5672/lollipop
```

### start a previously stopped RabbitMQ service

```shell
# usage
dokku rabbitmq:start <service>
```

flags:

- `--ambassador-image <string>`: the image to make the ambassador from, with a tag or digest, overriding the ambassador-image global property

Start the service:

```shell
dokku rabbitmq:start lollipop
```

A service comes back on the version it was created with, or was last upgraded to, whatever version the plugin ships now. The image is fetched if the host no longer has it. A service that has never recorded a version and has no container left to read one from cannot be placed, and is reported rather than started on a guess. Use rabbitmq:upgrade to say which version it should run.

### stop a running RabbitMQ service

```shell
# usage
dokku rabbitmq:stop <service>
```

Stop the service and removes the running container:

```shell
dokku rabbitmq:stop lollipop
```

### pause a running RabbitMQ service

```shell
# usage
dokku rabbitmq:pause <service>
```

Pause the running container for the service:

```shell
dokku rabbitmq:pause lollipop
```

### graceful shutdown and restart of the RabbitMQ service container

```shell
# usage
dokku rabbitmq:restart <service>
```

flags:

- `--ambassador-image <string>`: the image to make the ambassador from, with a tag or digest, overriding the ambassador-image global property

Restart the service:

```shell
dokku rabbitmq:restart lollipop
```

### upgrade service <service> to the specified versions

```shell
# usage
dokku rabbitmq:upgrade <service> [--upgrade-flags...]
```

flags:

- `--ambassador-image <string>`: the image to make the ambassador from, with a tag or digest, overriding the ambassador-image global property
- `-c|--config-options <string>`: extra arguments for the process the service container runs, not docker flags; use mount for mounts
- `-C|--custom-env <string>`: semi-colon delimited environment variables to start the service with
- `--definition <string>`: the definition to move the service onto, instead of the one its image and version resolve to
- `-f|--force`: export and import the data without asking when the upgrade cannot migrate it in place, and fall back to that when an in-place migration fails
- `-i|--image <string>`: the image to upgrade the service to
- `-I|--image-version <string>`: the image version to upgrade the service to
- `-N|--initial-network <string>`: the initial network to attach the service to
- `--label <stringArray>`: a docker label to put on the service container, as <key>=<value>, repeatable; replaces every label the service has
- `--log-driver <string>`: the docker logging driver to run the service container with (default: the daemon's own)
- `--log-opt <strings>`: a comma-separated list of key=value docker log options for the service container
- `-m|--memory <int>`: container memory limit in megabytes, 0 for unlimited
- `--no-migrate`: place the service on the --definition named with its data left where it is, for a service whose data that definition already reads
- `-P|--post-create-network <strings>`: a comma-separated list of networks to attach the service container to after service creation
- `-S|--post-start-network <strings>`: a comma-separated list of networks to attach the service container to after service start
- `--restart <string>`: the docker restart policy to run the service container with (default: always)
- `-R|--restart-apps`: whether to stop and start the linked apps around the upgrade, required for one that migrates the data
- `--service-memory <string>`: memory in megabytes the datastore itself is told to use, such as a cache size or a heap, empty for the datastore's own
- `-s|--shm-size <string>`: override shared memory size for the service docker container
- `--volume <stringArray>`: a host path or docker volume to mount into the service container, as <source>:<container-dir>[:<options>], repeatable
- `--volume-target <stringArray>`: mount one of the definition's volumes at another container path, as <volume>=<container-dir>, repeatable
- `--wait-timeout <string>`: seconds to wait for the service to become ready (default: the datastore's own)

You can upgrade an existing service to a new image or image-version:

```shell
dokku rabbitmq:upgrade lollipop
```

This is the only command that changes the version a service runs. With no version named it moves to the newest the service's own major version ships, which leaves the data where it is.

```shell
dokku rabbitmq:upgrade lollipop --image-version 1.2.3
```

Moving across a major version has to be asked for by name, because it is not a tag change: the data is mounted somewhere different under the new one, and pointing the version back does not undo it. A service keeps the mounts it has unless --volume is passed, which replaces them, and each one is checked against the new container before the old one is taken away.

```shell
dokku rabbitmq:upgrade lollipop --volume /var/lib/dokku/data/storage/lollipop:/opt/extra:ro
```

A service keeps the volume targets it has unless --volume-target is passed, which replaces them, and an upgrade onto a definition that does not mount a volume the service moved is refused before the old container is taken away. --volume-target "" puts every volume back where the new definition mounts it.

```shell
dokku rabbitmq:upgrade lollipop --volume-target ""
```

A service keeps its memory limit unless --memory is passed, and --memory 0 removes it.

```shell
dokku rabbitmq:upgrade lollipop --memory 512
```

### Service Automation

Service scripting can be executed using the following commands:

### list all RabbitMQ service links for a given app

```shell
# usage
dokku rabbitmq:app-links [<app>]
```

List all rabbitmq services that are linked to the `playground` app.

```shell
dokku rabbitmq:app-links playground
```

### check if the RabbitMQ service exists

```shell
# usage
dokku rabbitmq:exists <service>
```

Here we check if the lollipop rabbitmq service exists.

```shell
dokku rabbitmq:exists lollipop
```

### check if the RabbitMQ service is linked to an app

```shell
# usage
dokku rabbitmq:linked <service> [<app>]
```

Here we check if the lollipop rabbitmq service is linked to the `playground` app.

```shell
dokku rabbitmq:linked lollipop playground
```

### list all apps linked to the RabbitMQ service

```shell
# usage
dokku rabbitmq:links <service>
```

List all apps linked to the `lollipop` rabbitmq service.

```shell
dokku rabbitmq:links lollipop
```

Renaming an app moves its link onto the new name, and cloning an app links the clone as well as the original.

### Data Management

The underlying service data can be imported and exported with the following commands:

### delete all data in the RabbitMQ service, keeping the service and its links

```shell
# usage
dokku rabbitmq:reset <service> [-f|--force] [--database <database>]
```

flags:

- `--database <string>`: the database in the service to reset, in place of the one named for the service
- `-f|--force`: reset the service without asking for its name first

Delete all data in the service, leaving it as empty as a newly created one. The service, its credentials, and the apps it is linked to are kept, so linked apps do not need to be relinked. Connections the apps hold open may be closed.

```shell
dokku rabbitmq:reset lollipop
```

The service name is asked for before anything is deleted, unless --force is given:

```shell
dokku rabbitmq:reset lollipop --force
```

Only the database named for the service is reset unless another is named with --database, which resets a database made with create-database and leaves every other alone:

```shell
dokku rabbitmq:reset lollipop --database paintshop
```

### Databases and Users

A service can hold databases and users beside its own, made with the following commands. Every user made in a service can use every database in it. See [sharing a single container](#sharing-a-single-container-between-several-apps) for how to use them to run more than one app on a service.

### create a database in the RabbitMQ service

```shell
# usage
dokku rabbitmq:create-database <service> <database>
```

Create a database named `paintshop` in the running `lollipop` service, beside the one it was created with:

```shell
dokku rabbitmq:create-database lollipop paintshop
```

Every user the service holds is given access to it. A database name may only contain lowercase letters, digits and `_`, start with a letter or `_`, and be at most 32 characters long. Link an app to it with the `--database` flag:

```shell
dokku rabbitmq:link lollipop playground --database paintshop
```

### destroy a database created in the RabbitMQ service

```shell
# usage
dokku rabbitmq:destroy-database <service> <database> [-f|--force]
```

flags:

- `-f|--force`: destroy it without asking for confirmation

Destroy the `paintshop` database made in the running `lollipop` service, along with all of its data:

```shell
dokku rabbitmq:destroy-database lollipop paintshop
```

The database name is asked for before anything is deleted, unless --force is given. A database an app is still linked to is refused, and the one the service was created with is only removed with the service.

```shell
dokku rabbitmq:destroy-database lollipop paintshop --force
```

### create a user in the RabbitMQ service

```shell
# usage
dokku rabbitmq:create-user <service> <user> [<password>]
```

Create a user named `painter` in the running `lollipop` service, with a generated password:

```shell
dokku rabbitmq:create-user lollipop painter
```

The user is given access to every database the service holds, and to every database made in it later. A password of your own may be given instead. It may only contain letters, digits, `.`, `_`, `~` and `-`.

```shell
dokku rabbitmq:create-user lollipop painter SOME_PASSWORD
```

A user name may only contain lowercase letters, digits and `_`, start with a letter or `_`, and be at most 32 characters long. Link an app as the user with the `--user` flag, which hands it the password in its url:

```shell
dokku rabbitmq:link lollipop playground --user painter
```

### destroy a user created in the RabbitMQ service

```shell
# usage
dokku rabbitmq:destroy-user <service> <user> [-f|--force]
```

flags:

- `-f|--force`: destroy it without asking for confirmation

Destroy the `painter` user made in the running `lollipop` service:

```shell
dokku rabbitmq:destroy-user lollipop painter
```

The user name is asked for before it is destroyed, unless --force is given. A user an app is still linked as is refused, and the one the service was created with is only removed with the service.

```shell
dokku rabbitmq:destroy-user lollipop painter --force
```

### change the password of a user created in the RabbitMQ service

```shell
# usage
dokku rabbitmq:set-user-password <service> <user> [<password>] [-n|--no-restart]
```

flags:

- `-n|--no-restart`: whether to skip restarting the apps linked as the user

Give the `painter` user made in the running `lollipop` service a generated password:

```shell
dokku rabbitmq:set-user-password lollipop painter
```

Or a password of your own:

```shell
dokku rabbitmq:set-user-password lollipop painter SOME_PASSWORD
```

Every app linked as the user is given the new url and restarted, unless --no-restart is given, and the apps linked as any other user are left alone.

```shell
dokku rabbitmq:set-user-password lollipop painter --no-restart
```

The password of the user the service was created with is changed with set instead:

```shell
dokku rabbitmq:set lollipop password SOME_PASSWORD
```

### Custom Commands

This datastore adds the following commands of its own:

### print the certificate the RabbitMQ service encrypts connections with

```shell
# usage
dokku rabbitmq:certificate <service>
```

Print the certificate the RabbitMQ service encrypts connections with:

> NOTE: the service must be running

```shell
dokku rabbitmq:certificate lollipop
```

Save it to verify the server from a client off the host:

```shell
dokku rabbitmq:certificate lollipop > server.crt
```

### Sharing a single container between several apps

Each service is a single container. Rather than running a container for every app, several apps can be linked to one service, each with a database and user of its own:

```shell
# playground, with a database and user of its own
dokku rabbitmq:create-database lollipop paintshop
dokku rabbitmq:create-user lollipop painter
dokku rabbitmq:link lollipop playground --database paintshop --user painter

# workshop, with a database and user of its own
dokku rabbitmq:create-database lollipop gallery
dokku rabbitmq:create-user lollipop curator
dokku rabbitmq:link lollipop workshop --database gallery --user curator
```

Each app is then given a url of its own:

```
# playground
RABBITMQ_URL=amqp://painter:SOME_PASSWORD@dokku-rabbitmq-lollipop:5672/paintshop
# workshop
RABBITMQ_URL=amqp://curator:SOME_PASSWORD@dokku-rabbitmq-lollipop:5672/gallery
```

This keeps apps out of each other's way, but does not secure them from each other, since every user can use every database in the service.

The apps also share the container itself: its version, its memory, and every `rabbitmq:stop`, `rabbitmq:restart` and `rabbitmq:upgrade`. Pass `--database` to `rabbitmq:reset` to empty the database of one app.

### Service properties

Every setting a service has after it is created, other than its image, its mounts, its labels and its backup schedule, each of which has a command of its own, is changed with `dokku rabbitmq:set lollipop <key> <value>`, and cleared by giving no value. `dokku rabbitmq:info lollipop` reports each of them, with a credential reported as a fingerprint rather than its value. A setting the container is made with only reaches it once the container is built again, and `set` warns when that is the case: `dokku rabbitmq:restart` keeps the container the service has, so use `dokku rabbitmq:stop` and then `dokku rabbitmq:start`. Passing `--allow-restart` to `set` does that, or the `reexpose` an expose setting takes, whenever the value changed, and leaves the service alone when it did not.

| Property | Description | Takes effect |
| --- | --- | --- |
| `initial-network` | the network the service container is attached to when it is made | after `rabbitmq:stop` and `rabbitmq:start` |
| `post-create-network` | a comma-separated list of networks the container is attached to once it is made | after `rabbitmq:stop` and `rabbitmq:start` |
| `post-start-network` | a comma-separated list of networks the container is attached to once it is started | after `rabbitmq:stop` and `rabbitmq:start` |
| `log-driver` | the docker logging driver the container is run with | after `rabbitmq:stop` and `rabbitmq:start` |
| `log-opt` | a comma-separated list of docker log options the container is run with | after `rabbitmq:stop` and `rabbitmq:start` |
| `restart-policy` | the docker restart policy the container is run with | after `rabbitmq:stop` and `rabbitmq:start` |
| `wait-timeout` | the seconds the service is waited on to become ready | immediately |
| `port-bind-address` | the address exposed ports without one of their own are published on | after `rabbitmq:reexpose` |
| `port-source-range` | the only IP address or CIDR the exposed ports accept clients from | after `rabbitmq:reexpose` |
| `expose-host` | the host the exposed dsn names | immediately |
| `expose-mode` | `direct` to publish the exposed ports on the service container rather than through an ambassador | after `rabbitmq:reexpose` |
| `volume-targets` | the container paths the definition's volumes are mounted at in place of its own | after `rabbitmq:stop` and `rabbitmq:start` |
| `config-options` | extra arguments for the process the service container runs | after `rabbitmq:stop` and `rabbitmq:start` |
| `custom-env` | semicolon-delimited environment variables the container is run with | after `rabbitmq:stop` and `rabbitmq:start` |
| `memory` | the container memory limit in megabytes, `0` for no limit | after `rabbitmq:stop` and `rabbitmq:start` |
| `shm-size` | the shared memory size of the container, such as `64m` | after `rabbitmq:stop` and `rabbitmq:start` |
| `password` | the password the service and its linked apps use, changed in the datastore and in the url every linked app holds | immediately |

The `password` key is changed in the datastore as well as on disk, and every linked app is given the new url and restarted, unless `--no-restart` is passed. The datastore is told the new password while it runs, so the service has to be running. A password cannot be cleared, may only hold letters, digits, `.`, `_`, `~` and `-`, and is never printed back: `info` reports a fingerprint of it.

### Limiting where and to whom a service is exposed

An exposed service's ports are published on every interface unless they are given an address of their own. To publish them on one address instead, set the service's `port-bind-address` property with `dokku rabbitmq:set`, and to accept connections only from clients in one IP address or CIDR, set its `port-source-range` property. Either reaches a running service with `dokku rabbitmq:reexpose`, which leaves the service running when its ports are published through an ambassador.

Only one source range can be given. The range is checked against the address a connection reaches the service from, which for a connection to the exposed port on the loopback interface, or an IPv6 connection to a service network without IPv6, is the docker network's gateway rather than the client, so with a range that leaves the gateway out, connecting to `127.0.0.1` from the dokku host itself is refused.

### Exposing a service without an ambassador

An exposed service's ports are published by an ambassador, a container that relays every connection on to the service. The ambassador can be replaced without touching the service and can hold clients to a `port-source-range`, but relaying adds latency to every request.

To publish the ports on the service container itself instead, set the service's `expose-mode` property to `direct` with `dokku rabbitmq:set`. Docker has no way of changing the ports a container publishes, so the container is made again whenever what it publishes changes: when the service is exposed or unexposed, when its `port-bind-address` changes, and when it moves between expose modes. For a running service, `dokku rabbitmq:expose`, `dokku rabbitmq:unexpose` and `dokku rabbitmq:reexpose` ask before stopping and starting it, and change nothing if the answer is no. Pass `--force` to stop and start it without being asked. A change also reaches the service the next time it is restarted, or stopped and started.

A `port-source-range` cannot be enforced on a port the service container publishes itself, so it cannot be set on a service exposed directly, and a service with one cannot be exposed directly.

### Choosing the ambassador image

The ambassador is made from `dokku/ambassador:0.8.4` unless another image is named. Pass `--ambassador-image` to `expose`, `reexpose`, `start`, `restart`, `upgrade` or `set` to name one for that command, or set the `ambassador-image` global property with `dokku rabbitmq:set --global ambassador-image dokku/ambassador:0.8.4` to name one for every service. The flag wins over the global property.

The image has to name a tag or a digest. A different image reaches an exposed service on its next start, restart, upgrade or `dokku rabbitmq:reexpose`, which replace an ambassador made from another image. `dokku/ambassador:0.8.4` or newer is needed for a udp port.

### Connecting to an exposed service from outside the host

`dokku rabbitmq:info lollipop --exposed-dsn` prints the dsn a client off the dokku host connects with. It is the dsn a linked app is handed, with the exposed ports in place of the container's and a public host in place of the service container's name, so it carries the same credentials. The host is the service's `expose-host` property, set with `dokku rabbitmq:set`, or the first global domain when it has none. The `port-bind-address`, or an address given with a port, is never used as the host, since it is where the port is bound rather than where a client elsewhere reaches it. The dsn is empty until the service is exposed and there is a host to name.

### Waiting for a service to become ready

A service is waited on until it answers on its port after it is created, cloned, started, restarted, upgraded or exposed. If it takes longer than that to start - on a slow host, or with an image that does more on its first boot - the command fails with `ERROR: unable to connect`.

To wait longer for every rabbitmq service on the host, set the `wait-timeout` global property to a number of seconds with `dokku rabbitmq:set --global wait-timeout 120`. To wait longer for a single service, set its `wait-timeout` property with `dokku rabbitmq:set` or pass `--wait-timeout` to `create`, `clone` or `upgrade`. The service's own setting is used first, then the global property, then the datastore's default.

### Moving where a service's volumes are mounted

Each volume a service mounts is named by the directory it lives in under the service's own directory, and is mounted where the datastore's definition says. To mount one somewhere else in the container, for an image that keeps its data at another path, set the service's `volume-targets` property with `dokku rabbitmq:set`, or pass `--volume-target` to `create`, `clone` or `upgrade`. Each is written as `<volume>=<container-path>`, several separated by spaces, and `dokku rabbitmq:info lollipop --volume-targets` shows the ones a service moved.

| Definition | Volume | Mounted at |
| --- | --- | --- |
| rabbitmq | config/rabbitmq.conf | `/etc/rabbitmq/rabbitmq.conf` |
| rabbitmq | data | `/var/lib/rabbitmq` |
| rabbitmq | certs | `/certs` |
| rabbitmq | config/tls.conf | `/etc/rabbitmq/conf.d/20-dokku-tls.conf` |

Moving a volume changes where it is mounted, not where the image reads and writes. The datastore's own commands and the paths it is started with follow the volume, but an image that keeps writing to its own path writes into the container rather than into the volume, and what it writes is lost when the container is rebuilt, so only move a volume to where the image expects its data. The data stays in the same directory on the host, and a move reaches the container the next time one is built, so use `dokku rabbitmq:stop` and then `dokku rabbitmq:start` on a running service. An upgrade onto a definition that does not mount a volume the service moved is refused until the move is cleared or replaced.

### Encrypting connections with TLS

Every RabbitMQ service is created with a self-signed certificate, and serves amqps on port 5671 and the management interface over https on port 15671. The plain listeners on ports 5672 and 15672 are kept beside them, so a linked app keeps the dsn it was given, and a client asks for an encrypted connection by connecting to the tls port. The certificate and its key are kept in `/var/lib/dokku/services/rabbitmq/lollipop/certs`, and are kept when the service is rebuilt or upgraded. To check that the client is talking to this service, save its certificate and have the client verify the server with it. The certificate names no host, so the client verifies it against the certificate rather than against the hostname it connects to:

```shell
dokku rabbitmq:certificate lollipop > server.crt
```

```
amqps://lollipop:PASSWORD@rabbitmq.example.com:5671/lollipop
```

A service created before tls was served has its certificate made the next time its container is. The container is kept by a restart, so stop and start the service instead:

```shell
dokku rabbitmq:stop lollipop
dokku rabbitmq:start lollipop
```

A service exposed before then keeps the ports it was exposed on, and its tls ports are left unexposed. To expose them as well, unexpose the service and expose it again:

```shell
dokku rabbitmq:unexpose lollipop
dokku rabbitmq:expose lollipop
```

To use a certificate of your own, write it and its key over the ones the service was created with as root, and restart the service. Writing over the files rather than replacing them keeps the owner and mode the server needs to read its key:

```
sudo sh -c 'cat server.crt > /var/lib/dokku/services/rabbitmq/lollipop/certs/server.crt'
sudo sh -c 'cat server.key > /var/lib/dokku/services/rabbitmq/lollipop/certs/server.key'
```

```shell
dokku rabbitmq:restart lollipop
```

The settings that turn tls on are kept in `/var/lib/dokku/services/rabbitmq/lollipop/config/tls.conf`, which is created once and is not rewritten.

### Disabling `docker image pull` calls

If you wish to disable the `docker image pull` calls that the plugin triggers, you may set the `disable-pull` global property to `true` with `dokku rabbitmq:set --global disable-pull true`. Once disabled, you will need to pull the service image you wish to deploy as shown in the `stderr` output.

Please ensure the proper images are in place when `docker image pull` is disabled.
