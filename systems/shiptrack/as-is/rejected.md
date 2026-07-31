# Rejected relationships

- Customer portal -> shiptrack-booking-service: /evidence/integration/booking-api.yaml says the POST /consignments endpoint is "Called by the customer portal." No element exists for the customer portal anywhere in /systems/shiptrack/as-is/, so no relationship was added.
- Finance system -> shiptrack-app-01-node: /evidence/integration/integrations.md says "The finance system drops a credit hold CSV on a shared mount every morning." No element exists for the finance system, so no relationship was added.
- shiptrack-booking-service (or Booking API) -> Legacy Invoicing Gateway (INVGW): /evidence/integration/integrations.md says "When a consignment is delivered the Booking API posts an invoice event to the Legacy Invoicing Gateway (INVGW). Nobody has documentation for INVGW and it appears nowhere else in the evidence." No element exists for INVGW, so no relationship was added.

# Rejected Business elements

- Finance (as a BusinessActor/BusinessRole): The interview excerpt "the finance system's hold file does not land until seven" describes a finance *system*, and it is unclear whether "finance" cancelling consignments refers to a business actor/role or an automated application behavior. Not grounded clearly enough as a distinct Business layer element.
- Credit Hold Management (as a BusinessFunction): No excerpt describes credit hold checking as a standalone collection of business behavior distinct from the step already captured within the Consignment Booking process.
- Scanner/scanning behavior (as a BusinessProcess or BusinessFunction): "The scanners upload at each depot stop" describes automated technology behavior, not a business layer element.
- Depot Supervisor (as a BusinessRole/BusinessActor): the document is titled "Interview transcript: depot supervisor, Rotterdam" but the interviewee only describes other actors' work (dispatch desk, finance, scanners/drivers); no excerpt states a distinct responsibility performed by the depot supervisor, so no element was created.

# Rejected Application elements

- Booking REST API (ApplicationInterface): no distinct evidence of a formally specified access point (e.g. OpenAPI/WSDL doc) separate from the route decorator already used to ground the Consignment Booking ApplicationService; modeling both would not be grounded in separate evidence.
- Tracking REST API (ApplicationInterface): same reason as above, no separate interface specification found beyond the route decorator used for the Consignment Tracking ApplicationService.
- SHIPDB / shipdb-primary.vantage.internal (technology element): config.ini and the schema.sql header reference a database host/name, but this is a Technology-layer concern (e.g. Node), not an Application-layer element, so it is out of scope for this extraction.
- db module / connect() (ApplicationComponent): app.py files in both services import `from db import connect`, but no db.py or equivalent source file exists in /evidence/code/ to ground a component for this dependency.

# Rejected Technology elements

- Depot scanner fleet (CMDB row DEV-0031, "Depot scanner fleet, Handheld device, Used for consignment scanning"): rejected because neither cmdb-export.csv nor main.tf ties this device to ShipTrack specifically (no mention of ShipTrack, the archive bucket, or shiptrack-app-01/shipdb-primary), so it cannot be grounded as a ShipTrack technology element.

# Rejected Strategy elements

- ShipTrack platform as Resource: rejected — ShipTrack is the system under architecture itself (the subject of this exercise), not an external strategy asset it depends on, so modeling it as its own Resource would be circular.
- Managed cloud environment as a Strategy/Technology element: rejected — "a managed cloud environment" (platform-plan-2026.md) describes a target hosting environment, which is a Technology-layer concept outside the Motivation/Strategy scope of this extraction.

# Rejected relationships (valid elements, no permitted Serving/Flow/Realization type)

- shiptrack-app-01-node -> customer-data-object: /evidence/integration/integrations.md says "A cron job on shiptrack-app-01 loads it into the customer table." Both elements exist, but per the archimate-metamodel skill's relationships.md, Node -> DataObject only permits Access or Association, none of which is Serving, Flow, or Realization, so no relationship was added.
- scan-event-data-object -> scan-archive-bucket: /evidence/integration/integrations.md says "a nightly job copies them to the scan archive bucket." Both elements exist, but per the archimate-metamodel skill's relationships.md, DataObject -> Node only permits Association, not Serving, Flow, or Realization, so no relationship was added.
