# Amazon Seller Central MCP server (Amazon Selling Partner MCP) by Kuudo

Listings, catalog, inventory, orders, pricing, fulfillment, reports, reimbursements, and seller operations across 341 operations, built directly on the official Selling Partner API.

[![MCP](https://img.shields.io/badge/MCP-Model%20Context%20Protocol-8A2BE2?style=flat-square)](https://modelcontextprotocol.io/) [![Registry](https://img.shields.io/badge/MCP%20Registry-io.github.KuudoAI%2Famazon--selling--partner--mcp-blue?style=flat-square)](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.KuudoAI%2Famazon-selling-partner-mcp&version=latest) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE) [![Community](https://img.shields.io/badge/Kuudo-community-D97757?style=flat-square)](https://github.com/KuudoAI/community)

Product page: https://www.kuudo.com/features/amazon-selling-partner-mcp/ · Docs: https://www.kuudo.com/docs/mcp-reference/amazon-sp-tools/ · Pricing: https://www.kuudo.com/pricing.md

## Connect

### Managed MCP

Add `https://sp.kuudo.com/mcp` as a remote HTTP server in your AI client. Approve Kuudo sign-in in the browser and choose the intended organization.
Seller Central and Vendor Central share this URL. Authorize the intended Seller Central account separately and verify the account and marketplace with a read-only request.

[Connection steps](https://www.kuudo.com/docs/managed-mcp/selling-partner/) · [Choose a workflow](https://www.kuudo.com/agents.md)


Community uses [Managed MCP](https://www.kuudo.com/docs/managed-mcp/). Pro supports Managed MCP or Private Cloud.

### Private Cloud

Use the connection details from your Kuudo dashboard.

```json
{
  "mcpServers": {
    "amazon-selling-partner-mcp": {
      "url": "https://<your-host>/mcp",
      "headers": {
        "Authorization": "Bearer <your Kuudo API key>"
      }
    }
  }
}
```

Replace `<your-host>` with the hostname of your deployment and the bearer value with your Kuudo API key.

## What this repository is

This repository holds registry metadata and a catalog-only stub. Live execution runs in your Kuudo deployment. The server source is not published. The stub in `src/` answers `tools/list` with the catalog below, serves the same catalog as one resource (`kuudo://catalog/tools.json`), offers one prompt (`connect`) carrying the setup guidance, and returns an error with that guidance on any call, so registries and clients can inspect the surface without any access to Amazon.

### Inspect the catalog locally with Docker

The image runs the same catalog-only stub over stdio. It is not the live server.

```bash
docker build -t amazon-selling-partner-mcp .
docker run -i --rm amazon-selling-partner-mcp
```

Point a client at it with a stdio entry:

```json
{
  "mcpServers": {
    "amazon-selling-partner-mcp-catalog": {
      "command": "docker",
      "args": ["run", "-i", "--rm", "amazon-selling-partner-mcp"]
    }
  }
}
```

## Tools

341 API operations exposed as 341 tools across 57 Selling Partner API resources. The production server's built-in setup and status tools are not listed here.

Argument schemas are not published in this catalog: every tool carries an empty object schema, and the live server in your deployment validates the real parameters on each call.

| Resource | Operations |
| --- | ---: |
| AplusContent | 13 |
| AppIntegrations | 3 |
| ApplicationManagement | 1 |
| AWD | 21 |
| CatalogItems | 2 |
| CatalogItems20201201 | 2 |
| CatalogItemsV0 | 1 |
| CustomerFeedback | 7 |
| DataKiosk | 5 |
| DeliveryByAmazon | 2 |
| EasyShip | 5 |
| ExternalFulfillmentInventory | 1 |
| ExternalFulfillmentLocation20260730 | 1 |
| ExternalFulfillmentReturns | 2 |
| ExternalFulfillmentShipments | 12 |
| FbaInboundEligibility | 1 |
| FbaInventory | 4 |
| Feeds | 6 |
| Fees | 3 |
| FinanceRemittance20260317 | 2 |
| Finances | 3 |
| FinancesInvoices20260625 | 2 |
| FinancesV0 | 4 |
| FulfillmentInbound | 45 |
| FulfillmentInboundV0 | 6 |
| FulfillmentOutbound | 14 |
| FulfillmentOutbound20260704 | 9 |
| Invoices | 10 |
| ListingsItems | 5 |
| ListingsItems20200901 | 3 |
| ListingsRestrictions | 1 |
| MerchantFulfillment | 5 |
| Messaging | 11 |
| Notifications | 10 |
| Orders | 10 |
| Ordersv2 | 2 |
| ProductPricing | 6 |
| ProductPricing20220501 | 2 |
| ProductType | 2 |
| Promotions | 3 |
| Replenishment | 3 |
| Reports | 9 |
| Sales | 1 |
| Sellers | 2 |
| SellerWallet | 12 |
| Services | 17 |
| ShipmentInvoicing | 3 |
| Shipping | 19 |
| ShippingLegacy | 9 |
| Solicitations | 2 |
| SupplySources | 6 |
| Support20250201 | 3 |
| Tokens | 1 |
| Tracking20260130 | 1 |
| Transfers | 4 |
| Uploads | 1 |
| Vehicles | 1 |

<details>
<summary>Every operation (341)</summary>

| Tool | Access | What it does |
| --- | --- | --- |
| `aplus_validateContentDocumentAsinRelations` | read | Checks if the A+ Content document is valid for use on a set of ASINs. |
| `aplus_searchContentDocuments` | read | Retrieve a list of all A+ Content documents assigned to a selling partner. |
| `aplus_createContentDocument` | write | Create a new A+ Content document. |
| `aplus_getContentDocument` | read | Retrieve an A+ Content document, if available. |
| `aplus_updateContentDocument` | write | Update an existing A+ Content document. |
| `aplus_postContentDocumentApprovalSubmission` | write | Submits an A+ Content document for review, approval, and publishing. |
| `aplus_listContentDocumentAsinRelations` | read | Retrieve a list of ASINs related to the specified A+ Content document, if available. |
| `aplus_postContentDocumentAsinRelations` | write | Replaces all ASINs related to the specified A+ Content document, if available. |
| `aplus_postContentDocumentSuspendSubmission` | write | Submits a request to suspend visible A+ Content. |
| `aplus_searchContentPublishRecords` | read | Searches for A+ Content publishing records, if available. |
| `aplus_createMedia` | write | Create a media asset record. |
| `aplus_getMedia` | read | Retrieve media metadata and related media for a given media ID. |
| `aplus_updateMedia` | write | Update metadata on an existing media asset. |
| `app-int_createNotification` | write | Create a notification for sellers in Seller Central. |
| `app-int_deleteNotifications` | write | Remove your application's notifications from the Appstore notifications dashboard. |
| `app-int_recordActionFeedback` | write | Records the seller's response to a notification. |
| `app-man_rotateApplicationClientSecret` | write | Rotates application client secrets for a developer application. |
| `AWD_checkInboundEligibility` | write | Determines if the packages you specify are eligible for an AWD inbound order and contains error details for ineligible packages. |
| `AWD_createInbound` | write | Creates a draft AWD inbound order with a list of packages for inbound shipment. |
| `AWD_getInbound` | read | Retrieves an AWD inbound order. |
| `AWD_updateInbound` | write | Updates an AWD inbound order that is in DRAFT status and not yet confirmed. |
| `AWD_cancelInbound` | write | Cancels an AWD Inbound order and its associated shipment. |
| `AWD_confirmInbound` | write | Confirms an AWD inbound order in DRAFT status. |
| `AWD_listInboundShipments` | read | Retrieves a summary of all the inbound AWD shipments associated with a merchant, with the ability to apply optional filters. |
| `AWD_getInboundShipment` | read | Retrieves an AWD inbound shipment. |
| `AWD_getLabelPageTypes` | read | Retrieves the available label page types for a shipment ID that you specify. |
| `AWD_getInboundShipmentLabels` | read | Retrieves the box labels for a shipment ID that you specify. |
| `AWD_updateInboundShipmentTransportDetails` | write | Updates transport details for an AWD shipment. |
| `AWD_listInventory` | read | Lists AWD inventory associated with a merchant with the ability to apply optional filters. |
| `AWD_listOutbounds` | read | Retrieves all outbound AWD orders (with optional filters) that pertain to a merchant. |
| `AWD_createOutbound` | write | Creates a draft AWD outbound order with the specified products. |
| `AWD_getOutbound` | read | Retrieves an AWD outbound order with a set of shipments that contain items that are outbound into a destination channel. |
| `AWD_updateOutbound` | write | Updates an AWD outbound order that is in DRAFT, ELIGIBLE, or INELIGIBLE status. |
| `AWD_confirmOutbound` | write | Confirms an AWD outbound order for a set of shipments that contain items that must be outbound to a destination node. |
| `AWD_listReplenishmentOrders` | read | Retrieves all the AWD replenishment orders pertaining to a merchant with optional filters. |
| `AWD_createReplenishmentOrder` | write | Creates an AWD replenishment order with given products to replenish. |
| `AWD_getReplenishmentOrder` | read | Retrieves an AWD Replenishment order with a set of shipments containing items that is/was planned to be replenished into an FBA node. |
| `AWD_confirmReplenishmentOrder` | write | Confirms an AWD replenishment order in ELIGIBLE state with a set of shipments containing items that are needed to be replenished to an FBA node. |
| `catalog_searchCatalogItems` | read | Search for a list of Amazon catalog items and item-related information. |
| `catalog_getCatalogItem` | read | Retrieves details for an item in the Amazon catalog. |
| `catalog-items-2020-12-01_searchCatalogItems` | read | Search for and return a list of Amazon catalog items and associated information. |
| `catalog-items-2020-12-01_getCatalogItem` | read | Retrieves details for an item in the Amazon catalog. |
| `catalog-items-v0_listCatalogCategories` | read | Returns the parent categories to which an item belongs, based on the specified ASIN or SellerSKU. |
| `feedback_getBrowseNodeReturnTopics` | read | Retrieve the topics that customers mention when they return items in a browse node. |
| `feedback_getBrowseNodeReturnTrends` | read | Retrieve the trends of topics that customers mention when they return items in a browse node. |
| `feedback_getBrowseNodeReviewTopics` | read | Retrieve a browse node's ten most positive and ten most negative review topics. |
| `feedback_getBrowseNodeReviewTrends` | read | Retrieve the positive and negative review trends of items in a browse node for the past six months. |
| `feedback_getItemBrowseNode` | read | This API returns the associated browse node of the requested ASIN. |
| `feedback_getItemReviewTopics` | read | Retrieve an item's ten most positive and ten most negative review topics. |
| `feedback_getItemReviewTrends` | read | Retrieve an item's positive and negative review trends for the past six months. |
| `dk_getDocument` | read | Returns the information required for retrieving a Data Kiosk document's contents. |
| `dk_getQueries` | read | Returns details for the Data Kiosk queries that match the specified filters. |
| `dk_createQuery` | write | Creates a Data Kiosk query request. |
| `dk_cancelQuery` | write | Cancels the query specified by the queryId parameter. |
| `dk_getQuery` | read | Returns query details for the query specified by the queryId parameter. |
| `delivery-by-amazon_submitInvoice` | write | Submits a shipment invoice for a given order or shipment. |
| `delivery-by-amazon_getInvoiceStatus` | read | Returns the invoice status for the order or shipment you specify. |
| `easy-ship_getScheduledPackage` | read | Returns information about a package, including dimensions, weight, time slot information for handover, invoice and item information, and status. |
| `easy-ship_updateScheduledPackages` | write | Updates the time slot for handing over the package indicated by the specified scheduledPackageId. |
| `easy-ship_createScheduledPackage` | write | Schedules an Easy Ship order and returns the scheduled package information. |
| `easy-ship_createScheduledPackageBulk` | write | This operation automatically schedules a time slot for all the amazonOrderIds given as input, generating the associated shipping labels, along with other compliance documents according to the… |
| `easy-ship_listHandoverSlots` | read | Returns time slots available for Easy Ship orders to be scheduled based on the package weight and dimensions that the seller specifies. |
| `external-fulfillment-inventory_batchInventory` | write | Make up to 10 inventory requests. |
| `external-fulfillment-location-2026-07-30_createSandboxLocation` | write | Creates a sandbox location and merchant in the test environment. |
| `external-fulfillment-returns_listReturns` | read | Retrieve a list of return items. |
| `external-fulfillment-returns_getReturn` | read | Retrieve the return item with the specified ID. |
| `external-fulfillment-shipments_getShipments` | read | Get a list of shipments created for the seller in the status you specify. |
| `external-fulfillment-shipments_createSandboxShipment` | write | Creates a sandbox shipment to simulate order creation in the test environment. |
| `external-fulfillment-shipments_getShipment` | read | Get a single shipment with the ID you specify. |
| `external-fulfillment-shipments_updateSandboxShipment` | write | Updates a sandbox shipment on marketplace behalf. |
| `external-fulfillment-shipments_processShipment` | write | Confirm or reject the specified shipment. |
| `external-fulfillment-shipments_retrieveInvoice` | read | Retrieve invoices for the shipment you specify. |
| `external-fulfillment-shipments_generateInvoice` | write | Get invoices for the shipment you specify. |
| `external-fulfillment-shipments_createPackages` | write | Provide details about the packages in the specified shipment. |
| `external-fulfillment-shipments_updatePackageStatus` | write | Updates the status of the packages. |
| `external-fulfillment-shipments_updatePackage` | write | Updates the details about the packages that will be used to fulfill the specified shipment. |
| `external-fulfillment-shipments_generateShipLabels` | write | Generate and retrieve all shipping labels for one or more packages in the shipment you specify. |
| `external-fulfillment-shipments_retrieveShippingOptions` | read | Get a list of shipping options for a package in a shipment given the shipment's marketplace and channel. |
| `fba-inbound-eligibility_getItemEligibilityPreview` | read | This operation gets an eligibility preview for an item that you specify. |
| `fba-inventory_createInventoryItem` | write | Requests that Amazon create product-details in the Sandbox Inventory in the sandbox environment. |
| `fba-inventory_addInventory` | write | Requests that Amazon add items to the Sandbox Inventory with desired amount of quantity in the sandbox environment. |
| `fba-inventory_deleteInventoryItem` | write | Requests that Amazon Deletes an item from the Sandbox Inventory in the sandbox environment. |
| `fba-inventory_getInventorySummaries` | read | Returns a list of inventory summaries. |
| `feeds_createFeedDocument` | write | Creates a feed document for the feed type that you specify. |
| `feeds_getFeedDocument` | read | Returns the information required for retrieving a feed document's contents. |
| `feeds_getFeeds` | read | Returns feed details for the feeds that match the filters that you specify. |
| `feeds_createFeed` | write | Creates a feed. |
| `feeds_cancelFeed` | write | Cancels the feed that you specify. |
| `feeds_getFeed` | read | Returns feed details (including the feedDocumentId, if available) for the feed that you specify. |
| `fees_getMyFeesEstimates` | read | Returns the estimated fees for a list of products. |
| `fees_getMyFeesEstimateForASIN` | read | Returns the estimated fees for the item indicated by the specified ASIN in the marketplace specified in the request body. |
| `fees_getMyFeesEstimateForSKU` | read | Returns the estimated fees for the item indicated by the specified seller SKU in the marketplace specified in the request body. |
| `finance-remittance-2026-03-17_getRemittanceHeaders` | read | Returns a list of remittance summaries for the specified Amazon store, filtered by date range. |
| `finance-remittance-2026-03-17_getRemittance` | read | Returns detailed line items for a specific remittance. |
| `finances_listBalances` | read | Retrieve a balance. |
| `finances_listSummary` | read | Retrieve the financial summary for the specified time period or settlement period. |
| `finances_listTransactions` | read | Returns transactions for the given parameters. |
| `finances-invoices-2026-06-25_getInvoiceHeaders` | read | Returns invoice headers for all invoices matching filters that you specify. |
| `finances-invoices-2026-06-25_getInvoice` | read | Returns invoice details, including header and line items, for the specified invoice. |
| `finances-v0_listFinancialEventGroups` | read | Returns financial event groups for a given date range. |
| `finances-v0_listFinancialEventsByGroupId` | read | Returns all financial events for the specified financial event group. |
| `finances-v0_listFinancialEvents` | read | Returns financial events for the specified data range. |
| `finances-v0_listFinancialEventsByOrderId` | read | Returns all financial events for the specified order. |
| `fba-inbound_listInboundPlans` | read | Provides a list of inbound plans with minimal information. |
| `fba-inbound_createInboundPlan` | write | Creates an inbound plan. |
| `fba-inbound_getInboundPlan` | read | Fetches the top level information about an inbound plan. |
| `fba-inbound_listInboundPlanBoxes` | read | Provides a paginated list of box packages in an inbound plan. |
| `fba-inbound_cancelInboundPlan` | write | Cancels an Inbound Plan. |
| `fba-inbound_listInboundPlanItems` | read | Provides a paginated list of item packages in an inbound plan. |
| `fba-inbound_updateInboundPlanName` | write | Updates the name of an existing inbound plan. |
| `fba-inbound_listPackingGroupBoxes` | read | Retrieves a page of boxes from a given packing group. |
| `fba-inbound_listPackingGroupItems` | read | Retrieves a page of items in a given packing group. |
| `fba-inbound_setPackingInformation` | write | Sets packing information for an inbound plan. |
| `fba-inbound_listPackingOptions` | read | Retrieves a list of all packing options for an inbound plan. |
| `fba-inbound_generatePackingOptions` | write | Generates available packing options for the inbound plan. |
| `fba-inbound_confirmPackingOption` | write | Confirms the packing option for an inbound plan. |
| `fba-inbound_listInboundPlanPallets` | read | Provides a paginated list of pallet packages in an inbound plan. |
| `fba-inbound_listPlacementOptions` | read | Provides a list of all placement options for an inbound plan. |
| `fba-inbound_generatePlacementOptions` | write | Generates placement options for the inbound plan. |
| `fba-inbound_confirmPlacementOption` | write | Confirms the placement option for an inbound plan. |
| `fba-inbound_getShipment` | read | Provides the full details for a specific shipment within an inbound plan. |
| `fba-inbound_listShipmentBoxes` | read | Provides a paginated list of box packages in a shipment. |
| `fba-inbound_listShipmentContentUpdatePreviews` | read | Retrieve a paginated list of shipment content update previews for a given shipment. |
| `fba-inbound_generateShipmentContentUpdatePreviews` | write | Generate a shipment content update preview given a set of intended boxes and/or items for a shipment with a confirmed carrier. |
| `fba-inbound_getShipmentContentUpdatePreview` | read | Retrieve a shipment content update preview which provides a summary of the requested shipment content changes along with the transportation cost implications of the change that can only be confirmed… |
| `fba-inbound_confirmShipmentContentUpdatePreview` | write | Confirm a shipment content update preview and accept the changes in transportation cost. |
| `fba-inbound_getDeliveryChallanDocument` | read | Provide delivery challan document for PCP transportation in IN marketplace. |
| `fba-inbound_listDeliveryWindowOptions` | read | Retrieves all delivery window options for a shipment. |
| `fba-inbound_generateDeliveryWindowOptions` | write | Generates available delivery window options for a given shipment. |
| `fba-inbound_confirmDeliveryWindowOptions` | write | Confirms the delivery window option for chosen shipment within an inbound plan. |
| `fba-inbound_listShipmentItems` | read | Provides a paginated list of item packages in a shipment. |
| `fba-inbound_updateShipmentName` | write | Updates the name of an existing shipment. |
| `fba-inbound_listShipmentPallets` | read | Provides a paginated list of pallet packages in a shipment. |
| `fba-inbound_cancelSelfShipAppointment` | write | Cancels a self-ship appointment slot against a shipment. |
| `fba-inbound_getSelfShipAppointmentSlots` | read | Retrieves a list of available self-ship appointment slots used to drop off a shipment at a warehouse. |
| `fba-inbound_generateSelfShipAppointmentSlots` | write | Initiates the process of generating the appointment slots list. |
| `fba-inbound_scheduleSelfShipAppointment` | write | Confirms or reschedules a self-ship appointment slot against a shipment. |
| `fba-inbound_updateShipmentSourceAddress` | write | Updates the source address of an existing shipment. |
| `fba-inbound_updateShipmentTrackingDetails` | write | Updates a shipment's tracking details. |
| `fba-inbound_listTransportationOptions` | read | Retrieves all transportation options for a shipment. |
| `fba-inbound_generateTransportationOptions` | write | Generates available transportation options for a given placement option. |
| `fba-inbound_confirmTransportationOptions` | write | Confirms all the transportation options for an inbound plan. |
| `fba-inbound_listItemComplianceDetails` | read | List the inbound compliance details for MSKUs in a given marketplace. |
| `fba-inbound_updateItemComplianceDetails` | write | Update compliance details for a list of MSKUs. |
| `fba-inbound_createMarketplaceItemLabels` | write | For a given marketplace - creates labels for a list of MSKUs. |
| `fba-inbound_listPrepDetails` | read | Get preparation details for a list of MSKUs in a specified marketplace. |
| `fba-inbound_setPrepDetails` | write | Set the preparation details for a list of MSKUs in a specified marketplace. |
| `fba-inbound_getInboundOperationStatus` | read | Gets the status of the processing of an asynchronous API call. |
| `fulfillment-inbound-v0_getPrepInstructions` | read | Returns labeling requirements and item preparation instructions to help prepare items for shipment to Amazon's fulfillment network. |
| `fulfillment-inbound-v0_getShipmentItems` | read | Returns a list of items in a specified inbound shipment, or a list of items that were updated within a specified time frame. |
| `fulfillment-inbound-v0_getShipments` | read | Returns a list of inbound shipments based on criteria that you specify. |
| `fulfillment-inbound-v0_getBillOfLading` | read | Returns a bill of lading for a Less Than Truckload/Full Truckload (LTL/FTL) shipment. |
| `fulfillment-inbound-v0_getShipmentItemsByShipmentId` | read | Returns a list of items in a specified inbound shipment. |
| `fulfillment-inbound-v0_getLabels` | read | Returns package/pallet labels for faster and more accurate shipment processing at the Amazon fulfillment center. |
| `fulfillment-outbound_deliveryOffers` | write | Returns delivery options that include an estimated delivery date and offer expiration, based on criteria that you specify. |
| `fulfillment-outbound_getFeatures` | read | Returns a list of features available for Multi-Channel Fulfillment orders in the marketplace you specify, and whether the seller for which you made the call is enrolled for each feature. |
| `fulfillment-outbound_getFeatureInventory` | read | Returns a list of inventory items that are eligible for the fulfillment feature you specify. |
| `fulfillment-outbound_getFeatureSKU` | read | Returns the number of items with the sellerSku you specify that can have orders fulfilled using the specified feature. |
| `fulfillment-outbound_listAllFulfillmentOrders` | read | Returns a list of fulfillment orders fulfilled after (or at) a specified date-time, or indicated by the nextToken parameter. |
| `fulfillment-outbound_createFulfillmentOrder` | write | Requests that Amazon ship items from the seller's inventory in Amazon's fulfillment network to a destination address. |
| `fulfillment-outbound_getFulfillmentPreview` | read | Returns a list of fulfillment order previews based on shipping criteria that you specify. |
| `fulfillment-outbound_getFulfillmentOrder` | read | Returns the fulfillment order indicated by the specified order identifier. |
| `fulfillment-outbound_updateFulfillmentOrder` | write | Updates and/or requests shipment for a fulfillment order with an order hold on it. |
| `fulfillment-outbound_cancelFulfillmentOrder` | write | Requests that Amazon stop attempting to fulfill the fulfillment order indicated by the specified order identifier. |
| `fulfillment-outbound_createFulfillmentReturn` | write | Creates a fulfillment return. |
| `fulfillment-outbound_submitFulfillmentOrderStatusUpdate` | write | Requests that Amazon update the status of an order in the sandbox testing environment. |
| `fulfillment-outbound_listReturnReasonCodes` | read | Returns a list of return reason codes for a seller SKU in a given marketplace. |
| `fulfillment-outbound_getPackageTrackingDetails` | read | Returns delivery tracking information for a package in an outbound shipment for a Multi-Channel Fulfillment order. |
| `fulfillment-outbound-2026-07-04_getOffers` | read | Retrieve delivery options that include an estimated delivery date and offer expiration, based on criteria that you specify. |
| `fulfillment-outbound-2026-07-04_listOrders` | read | Retrieve a list of fulfillment orders that match the criteria you specify. |
| `fulfillment-outbound-2026-07-04_createOrder` | write | Request that Amazon ship items from the seller's inventory in Amazon's fulfillment network to a destination address. |
| `fulfillment-outbound-2026-07-04_getOrder` | read | Retrieve a fulfillment order. |
| `fulfillment-outbound-2026-07-04_updateOrder` | write | Update and/or request shipment for a fulfillment order with an order hold on it. |
| `fulfillment-outbound-2026-07-04_cancelOrder` | write | Request that Amazon stop attempting to fulfill a fulfillment order. |
| `fulfillment-outbound-2026-07-04_updatePackage` | write | Update package information for a specific package in a fulfillment order. |
| `fulfillment-outbound-2026-07-04_updateOrderStatus` | write | Request that Amazon update the status of an order in the sandbox testing environment. |
| `fulfillment-outbound-2026-07-04_getOrderPreview` | read | Retrieve a list of fulfillment order previews based on shipping criteria that you specify. |
| `invoices_getInvoicesAttributes` | read | Returns marketplace-dependent schemas and their respective set of possible values. |
| `invoices_getInvoicesDocument` | read | Returns the invoice document's ID and URL. |
| `invoices_getInvoicesExports` | read | Returns invoice exports details for exports that match the filters that you specify. |
| `invoices_createInvoicesExport` | write | Creates an invoice export request. |
| `invoices_getInvoicesExport` | read | Returns invoice export details (including the exportDocumentId, if available) for the export that you specify. |
| `invoices_getGovernmentInvoiceStatus` | read | Retrieve the status of an invoice generation request. |
| `invoices_createGovernmentInvoice` | write | Submit an asynchronous request to create a government invoice. |
| `invoices_getGovernmentInvoiceDocument` | read | Retrieve the URL of an invoice document. |
| `invoices_getInvoices` | read | Returns invoice details for the invoices that match the filters that you specify. |
| `invoices_getInvoice` | read | Returns invoice data for the specified invoice. |
| `listings_searchListingsItems` | read | Search for and return a list of selling partner listings items and their respective details. |
| `listings_deleteListingsItem` | write | Delete a listings item for a selling partner. |
| `listings_getListingsItem` | read | Returns details about a listings item for a selling partner. |
| `listings_patchListingsItem` | write | Partially update (patch) a listings item for a selling partner. |
| `listings_putListingsItem` | write | Creates a new or fully-updates an existing listings item for a selling partner. |
| `listings-items-2020-09-01_deleteListingsItem` | write | Delete a listings item for a selling partner. |
| `listings-items-2020-09-01_patchListingsItem` | write | Partially update (patch) a listings item for a selling partner. |
| `listings-items-2020-09-01_putListingsItem` | write | Creates a new or fully-updates an existing listings item for a selling partner. |
| `restriction_getListingsRestrictions` | read | Returns listing restrictions for an item in the Amazon Catalog. |
| `merchant-fulfillment_getAdditionalSellerInputs` | read | Gets a list of additional seller inputs required for a ship method. |
| `merchant-fulfillment_getEligibleShipmentServices` | read | Returns a list of shipping service offers that satisfy the specified shipment request details. |
| `merchant-fulfillment_createShipment` | write | Create a shipment with the information provided. |
| `merchant-fulfillment_cancelShipment` | write | Cancel the shipment indicated by the specified shipment identifier. |
| `merchant-fulfillment_getShipment` | read | Returns the shipment information for an existing shipment. |
| `messaging_getMessagingActionsForOrder` | read | Returns a list of message types that are available for an order that you specify. |
| `messaging_GetAttributes` | read | Returns a response containing attributes related to an order. |
| `messaging_confirmCustomizationDetails` | write | Sends a message asking a buyer to provide or verify customization details such as name spelling, images, initials, etc. |
| `messaging_createConfirmDeliveryDetails` | write | Sends a message to a buyer to arrange a delivery or to confirm contact information for making a delivery. |
| `messaging_createConfirmOrderDetails` | write | Sends a message to ask a buyer an order-related question prior to shipping their order. |
| `messaging_createConfirmServiceDetails` | write | Sends a message to contact a Home Service customer to arrange a service call or to gather information prior to a service call. |
| `messaging_createDigitalAccessKey` | write | Sends a buyer a message to share a digital access key that is required to utilize digital content in their order. |
| `messaging_sendInvoice` | write | Sends a message providing the buyer an invoice |
| `messaging_createLegalDisclosure` | write | Sends a critical message that contains documents that a seller is legally obligated to provide to the buyer. |
| `messaging_createUnexpectedProblem` | write | Sends a critical message to a buyer that an unexpected problem was encountered affecting the completion of the order. |
| `messaging_CreateWarranty` | write | Sends a message to a buyer to provide details about warranty information on a purchase in their order. |
| `notifications_getDestinations` | read | Returns information about all destinations. |
| `notifications_createDestination` | write | Creates a destination resource to receive notifications. |
| `notifications_deleteDestination` | write | Deletes the destination that you specify. |
| `notifications_getDestination` | read | Returns information about the destination that you specify. |
| `notifications_getSubscriptions` | read | Returns information about subscriptions of the specified notification type. |
| `notifications_getSubscription` | read | Returns information about subscription of the specified notification type and payload version. |
| `notifications_createSubscription` | write | Creates a subscription for the specified notification type to be delivered to the specified destination. |
| `notifications_sendTestNotification` | write | Sends a mock notification of the specified type to your SQS. |
| `notifications_deleteSubscriptionById` | write | Deletes the subscription indicated by the subscription identifier and notification type that you specify. |
| `notifications_getSubscriptionById` | read | Returns information about a subscription for the specified notification type. |
| `orders_getOrders` | read | Returns orders that are created or updated during the specified time period. |
| `orders_getOrder` | read | Returns the order that you specify. |
| `orders_getOrderAddress` | read | Returns the shipping address for the order that you specify. |
| `orders_getOrderBuyerInfo` | read | Returns buyer information for the order that you specify. |
| `orders_getOrderItems` | read | Returns detailed order item information for the order that you specify. |
| `orders_getOrderItemsBuyerInfo` | read | Returns buyer information for the order items in the order that you specify. |
| `orders_getOrderRegulatedInfo` | read | Returns regulated information for the order that you specify. |
| `orders_updateVerificationStatus` | write | Updates (approves or rejects) the verification status of an order containing regulated products. |
| `orders_updateShipmentStatus` | write | Update the shipment status for an order that you specify. |
| `orders_confirmShipment` | write | Updates the shipment confirmation status for a specified order. |
| `ordersv2_searchOrders` | read | Returns orders created or updated during the time period that you specify. |
| `ordersv2_getOrder` | read | Returns the order that you specify. |
| `pricing_getItemOffersBatch` | read | Returns the lowest priced offers for a batch of items based on ASIN. |
| `pricing_getListingOffersBatch` | read | Returns the lowest priced offers for a batch of listings by SKU. |
| `pricing_getCompetitivePricing` | read | Returns competitive pricing information for a seller's offer listings based on seller SKU or ASIN. |
| `pricing_getItemOffers` | read | Returns the lowest priced offers for a single item based on ASIN. |
| `pricing_getListingOffers` | read | Returns the lowest priced offers for a single SKU listing. |
| `pricing_getPricing` | read | Returns pricing information for a seller's offer listings based on seller SKU or ASIN. |
| `product-pricing-2022-05-01_getCompetitiveSummary` | read | Returns the competitive summary response, including featured buying options for the ASIN and marketplaceId combination. |
| `product-pricing-2022-05-01_getFeaturedOfferExpectedPriceBatch` | read | Returns the set of responses that correspond to the batched list of up to 40 requests defined in the request body. |
| `type_searchDefinitionsProductTypes` | read | Search for and return a list of Amazon product types that have definitions available. |
| `type_getDefinitionsProductType` | read | Retrieve an Amazon product type definition. |
| `promotions_searchPromotions` | read | Search and filter promotions based on various criteria. |
| `promotions_getPromotion` | read | Retrieve details of a specified promotion. |
| `promotions_getSelection` | read | Retrieve up to 100 product items that are associated with a specified promotion. |
| `replenishment_listOfferMetrics` | read | Returns aggregated replenishment program metrics for a selling partner's offers. |
| `replenishment_listOffers` | read | Returns the details of a selling partner's replenishment program offers. |
| `replenishment_getSellingPartnerMetrics` | read | Returns aggregated replenishment program metrics for a selling partner. |
| `reports_getReportDocument` | read | Returns the information required for retrieving a report document's contents. |
| `reports_getReports` | read | Returns report details for the reports that match the filters that you specify. |
| `reports_createReport` | write | Creates a report. |
| `reports_cancelReport` | write | Cancels the report that you specify. |
| `reports_getReport` | read | Returns report details (including the reportDocumentId, if available) for the report that you specify. |
| `reports_getReportSchedules` | read | Returns report schedule details that match the filters that you specify. |
| `reports_createReportSchedule` | write | Creates a report schedule. |
| `reports_cancelReportSchedule` | write | Cancels the report schedule that you specify. |
| `reports_getReportSchedule` | read | Returns report schedule details for the report schedule that you specify. |
| `sales_getOrderMetrics` | read | Returns aggregated order metrics for given interval, broken down by granularity, for given buyer type. |
| `sellers_getAccount` | read | Returns information about a seller account and its marketplaces. |
| `sellers_getMarketplaceParticipations` | read | Returns a list of marketplaces where the seller can list items and information about the seller's participation in those marketplaces. |
| `seller-wallet_listAccounts` | read | Get Seller Wallet accounts for a seller. |
| `seller-wallet_getAccount` | read | Retrieve a Seller Wallet bank account by Amazon account identifier. |
| `seller-wallet_listAccountBalances` | read | Retrieve the balance in a given Seller Wallet bank account. |
| `seller-wallet_listAccountTransactions` | read | Retrieve a list of transactions for a given Seller Wallet bank account. |
| `seller-wallet_createTransaction` | write | Create a transaction request from a Seller Wallet account to another customer-provided account. |
| `seller-wallet_getTransaction` | read | Find a transaction by the Amazon transaction identifier. |
| `seller-wallet_getTransferPreview` | read | Retrieve a list of potential fees on a transaction. |
| `seller-wallet_listTransferSchedules` | read | Retrieve transfer schedules of a Seller Wallet bank account. |
| `seller-wallet_createTransferSchedule` | write | Create a transfer schedule request from a Seller Wallet account to another customer-provided account. |
| `seller-wallet_updateTransferSchedule` | write | Update transfer schedule information. |
| `seller-wallet_deleteScheduleTransaction` | write | Delete a transaction request that is scheduled from Amazon Seller Wallet account to another customer-provided account. |
| `seller-wallet_getTransferSchedule` | read | Find a particular Amazon Seller Wallet account transfer schedule. |
| `services_getAppointmentSlots` | read | Gets appointment slots as per the service context specified. |
| `services_createServiceDocumentUploadDestination` | write | Creates an upload destination. |
| `services_createReservation` | write | Create a reservation. |
| `services_cancelReservation` | write | Cancel a reservation. |
| `services_updateReservation` | write | Update a reservation. |
| `services_getServiceJobs` | read | Gets service job details for the specified filter query. |
| `services_getServiceJobByServiceJobId` | read | Gets details of service job indicated by the provided serviceJobID. |
| `services_getAppointmmentSlotsByJobId` | read | Gets appointment slots for the service associated with the service job id specified. |
| `services_addAppointmentForServiceJobByServiceJobId` | write | Adds an appointment to the service job indicated by the service job identifier specified. |
| `services_rescheduleAppointmentForServiceJobByServiceJobId` | write | Reschedules an appointment for the service job indicated by the service job identifier specified. |
| `services_setAppointmentFulfillmentData` | write | Updates the appointment fulfillment data related to a given jobID and appointmentID. |
| `services_assignAppointmentResources` | write | Assigns new resource(s) or overwrite/update the existing one(s) to a service job appointment. |
| `services_cancelServiceJobByServiceJobId` | write | Cancels the service job indicated by the service job identifier specified. |
| `services_completeServiceJobByServiceJobId` | write | Completes the service job indicated by the service job identifier specified. |
| `services_getFixedSlotCapacity` | read | Provides capacity in fixed-size slots. |
| `services_getRangeSlotCapacity` | read | Provides capacity slots in a format similar to availability records. |
| `services_updateSchedule` | write | Update the schedule of the given resource. |
| `shipment-invoicing_getShipmentDetails` | read | Returns the shipment details required to issue an invoice for the specified shipment. |
| `shipment-invoicing_submitInvoice` | write | Submits a shipment invoice document for a given shipment. |
| `shipment-invoicing_getInvoiceStatus` | read | Returns the invoice status for the shipment you specify. |
| `shipping_getAccessPoints` | read | Returns a list of access points in proximity of input postal code. |
| `shipping_getCarrierAccountFormInputs` | read | This API will return a list of input schema required to register a shipper account with the carrier. |
| `shipping_getCarrierAccounts` | write | This API will return Get all carrier accounts for a merchant. |
| `shipping_linkCarrierAccount` | write | This API associates/links the specified carrier account with the merchant. |
| `shipping_unlinkCarrierAccount` | write | This API Unlink the specified carrier account with the merchant. |
| `shipping_createClaim` | write | This API will be used to create claim for single eligible shipment. |
| `shipping_generateCollectionForm` | write | This API Call to generate the collection form. |
| `shipping_getCollectionFormHistory` | write | This API Call to get the history of the previously generated collection forms. |
| `shipping_getCollectionForm` | read | This API reprint a collection form. |
| `shipping_submitNdrFeedback` | write | This API submits the NDR (Non-delivery Report) Feedback for any eligible shipment. |
| `shipping_oneClickShipment` | write | Purchases a shipping service identifier and returns purchase-related details and documents. |
| `shipping_purchaseShipment` | write | Purchases a shipping service and returns purchase related details and documents. |
| `shipping_getAdditionalInputs` | read | Returns the JSON schema to use for providing additional inputs when needed to purchase a shipping offering. |
| `shipping_directPurchaseShipment` | write | Purchases the shipping service for a shipment using the best fit service offering. |
| `shipping_getRates` | read | Returns the available shipping service offerings. |
| `shipping_cancelShipment` | write | Cancels a purchased shipment. |
| `shipping_getShipmentDocuments` | read | Returns the shipping documents associated with a package in a shipment. |
| `shipping_getTracking` | read | Returns tracking information for a purchased shipment. |
| `shipping_getUnmanifestedShipments` | write | This API Get all unmanifested carriers with shipment locations. |
| `shipping-legacy_getAccount` | read | Verify if the current account is valid. |
| `shipping-legacy_purchaseShipment` | write | Purchase shipping labels. |
| `shipping-legacy_getRates` | read | Get service rates. |
| `shipping-legacy_createShipment` | write | Create a new shipment. |
| `shipping-legacy_getShipment` | read | Return the entire shipment object for the shipmentId. |
| `shipping-legacy_cancelShipment` | write | Cancel a shipment by the given shipmentId. |
| `shipping-legacy_retrieveShippingLabel` | read | Retrieve shipping label based on the shipment id and tracking id. |
| `shipping-legacy_purchaseLabels` | write | Purchase shipping labels based on a given rate. |
| `shipping-legacy_getTrackingInformation` | read | Return the tracking information of a shipment. |
| `solicitations_getSolicitationActionsForOrder` | read | Returns a list of solicitation types that are available for an order that you specify. |
| `solicitations_createProductReviewAndSellerFeedbackSolicitation` | write | Sends a solicitation to a buyer asking for seller feedback and a product review for the specified order. |
| `supply-sources_getSupplySources` | read | The path to retrieve paginated supply sources. |
| `supply-sources_createSupplySource` | write | Create a new supply source. |
| `supply-sources_archiveSupplySource` | write | Archive a supply source, making it inactive. |
| `supply-sources_getSupplySource` | read | Retrieve a supply source. |
| `supply-sources_updateSupplySource` | write | Update the configuration and capabilities of a supply source. |
| `supply-sources_updateSupplySourceStatus` | write | Update the status of a supply source. |
| `support-2025-02-01_listCases` | read | Retrieve support cases for a selling partner. |
| `support-2025-02-01_getCase` | read | Retrieve a specific support case. |
| `support-2025-02-01_listContacts` | read | Retrieve contacts for a specific support case. |
| `tokens_createRestrictedDataToken` | write | Returns a Restricted Data Token (RDT) for one or more restricted resources that you specify. |
| `tracking-2026-01-30_getShipmentTracking` | read | Returns tracking information for a shipment. |
| `transfers_getPaymentMethods` | read | Returns the list of payment methods for the seller, which can be filtered by method type. |
| `transfers_listPayouts` | read | Retrieve a list of payouts for the selling partner's account. |
| `transfers_initiatePayout` | write | Initiates an on-demand payout to the seller's default deposit method in Seller Central for the given marketplaceId and accountType, if eligible. |
| `transfers_listExpectedPayouts` | read | Returns the upcoming expected payouts from Amazon associated with a partner's account for the specified parameters. |
| `uploads_createUploadDestinationForResource` | write | Creates an upload destination, returning the information required to upload a file to the destination and to programmatically access the file. |
| `vehicles_getVehicles` | read | Get the latest collection of vehicles |

</details>

## Set up your client
- [Activepieces Run Agent: Connect a Private MCP Server](https://www.kuudo.com/docs/quick-start/activepieces/)
- [Google Antigravity MCP Setup for Amazon Accounts](https://www.kuudo.com/docs/quick-start/antigravity/)
- [ChatGPT Skills: Create, Test and Share a Workflow](https://www.kuudo.com/docs/quick-start/chatgpt-skills/)
- [Connect Your Amazon Accounts to ChatGPT](https://www.kuudo.com/docs/quick-start/chatgpt/)
- [Connect Your Amazon Accounts to Claude](https://www.kuudo.com/docs/quick-start/claude-ai/)
- [How to Use Claude Skills on the Web and Desktop](https://www.kuudo.com/docs/quick-start/claude-app-skills/)
- [Claude Code MCP for Amazon Seller, Vendor and Ads](https://www.kuudo.com/docs/quick-start/claude-code-mcp/)
- [Connect Claude Cowork to Amazon Ads and Seller Data](https://www.kuudo.com/docs/quick-start/claude-cowork-amazon/)
- [Create and Install Claude Code Skills](https://www.kuudo.com/docs/quick-start/claude-skills/)
- [Install Codex Skills for a Project or User](https://www.kuudo.com/docs/quick-start/codex-skills/)
- [Codex MCP Setup for Amazon Data in the CLI and IDE](https://www.kuudo.com/docs/quick-start/codex/)
- [Cursor MCP Setup for Amazon Tools in mcp.json](https://www.kuudo.com/docs/quick-start/cursor/)
- [Grok Bot MCP Setup for Kuudo](https://www.kuudo.com/docs/quick-start/grok-bot/)
- [Hermes Agent MCP Setup for a Private Server](https://www.kuudo.com/docs/quick-start/hermes/)
- [How to Connect Amazon Ads to ChatGPT](https://www.kuudo.com/docs/quick-start/how-to-connect-amazon-ads-to-chatgpt/)
- [How to Connect Amazon Ads to Claude](https://www.kuudo.com/docs/quick-start/how-to-connect-amazon-ads-to-claude/)
- [How to Connect Amazon Seller Central to ChatGPT](https://www.kuudo.com/docs/quick-start/how-to-connect-amazon-seller-central-to-chatgpt/)
- [How to Connect Amazon Seller Central to Claude](https://www.kuudo.com/docs/quick-start/how-to-connect-amazon-seller-central-to-claude/)
- [How to Connect Amazon Vendor Central to ChatGPT](https://www.kuudo.com/docs/quick-start/how-to-connect-amazon-vendor-central-to-chatgpt/)
- [How to Connect Amazon Vendor Central to Claude](https://www.kuudo.com/docs/quick-start/how-to-connect-amazon-vendor-central-to-claude/)
- [Lovable MCP Setup for Amazon Data](https://www.kuudo.com/docs/quick-start/lovable/)
- [Meta Muse MCP Setup for Kuudo](https://www.kuudo.com/docs/quick-start/meta-muse/)
- [n8n MCP Client Tool Setup for Amazon Ads](https://www.kuudo.com/docs/quick-start/n8n/)
- [Connect NanoClaw to a Private MCP Server](https://www.kuudo.com/docs/quick-start/nanoclaw/)
- [Connect the OpenAI Responses API to Amazon MCP](https://www.kuudo.com/docs/quick-start/openai-api/)
- [OpenClaw MCP Setup for a Private Amazon Server](https://www.kuudo.com/docs/quick-start/openclaw/)
- [Connect Perplexity MCP to Amazon Accounts](https://www.kuudo.com/docs/quick-start/perplexity/)

## Playbooks

Operator guides grounded in Amazon's own documentation, each with the artifact the agent produces:
- [Create an Amazon Multi-Channel Fulfillment Order](https://www.kuudo.com/guides/seller-multi-channel-fulfillment/)
- [Amazon A+ Content API for Publishing with Iris](https://www.kuudo.com/guides/amazon-a-plus-content-api/)
- [Amazon Warehousing and Distribution API for Agents](https://www.kuudo.com/guides/amazon-warehousing-and-distribution-api/)
- [Amazon Replenishment API for Subscribe & Save](https://www.kuudo.com/guides/amazon-replenishment-api/)
- [Analyze Amazon SQP with ChatGPT or Claude](https://www.kuudo.com/guides/amazon-sqp-chatgpt-claude/)
- [What Is Amazon A+ Content? Types, Rules and Setup](https://www.kuudo.com/guides/amazon-a-plus-content/)
- [Amazon Settlement Report: Reconcile Seller Payouts](https://www.kuudo.com/guides/amazon-settlement-report/)
- [Amazon Style Keywords: Choose the Right Field](https://www.kuudo.com/guides/amazon-style-keywords/)
- [Amazon FBA Restock: Check the Arrival Gap](https://www.kuudo.com/guides/amazon-fba-restock/)
- [How to Report Counterfeit Products on Amazon](https://www.kuudo.com/guides/seller-brand-ip-violation-reporting/)
- [Buy Box Win Rate: What Actually Moves It](https://www.kuudo.com/guides/seller-buy-box-win-rate-optimization/)
- [Amazon Listing Hijack: Detect It and Remove the Seller](https://www.kuudo.com/guides/amazon-listing-hijack/)
- [Amazon Listing Optimization: What to Fix First](https://www.kuudo.com/guides/amazon-listing-optimization/)
- [Amazon FBA Reserved Inventory: The 3 Real Reasons](https://www.kuudo.com/guides/seller-fba-reserved-inventory/)
- [Amazon Reimbursement Audit: Check FBA Claims](https://www.kuudo.com/guides/seller-fba-reimbursement-audit/)
- [Amazon Listing Suppressed: Diagnose the Cause](https://www.kuudo.com/guides/seller-listing-suppression-diagnosis/)
- [Amazon Buy Box Eligibility: Recover the Offer](https://www.kuudo.com/guides/seller-buy-box-eligibility-recovery/)
- [Amazon FBA Inventory Health: Capacity and Fees](https://www.kuudo.com/guides/seller-fba-inventory-health-post-2024/)
- [Amazon Trademark Already Enrolled: Request Access](https://www.kuudo.com/guides/seller-brand-registry-trademark-conflict/)
- [How to Create Amazon Listing Images From Photos](https://www.kuudo.com/guides/seller-listing-image-regeneration-seeded/)
- [Amazon FBM Order Reports vs the All Orders Report](https://www.kuudo.com/guides/seller-fbm-orders-reports/)
- [Amazon Listing Audit Checklist: Preview Every Patch](https://www.kuudo.com/guides/seller-listing-agentic-audit-to-patch/)

## How it compares
- [Agent Central Alternative for Amazon MCP](https://www.kuudo.com/compare/kuudo-vs-agentcentral/)
- [Pixii Alternative for Amazon Listing Images](https://www.kuudo.com/compare/kuudo-vs-pixii/)
- [Best Amazon PPC Software and Automation Tools](https://www.kuudo.com/compare/amazon-ppc-software/)

## Reads, writes, approvals

Read tools are safe to call freely. Write tools are guarded and can require approval before anything changes on Amazon. The full read-versus-write split is documented at https://www.kuudo.com/docs/mcp-reference/amazon-sp-tools/.

## Kuudo

- Website: https://www.kuudo.com/
- Docs: https://www.kuudo.com/docs/
- Guides: https://www.kuudo.com/guides/
- Community, bugs, and questions: https://github.com/KuudoAI/community
- Roadmap: https://github.com/orgs/KuudoAI/projects
- Machine-readable: https://www.kuudo.com/llms.txt · https://www.kuudo.com/pricing.md

Generated from KuudoAI/marketing. Do not edit by hand; changes are overwritten on the next sync.
