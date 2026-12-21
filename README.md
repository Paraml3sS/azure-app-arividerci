# Azure for .NET developers: course demos

Small .NET 7 projects written while working through the Udemy course "Microsoft Azure for .NET Developers". Each project exercises one Azure service.

| Project | What it shows |
| --- | --- |
| `azure-app-arividerci` | ASP.NET Core app deployed to Azure App Service with GitHub Actions, deployment slots and Application Insights |
| `MVC.StorageAccount.Demo` | Attendee registration that stores records in Table Storage and files in Blob Storage |
| `Blazor.AzureCosmosDb.Demo` | Blazor Server page that reads and upserts documents in Cosmos DB |
| `Console.ServiceBusSender.Demo`, `Console.ServiceBusReceiver.Demo` | Sending a batch of messages to a Service Bus queue and processing them |
| `azure-course-functions` | Azure Functions: timer and HTTP triggers, and a durable function |

## Configuration

No connection strings are stored in this repository. Supply your own before running a project:

| Project | Setting | How to set it |
| --- | --- | --- |
| Service Bus sender and receiver | `SERVICEBUS_CONNECTION_STRING` | Environment variable |
| `MVC.StorageAccount.Demo` | `StorageConnectionString` | Environment variable |
| `Blazor.AzureCosmosDb.Demo` | `CosmosDbConnectionString` | Environment variable |
| `azure-app-arividerci` | `APPLICATIONINSIGHTS_CONNECTION_STRING` | Environment variable or App Service setting |

The ASP.NET Core projects also read these values from user secrets after `dotnet user-secrets init`.

The queue name, database name and container name are constants in the code and match the resources created during the course.
