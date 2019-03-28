## Prerequisites ##

* [Azure Subscription (Dev Essentials or existing subscription)](https://visualstudio.com)
* [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest)
* [Visual Studio Code](https://code.visualstudio.com/)
* Visual Studio Code Extensions:
  * [Azure Tools](https://marketplace.visualstudio.com/items?itemName=ms-vscode.vscode-node-azure-pack)
  * [Azure Logic Apps](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-logicapps)


## Create Logic App Instance ##

1. Create a Logic App instance from Azure Portal.

    ![](images/step05-01.png)

1. Add HTTP trigger with:

    * Method: `POST`

    ![](images/step05-02.png)

1. Search `cuscon` and add the action, `get the list of secrets`, which comes from our custom connector.

    ![](images/step05-03.png)

1. Give the API connection name and API key. As there is no API key required in this workshop, enter anything.

    ![](images/step05-04.png)

1. Add another custom action, `get the secret`, which comes from our custom connector, and give the secret name of `gib2019`, which is the secret name of Key Vault.

    ![](images/step05-05.png)

1. Save the Logic App workflow, run it and see the result from the portal.

    ![](images/step05-06.png)


## Create API Connector via ARM Template ##

Alternatively, the API connector can be created through ARM template.

1. Run the following command:

    ```
    git checkout step-05-done
    ```

1. Login to Azure through Azure CLI, if not done yet.

    ```
    az login
    az account set --subscription [subscription_name]
    ```

1. Run the command to deploy API connector.

    ```
    az group deployment create \
        -n logapp \
        -g gib2019 \
        --template-file ApiConnection.json \
        --parameters @ApiConnection.parameters.json \
        --parameters customApiName=[custom_connector_name] \
        --parameters apiConnName=[api_connection_name]
    ```


## Create Logic App via ARM Template ##

1. Run the following command to deploy Logic App.

    ```
    az group deployment create \
        -n logapp \
        -g gib2019 \
        --template-file LogApp.json \
        --parameters @LogApp.parameters.json \
        --parameters logicAppName=[logicapp_name] \
        --parameters keyVaultApiConnectionName=[api_connection_name] \
        --parameters keyVaultSecretName=gib2019
    ```
