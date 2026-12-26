# Executable architecture with Specmatic and Arazzo

This demo runs the PlaceOrder workflow before any service implementation exists. The OpenAPI, AsyncAPI, Protobuf, and GraphQL SDL files define the API executable contracts. [PlaceOrder.arazzo.yaml](specifications/PlaceOrder.arazzo.yaml) connects them into an executable workflow and defines how data moves between steps, what counts as success, and when the workflow ends.

Specmatic Enterprise starts all the API mocks with a single command. A second command runs the workflow tests against those mocks using the same Arazzo spec. This closed loop lets you check that the contracts and workflow fit together before writing service code.

## Run the demo

You’ll need the Specmatic Enterprise CLI and an active license. Run each command from the `specifications/` directory. The commands pin `protoc` to 3.21.8 for Apple Silicon compatibility.

### Terminal 1 — Start the mocks

```sh
cd specifications
PROTOC_VERSION=3.21.8 specmatic-enterprise mock PlaceOrder.arazzo.yaml
```

Wait for the mocks to finish starting and leave this terminal running.

### Terminal 2 — Run the workflow tests

```sh
cd specifications
PROTOC_VERSION=3.21.8 specmatic-enterprise test PlaceOrder.arazzo.yaml
```

## Scenarios

| Scenario | What the workflow exercises |
| --- | --- |
| Default order flow | Look up the user’s location over gRPC, query products for that location over GraphQL, send an order request over Kafka, and match the reply by request ID. Use the returned order ID to reserve inventory and dispatch the order through the REST APIs. |
| No products available | Look up the user’s location and run the product query. When GraphQL returns an empty list, the `productsIsArrayEmpty` branch ends the workflow successfully before order creation, inventory reservation, or dispatch. |

The test command exits with code `0` and prints this summary:

```text
Tests run: 13, Successes: 8, Failures: 0, WIP: 0, Errors: 5
```

The CLI counts five skipped steps under `Errors`. The HTML workflow report is at `specifications/build/reports/specmatic/arazzo/html/index.html`.
