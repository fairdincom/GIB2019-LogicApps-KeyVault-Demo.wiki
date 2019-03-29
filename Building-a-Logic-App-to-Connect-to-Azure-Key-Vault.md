## Prerequisites ##

* [Azure Subscription (Dev Essentials or existing subscription)](https://visualstudio.com)
* [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest)
* [Visual Studio Code](https://code.visualstudio.com/)
* Visual Studio Code Extensions:
  * [Azure Tools](https://marketplace.visualstudio.com/items?itemName=ms-vscode.vscode-node-azure-pack)
  * [Azure Logic Apps](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-logicapps)


## Create Resource Group ##

Create a Resource Group from Azure Portal. Note the name of Resource Group for future use.

![](images/step01-01.png)


## Create Azure Key Vault Instance ##

Create an Azure Key Vault instance from Azure Portal. Note the name of Azure Key Vault instance for future use.

![](images/step01-02.png)

Once it's created, add a secret like:

* Name: `gib2019`
* Value: `Global Integration Bootcamp 2019`
* Content type: `text/plain`

![](images/step01-03.png)

![](images/step01-04.png)


## Create Logic App Instance with Managed Identity ##

Create a Logic App instance from Azure Portal.

![](images/step01-05.png)

Once it's created, activate Managed Identity.

![](images/step01-06.png)


## Update Azure Key Vault for Logic App ##

Add the Logic App instance to the access policy of the Azure Key Vault instance.

![](images/step01-07.png)

![](images/step01-08.png)


## Update Logic App to Access to Azure Key Vault ##

1. Add HTTP trigger with:

    * Method: `POST`

    ![](images/step01-09.png)

1. Add HTTP action with:

    * Method: `GET`
    * URI: `https://[keyvault_name].vault.azure.net/secrets/@{triggerBody()?.name}`
    * Queries:
        * `api-version`: `2016-10-01`
    * Authentication: `ManagedIdentity`
    * Audience: `https://vault.azure.net`

    ![](images/step01-10.png)

1. Add Response action with:

    * Status Code: `@outputs('HTTP')['statusCode']`
    * Body: `@body('HTTP')`

    ![](images/step01-11.png)

1. Note the endpoint URL after saving the workflow for future use.


## ARM Template Deployment for Logic App ##

1. Alternatively, run the commands into the bash console in the following order:

    ```
    git clone https://github.com/fairdincom/GIB2019-LogicApps-KeyVault-Demo.git
    cd GIB2019-LogicApps-KeyVault-Demo
    git checkout step-01-done
    ```

1. Login to Azure throubh Azure CLI, if not done yet.

    ```
    az login
    az account set --subscription [subscription_name]
    ```

1. Run the command to deploy Logic App.

    ```
    az group deployment create \
        -n logapp \
        -g gib2019 \
        --template-file LogApp.json \
        --parameters @LogApp.parameters.json \
        --parameters logicAppName=[logicapp_name] \
        --parameters keyVaultName=[keyvault_name]
    ```
