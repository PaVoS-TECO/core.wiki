PaVoS has many options that may be configured to fit your deployment scenario. These options are listed here.

## Bridge
Configurable in jmkb.properties file:
* FROST-Server address & port
* Kafka Broker address & port
* Schema Registry address & port
* Format of messages to Kafka (JSON or Avro)

## Core
Configurable via environment variables: (note that "type" defines the required scope of the parameter, but environment variables are always of type String (i.e. conversion will take place internally))

service   | variable                      | type    | default                  | description
--------- | ----------------------------- | ------- | ------------------------ | -----------
Graphite  | PAVOS_GRAPHITE_FROM_BEGINNING | boolean | "false"                  | whether a start from the beginning is required
Graphite  | PAVOS_GRAPHITE_HOST_NAME      | String  | "pavos.oliver.pw"        | host-name of Graphite
Graphite  | PAVOS_GRAPHITE_PORT           | int     | "2004"                   | port of the Graphite-connection
Memcached | PAVOS_MEMCACHED_LOCATION      | String  | "pavos.oliver.pw"        | host-name of Memcached
Memcached | PAVOS_MEMCACHED_PORT          | int     | "11211"                  | port of Memcached
Grid      | PAVOS_DEFAULT_GRID_NAME       | String  | "recursiveRectangleGrid" |