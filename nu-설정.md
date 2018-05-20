http://<IP>:<port>/CSE-ID/CSE-Name/AE-ID

Identifier compliant with a oneM2M supported protocol binding such as HTTP and MQTT.
For example, MQTT defines URI format to be used in the attribute pointOfAccess as
mqtt://<authority> or mqtts://<authority> (when TLS is applied). Note that oneM2M MQTT
binding protocol specification still has no definition on the structure of the notification URL.
Mobius implements the notification URL in MQTT in this way mqtt://<MQTT-broker-
IP>:<port>/<AE-ID-of-TAGET-DEVICE> e.g. the notificationURL attribute with field value
look like "nu":["mqtt://iot.ocean.org/mbroker/S0.2.481.1.20160326004729784"]
where the MQTT port is omitted because MQTT default port (1883) is implicitly used. In
case if non-default MQTT port (1883) is used, the port has to be explicitly specified.