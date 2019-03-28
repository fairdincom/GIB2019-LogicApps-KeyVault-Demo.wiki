## Prerequisites ##

* [Azure Subscription (Dev Essentials or existing subscription)](https://visualstudio.com)
* [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest)
* [Visual Studio Code](https://code.visualstudio.com/)
* Visual Studio Code Extensions:
  * [Azure Tools](https://marketplace.visualstudio.com/items?itemName=ms-vscode.vscode-node-azure-pack)
  * [Azure Logic Apps](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-logicapps)


## Create Custom Connector via Azure Portal ##

1. Create a custom connector instance from Azure Portal. Note the name of custom connector instance for future use.

    ![](images/step04-01.png)

1. The custom connector has been created. Open the custom connector and configure it.

    ![](images/step04-02.png)

1. Set the API endpoint to `REST` and import mode to `OpenAPI URL` and enter the URL of the `swagger.json` file noted before.

    ![](images/step04-03.png)

1. Alternatively, import the `swagger.json` file downloaded before.

    ![](images/step04-04.png)

1. Update general information, if necessary.

    ![](images/step04-05.png)

1. Leave the `2. Security` and `3. Definition` tabs as default. Click the `Update connector` button on the right-up corner to finalise configuration.

    ![](images/step04-06.png)

1. Custom connector has been created and configured.


## Create Custom Connector via ARM Template ##

Alternatively, the custom connector can be created through ARM template.

1. Run the following command:

    ```
    git checkout step-04-done
    ```

1. Login to Azure through Azure CLI, if not done yet.

    ```
    az login
    az account set --subscription [subscription_name]
    ```

1. Run the command to deploy custom connector.

    ```
    az group deployment create \
        -n logapp \
        -g gib2019 \
        --template-file Connector.json \
        --parameters @Connector.parameters.json \
        --parameters customApiName=[custom_connector_name] \
        --parameters customApiFunctionAppName=[function_app_name]
    ```
