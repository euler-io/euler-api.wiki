Providing a Custom Config File
------------------------------

Euler HTTP API uses [lightbend's config](https://github.com/lightbend/config) as configuration library. You can change the reference configuration by providing a [different config source](https://github.com/lightbend/config#using-the-library) as in the example below:
```
java -jar euler-api.jar -Dconfig.file=/path/to/your-source.conf"
```

You can easily check the reference configuration at this [file](https://github.com/euler-io/euler-api/blob/master/http-api/src/main/resources/reference.conf).

For the opendistro implementation configuration you can check this [[page|Opendistro-Configuration]].

Interface and Port
------------------
```
euler: {
	http-api: {
		host: my-host
		port: 8081
	}
}

```

CORS Allowed Origins
--------------------
```
euler: {
	http-api: {
		cors-allowed-origins: [ "http://my-host:8000", "https://my-host:8443" ]
	}
}
```

Security
--------
Euler API uses JWT tokens as authentication mechanism. You can configure a shared token or, if not provided, it will generate a random one each new execution.
```
euler: {
	security: {
		secret=<base-64-secret> # minimum 512 bits or 64 bytes in length
		# or
		# secret-file=/path/to/secret
		token-max-age=1 hour
	}
}
```