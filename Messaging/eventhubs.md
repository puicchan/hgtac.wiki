# Event Hubs

Azure Event Hubs is a big data streaming platform and event ingestion service. It is designed to handle large volumes of events and telemetry data, making it ideal for scenarios where you need to process millions of events per second. Event Hubs is optimized for low latency and high throughput, and it supports real-time data processing and analytics.

## Assumptions
* The simplest getting started experience is to add 1 event hub. The user can provide a name.
* keyless access is prioritized the only supported authentication type even though we have the code for connection string.

## Adding Event Hubs

1. run `azd add`
2. When prompted to select a resource type, choose "Messaging".
3. When asked which type of messaging service, choose "Event Hubs".
4. Enter an event hub name when prompted. The name should follow these guidelines:
    * It must be a valid event hub name.

For more details and examples, refer to [the PR](https://github.com/Azure/azure-dev/pull/4743).

## Binding variables

## azd show