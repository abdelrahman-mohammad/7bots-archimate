# Rejected relationships

- Customer portal -> shiptrack-booking-service: /evidence/integration/booking-api.yaml says the POST /consignments endpoint is "Called by the customer portal." No element exists for the customer portal anywhere in /systems/shiptrack/as-is/, so no relationship was added.
- Finance system -> shiptrack-app-01-node: /evidence/integration/integrations.md says "The finance system drops a credit hold CSV on a shared mount every morning." No element exists for the finance system, so no relationship was added.
- shiptrack-booking-service (or Booking API) -> Legacy Invoicing Gateway (INVGW): /evidence/integration/integrations.md says "When a consignment is delivered the Booking API posts an invoice event to the Legacy Invoicing Gateway (INVGW). Nobody has documentation for INVGW and it appears nowhere else in the evidence." No element exists for INVGW, so no relationship was added.

# Rejected Business elements

- Credit Hold Management (as a BusinessFunction): No excerpt describes credit hold checking as a standalone collection of business behavior distinct from the step already captured within the Consignment Booking process.
- Scanner/scanning behavior (as a BusinessProcess or BusinessFunction): "The scanners upload at each depot stop" describes automated technology behavior, not a business layer element.
- Depot Supervisor (as a BusinessRole/BusinessActor): the document is titled "Interview transcript: depot supervisor, Rotterdam" but the interviewee only describes other actors' work (dispatch desk, finance, scanners/drivers); no excerpt states a distinct responsibility performed by the depot supervisor, so no element was created.
- Dispatch Desk (as a separate BusinessActor/BusinessRole from "Dispatch Team"/"Dispatcher"): the interview's "the dispatch desk books consignments" cannot be distinguished from the already-modeled Dispatch Team/Dispatcher, so no separate element was created to avoid an unsupported duplicate.
- Finance System Hold File (as a BusinessObject/BusinessService): "the finance system's hold file does not land until seven" refers to an application-layer artifact/system behavior (the finance system), not a business-layer element, so it was excluded from this extraction.

Note: on review, "Finance" (the department that "cancels by lunch") was judged sufficiently distinct from "the finance system" to ground a BusinessRole — see /systems/shiptrack/as-is/business/finance.json, evidenced by "The dispatch desk books consignments in the morning that finance cancels by lunch, because the finance system's hold file does not land until seven." (/evidence/business/interview-depot-supervisor.md).

# Rejected Application elements

- Booking REST API (ApplicationInterface): no distinct evidence of a formally specified access point (e.g. OpenAPI/WSDL doc) separate from the route decorator already used to ground the Consignment Booking ApplicationService; modeling both would not be grounded in separate evidence.
- Tracking REST API (ApplicationInterface): same reason as above, no separate interface specification found beyond the route decorator used for the Consignment Tracking ApplicationService.
- SHIPDB / shipdb-primary.vantage.internal (technology element): config.ini and the schema.sql header reference a database host/name, but this is a Technology-layer concern (e.g. Node), not an Application-layer element, so it is out of scope for this extraction.
- db module / connect() (ApplicationComponent): app.py files in both services import `from db import connect`, but no db.py or equivalent source file exists in /evidence/code/ to ground a component for this dependency.

# Rejected Technology elements

- Depot scanner fleet (CMDB row DEV-0031, "Depot scanner fleet, Handheld device, Used for consignment scanning"): rejected because neither cmdb-export.csv nor main.tf ties this device to ShipTrack specifically (no mention of ShipTrack, the archive bucket, or shiptrack-app-01/shipdb-primary), so it cannot be grounded as a ShipTrack technology element. (A depot-scanner-fleet.json was mistakenly written during a later extraction pass and has been retracted in place to match this decision.)
- Scan event Artifact (data written/read by the nightly scan archive job): rejected — no excerpt in cmdb-export.csv or main.tf describes a specific artifact/file format or schema, only that the job "Copies scan events to the archive bucket" (cmdb-export.csv:5), which is insufficient to ground a distinct Artifact element.
- booking-service / tracking-service as Technology-layer elements: rejected — main.tf:15 names them only as targets that nginx fronts ("nginx fronting booking-service and tracking-service"); they are application-layer services, not Technology-layer elements, so they are out of scope for this extraction (the technology-layer element that fronts them, nginx, is captured separately).
- Depot scanner fleet (re-checked in a later pass): confirmed rejection stands — /evidence/infra/cmdb-export.csv:4 ("DEV-0031,Depot scanner fleet,Handheld device,Used for consignment scanning") still contains no mention of ShipTrack, shiptrack-app-01, shipdb-primary, or the scan archive bucket, so it cannot be tied to this system specifically; a depot-scanner-fleet.json was again mistakenly created and has been emptied in place.

# Rejected Strategy elements

- ShipTrack platform as Resource: rejected — ShipTrack is the system under architecture itself (the subject of this exercise), not an external strategy asset it depends on, so modeling it as its own Resource would be circular. (A shiptrack-platform-resource.json was again mistakenly written during this extraction pass and has been retracted in place to match this decision.)
- Managed cloud environment as a Strategy/Technology element: rejected — "a managed cloud environment" (platform-plan-2026.md) describes a target hosting environment, which is a Technology-layer concept outside the Motivation/Strategy scope of this extraction.

# Rejected relationships (valid elements, no permitted Serving/Flow/Realization type)

- shiptrack-app-01-node -> customer-data-object: /evidence/integration/integrations.md says "A cron job on shiptrack-app-01 loads it into the customer table." Both elements exist, but per the archimate-metamodel skill's relationships.md, Node -> DataObject only permits Access or Association, none of which is Serving, Flow, or Realization, so no relationship was added.
- scan-event-data-object -> scan-archive-bucket: /evidence/integration/integrations.md says "a nightly job copies them to the scan archive bucket." Both elements exist, but per the archimate-metamodel skill's relationships.md, DataObject -> Node only permits Association, not Serving, Flow, or Realization, so no relationship was added.
