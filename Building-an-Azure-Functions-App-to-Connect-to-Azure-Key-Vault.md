## Prerequisites ##

* [Azure Subscription (Dev Essentials or existing subscription)](https://visualstudio.com)
* [.NET Core 2.1 SDK](https://dotnet.microsoft.com/download/dotnet-core/2.1)
* [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest)
* [Azure Functions CLI](https://github.com/Azure/azure-functions-core-tools)
* [Visual Studio Code](https://code.visualstudio.com/)
* Visual Studio Code Extensions:
  * [C#](https://marketplace.visualstudio.com/items?itemName=ms-vscode.csharp)
  * [Azure Tools](https://marketplace.visualstudio.com/items?itemName=ms-vscode.vscode-node-azure-pack)


## Create Azure Functions App ##

### Checkout Bootstrap Code ###

In order to start from the baseline, run the following command.

```
git checkout step-02
cd KeyVault.FunctionApp
```

A bootstrap HTTP trigger has been created.


### Restore NuGet Packages ###

Run the following command to add NuGet packages.

```
dotnet add . package Microsoft.Azure.KeyVault -v 3.0.2
dotnet add . package Microsoft.Azure.Services.AppAuthentication -v 1.0.3
```

NuGet packages for Azure Key Vault have been added.


### Update `local.settings.json` ###

Open `local.settings.json` and update it like:

```json
{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "UseDevelopmentStorage=true",
    "FUNCTIONS_WORKER_RUNTIME": "dotnet",

    "KeyVaultName": "gib2019kv"
  }
}
```


### Update Function Codes ###

1. Open the `SecretsHttpTrigger.cs` file
1. Replace all the namespace declarations at the top of the file with this:

    ```csharp
    using System;
    using System.IO;
    using System.Net;
    using System.Threading.Tasks;

    using Microsoft.AspNetCore.Http;
    using Microsoft.AspNetCore.Mvc;
    using Microsoft.Azure.KeyVault;
    using Microsoft.Azure.KeyVault.Models;
    using Microsoft.Azure.Services.AppAuthentication;
    using Microsoft.Azure.WebJobs;
    using Microsoft.Azure.WebJobs.Extensions.Http;
    using Microsoft.Extensions.Logging;

    using Newtonsoft.Json;
    ```

1. Within the namespace block &ndash; `namespace KeyVault.FunctionApp`, add the following class block.

    ```csharp
    public static class SecretsHttpTrigger
    {
    }
    ```

1. Within the class block, add the following fields.

    ```csharp
    private static string keyVaultBaseUrl = GetKeyVaultBaseUrl();
    private static IKeyVaultClient kv = GetKeyVaultClient();
    ```

1. Add two private methods called above.

    ```csharp
    private static string GetKeyVaultBaseUrl()
    {
        var name = Environment.GetEnvironmentVariable("KeyVaultName");

        return $"https://{name}.vault.azure.net/";
    }

    private static IKeyVaultClient GetKeyVaultClient()
    {
        var azureServiceTokenProvider = new AzureServiceTokenProvider();
        var kv = new KeyVaultClient(new KeyVaultClient.AuthenticationCallback(azureServiceTokenProvider.KeyVaultTokenCallback));

        return kv;
    }
    ```

1. Add two Function endpoints.

    ```csharp
    [FunctionName(nameof(GetSecrets))]
    public static async Task<IActionResult> GetSecrets(
        [HttpTrigger(AuthorizationLevel.Function, "get", Route = "secrets")] HttpRequest req,
        ILogger log)
    {
        IActionResult result;
        try
        {
            var value = await kv.GetSecretsAsync(keyVaultBaseUrl)
                                .ConfigureAwait(false);

            result = new OkObjectResult(value);
        }
        catch (KeyVaultErrorException ex)
        {
            var statusCode = (int)ex.Response.StatusCode;
            var value = new { StatusCode = statusCode, Message = ex.Body?.Error?.Message };
            result = new ObjectResult(value) { StatusCode = statusCode };
        }
        catch (Exception ex)
        {
            var statusCode = (int)HttpStatusCode.InternalServerError;
            var value = new { StatusCode = statusCode, Message = ex.Message };
            result = new ObjectResult(value) { StatusCode = statusCode };
        }
        return result;
    }

    [FunctionName(nameof(GetSecret))]
    public static async Task<IActionResult> GetSecret(
        [HttpTrigger(AuthorizationLevel.Function, "get", Route = "secrets/{name}")] HttpRequest req,
        string name,
        ILogger log)
    {
        IActionResult result;
        try
        {
            var value = await kv.GetSecretAsync(keyVaultBaseUrl, name)
                                .ConfigureAwait(false);

            result = new OkObjectResult(value);
        }
        catch (KeyVaultErrorException ex)
        {
            var statusCode = (int)ex.Response.StatusCode;
            var value = new { StatusCode = statusCode, Message = ex.Body?.Error?.Message };

            result = new ObjectResult(value) { StatusCode = statusCode };
        }
        catch (Exception ex)
        {
            var statusCode = (int)HttpStatusCode.InternalServerError;
            var value = new { StatusCode = statusCode, Message = ex.Message };

            result = new ObjectResult(value) { StatusCode = statusCode };
        }
        return result;
    }
    ```

### Run Function App Locally ###

Run the following command to build the Function app.

```
dotnet build . -c Debug
```

Run the following commands to run the Function app locally.

```
az login
func host start
```

Once the Function app starts running, use Postman or something similar to test those two URLs:

```
http://localhost:7071/api/secrets
http://localhost:7071/api/secrets/gib2019
```
