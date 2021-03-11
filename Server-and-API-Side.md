## HTTP Trigger on Azure Functions :

[Microsoft Official Doc on HTTP Triggers](https://docs.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger?tabs=javascript)

## CRUD CosmosDB operation using Azure Functions : 

[Useful Tutorial on CRUD op](https://dev.to/vidamrr/cosmos-db-crud-operations-using-azure-functions-4d27)

[Best DOC found on Cosmos DB with HTTP Triggers Azure Functions](https://towardsdatascience.com/working-with-azure-cosmos-db-in-your-azure-functions-cc4f0f98a44d)

## How the dependency Injection is done in Azure Function C# :

[Microsoft Doc for .NET Dependency Injection in Azure Function](https://docs.microsoft.com/en-us/azure/azure-functions/functions-dotnet-dependency-injection)

[Another example on Medium](https://medium.com/swlh/clean-architecture-azure-functions-using-cosmos-db-ce7f521aa7b5)

## How to use the Cosmos DB Client in my Azure Functions ?
[Microsoft Doc - CosmosDB SQL API Get Started](https://docs.microsoft.com/en-us/azure/cosmos-db/sql-api-get-started)

[Simple Tutorial](https://dev.to/willvelida/working-with-azure-cosmos-db-in-your-azure-functions-4ppp)

I can also use Binding Triggers :
[Microsoft Doc on Function Triggers Bindings](https://docs.microsoft.com/en-us/azure/azure-functions/functions-triggers-bindings?tabs=csharp)

Or add a Startup.cs file to customize my functions (if the query is too complex to be used with Azure Cosmos DB Binding) :
[Tutorial for the Startup.cs file](https://towardsdatascience.com/working-with-azure-cosmos-db-in-your-azure-functions-cc4f0f98a44d)

Or we can use the DocumentClient object :

[Microsoft Doc on DocumentClient Object](https://docs.microsoft.com/en-us/previous-versions/sandbox/functions-recipes/cosmos-db?tabs=csharp#using-documentclient)

[Very interesting StackOverflow answer](https://stackoverflow.com/questions/63336415/how-to-query-cosmosdb-from-inside-azure-functions-method-instead-of-attribute)

## How to test my Azure Function locally ?
* Launch my Azure Function project locally
* Launch Postman
* Authorize PostMan with the authorization Code Flow >> accept the token retrieved and use it on the next calls