```
# this is a dropwizard configuration for the server
server: 
    applicationConnectors:
        - type: https
          port: 3010
          keyStorePath: /path/to/your/keystore.jks
          keyStorePassword: 123456
          trustStorePath: /path/to/your/truststore.jks
          trustStorePassword: 123456
    adminConnectors:
        - type: https
          port: 3011
          keyStorePath: /path/to/your/keystore.jks
          keyStorePassword: 123456

# this is a dropwizard configuration for the client used by the server to fetch 
# information from other server resources
# trusting selfsigned certificates might not be a good idea in a productio environment
jerseyClient:
    timeout: 30000ms
    tls:
        trustStorePath: /path/to/your/truststore.jks
        trustStorePassword: 123456
        trustSelfSignedCertificates: true
        verifyHostname: false
          
# id and secret must be the same as configured in the auth-server's config file
relyingPartyId: file-server-id
relyingPartySecret: file-server-secret

#host adress of the auth-server
idProvider: https://localhost:3000

# configuration for the database connection currently, mariaDB and H2 (in memory database) connectors are available
database: 
    type: h2
    printSql: true
    
# the repositories to store uploaded files in. Currently storing files on disk or in s3 buckets is possible
repository:
    type: local
    uploadDirectory: /path/to/your/projectFileUploads
```