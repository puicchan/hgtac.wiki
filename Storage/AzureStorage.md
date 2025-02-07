# Azure Storage

The Azure Storage platform includes 7 data services. The only data service supported is **Azure Blobs**. Prioritized to support AI hero scenarios.

## Assumptions:
* Only one storage account is supported
* The simplest getting started experience is to add 1 blob storage with 1 container. The user can provide a name and is  expected to push content to this container programatically.
* keyless access is prioritized the only supported authentication type even though we have the code for connection string.

## Adding a Storage Account

To add a storage account to your Azure Developer CLI (azd) project, follow these steps:

1. Run the azd add command: `azd add`
2. Select the Storage Account option: when prompted to select a resource type, choose "Storage account".
3. Provide the required details: you will be asked to provide a blob container name. Enter a valid name following these rules:
    * The name must be 3 characters or more.
    * The name cannot contain consecutive hyphens.
    * The name must be all lowercase.
4. Complete the configuration: follow the prompts to complete the configuration of your storage account.

For more details and examples, refer to [the PR](https://github.com/Azure/azure-dev/pull/4765).

Demo: [azd-add-storage-account](https://microsoft-my.sharepoint.com/:v:/p/jeffreychen/EWNnug-DUGZKhWnUBGB81nwBS5NqwQvRrmO2sr-D-mMMOQ?e=ARtGha)

## Binding variables
AZURE_STORAGE_ACCOUNT_NAME - Storage account name
AZURE_STORAGE_BLOB_ENDPOINT - Storage account blob endpoint

## azd show
`azd show [storage account]` should list the binding variables and a link for how to upload/download blob. Creating a new container is a possible next step but P2.

Possible link to use:
https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-upload-python
https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-download-python

