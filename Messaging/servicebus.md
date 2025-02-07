# Azure Service Bus
Azure Service Bus is a fully managed enterprise message broker with message queues and publish-subscribe topics. It is intended for enterprise applications that require features like transactions, ordering, duplicate detection, and instantaneous consistency. Service Bus is suitable for high-value messages that cannot be lost or duplicated, such as order processing and financial transactions.

## Assumptions
* The simplest getting started experience is to add 1 Service Bus and add a queue. The user can provide a name.
* keyless access is prioritized the only supported authentication type even though we have the code for connection string.

## Adding Azure Service Bus

1. Run `azd add`
2. When prompted to select a resource type, choose "Messaging".
3. When asked which type of messaging service, choose "Service Bus".
4.Enter a queue name when prompted. The name should follow these guidelines:
    * It must be a valid queue name.

For more details and examples, refer to [the PR](https://github.com/Azure/azure-dev/pull/4743).

## Binding variables

## azd show