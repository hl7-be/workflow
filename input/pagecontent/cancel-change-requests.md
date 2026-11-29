This page says who may cancel or change a request (ServiceRequest, MedicationRequest, ...) and how the other party asks for a cancellation or a change. It follows COW [Cancelling and Modifying Orders](https://build.fhir.org/ig/HL7/fhir-cow-ig/en/cancelling-and-modifying-requests.html).

Besides the [Coordination Task](https://build.fhir.org/ig/HL7/fhir-cow-ig/en/StructureDefinition-coordination-task.html), which tracks the fulfilment of a request for its whole life, this page uses two Tasks that ask the other party to do something:

| Task | Created by | `focus` | `code` | Asks for |
|---|---|---|---|---|
| [Fulfillment Cancellation Request Task](https://build.fhir.org/ig/HL7/fhir-cow-ig/en/StructureDefinition-cancellation-request-task.html) | Placer | The Coordination Task | `abort` | The fulfiller to stop the fulfilment |
| [Order Change Request Task](https://build.fhir.org/ig/HL7/fhir-cow-ig/en/StructureDefinition-order-status-change-request-task.html) | Fulfiller | The request | `abort`, `suspend`, `resume` or `mark-complete` | The placer to change the status of the request |
{: .grid}

### Who changes the request

A request SHALL only be modified by the party that created it: the placer (the requester or their delegate). A fulfiller never changes the request. It asks the placer, as described [below](#requests-from-the-fulfiller).

A request is changed by replacing it: the placer creates a new request that references the original in `replaces`, and sets the `status` of the original to `revoked`.

### Cancellation by the placer

When the placer cancels a request, it cancels both the authorization and its fulfilment:

* Before any Coordination Task exists, the placer MAY simply set the `status` of the request to `revoked`.
* When a Coordination Task exists, placers SHALL create or update a Coordination Task to indicate cancellation, in addition to updating the `status` of the request. A request SHOULD NOT be revoked while the fulfilment of the request continues.

The placer cancels the fulfilment in one of two ways:

* by setting the `status` of the Coordination Task to `cancelled`, or
* by asking the fulfiller to cancel, with a [Fulfillment Cancellation Request Task](https://build.fhir.org/ig/HL7/fhir-cow-ig/en/StructureDefinition-cancellation-request-task.html) with `code` = `abort`, `status` = `requested` and `focus` = the Coordination Task. The fulfiller accepts or rejects it by setting the `status` of that Task to `accepted` or `rejected`, and MAY update the `status` of the Coordination Task.

FHIR Workflow allows the placer to cancel the Coordination Task directly, also after the fulfiller has begun work. COW leaves it to specification authors to decide whether there is a point past which a Fulfillment Cancellation Request Task should be used. In Belgium, once the Coordination Task is `in-progress`, the placer SHOULD request cancellation with a Fulfillment Cancellation Request Task, and not cancel the Coordination Task directly. A domain IG MAY set a different point for its workflow.

If the placer and the fulfiller update the Coordination Task at nearly the same time, the server rejects the second update with an HTTP status code and an OperationOutcome, so that party knows its update was not applied.

### Requests from the fulfiller

| The fulfiller ... | How |
|---|---|
| asks the placer to cancel, suspend, resume or mark complete the request | An [Order Change Request Task](https://build.fhir.org/ig/HL7/fhir-cow-ig/en/StructureDefinition-order-status-change-request-task.html) with `code` = `abort`, `suspend`, `resume` or `mark-complete`, `status` = `requested` and `focus` = the request. The placer decides, and updates the request. |
| declines to perform | Coordination Task `status` = `rejected` |
| proposes another service | Coordination Task `status` = `rejected`, `statusReason` = alternative proposal, `output` = a request with `intent` = `proposal`. The placer accepts by creating a request that `replaces` the original. |
| chooses a more specific service under the original authorization | A new request that `replaces` the original |
| cannot perform | Coordination Task `status` = `failed`. The placer then decides whether to cancel the request or to ask another fulfiller. |
{: .grid}
