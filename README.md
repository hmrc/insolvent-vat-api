insolvent-vat-api
========================
The Insolvent VAT API enables Third Party suppliers to submit scanned copies of VAT Returns of insolvent companies. 

## Requirements 
- Scala 2.13.x
- Java 21
- sbt 1.11.7
- [Service Manager](https://github.com/hmrc/service-manager)
 
## Development Setup
  
Run from the console using: `sbt run` (starts on port 9676 by default)
  
Start the service manager profile: `sm2 --start MTDFB_VAT`

# Running tests
```
sbt test
sbt it/test
```

## Viewing RAML

To view documentation locally ensure the Insolvent VAT API is running, and run api-documentation-frontend:
`./run_local_with_dependencies.sh`

Then go to http://localhost:9680/api-documentation/docs/api/preview and use this port and version:
`http://localhost:9676/api/conf/1.0/application.raml`

## Reporting Issues

You can create a GitHub issue [here](https://github.com/hmrc/insolvent-vat-api/issues)


## API Reference / Documentation 
Available on the [Documentation](https://developer.service.hmrc.gov.uk/api-documentation) (find and link the page for specific api)


# License

This code is open source software licensed under the [Apache 2.0 License]("http://www.apache.org/licenses/LICENSE-2.0.html")
