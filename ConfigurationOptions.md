The service pi-control-coordinator can be configured via the file `/etc/pi-control-coordinator.yaml`. It must only be accessibale to the owner; it it is accessible to other user, the service is not going to start.

The following configuration properties are available:

| Configuration Option       | Default value | Description                                            |
| -------------------------- | ------------- | ------------------------------------------------------ |
| `security.jwt-signing-key` | None          | Base64 encoded key that is used to sign the JWT tokens |
| `security.mqtt.username`   | None          | Username for connecting to MQTT                        |
| `security.mqtt.password`   | None          | Password for connecting to MQTT                        |
