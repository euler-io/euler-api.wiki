This section describes the configurations for the Euler HTTP API implementation that uses [opendistro](https://opendistro.github.io/for-elasticsearch/) as a persistence backend. The common configurations are described [[here|Configuration]].
You can easily check the reference configuration for the opendistro implementation at this [file](https://github.com/euler-io/euler-api/blob/master/opendistro-impl/src/main/resources/reference.conf).

Opendistro (Elasticsearch) Connection
-------------------------------------
```
euler: {
	http-api: {
		elasticsearch: {
			username = "my-username"
			password = "my-password"
			hosts = [ "http://my-opendistro:9200" ]
			ssl = {
				#certificate-authorities = "/path/to/config/root-ca.pem"
			}
		}
	}
}

```
