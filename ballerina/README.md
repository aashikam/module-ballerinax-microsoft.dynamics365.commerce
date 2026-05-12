## Overview

Microsoft Dynamics 365 Commerce is Microsoft's unified retail and commerce application covering point-of-sale, e-commerce, merchandising, pricing, and store operations. The Dynamics 365 Commerce connector enables integration with the Commerce OData REST API, providing programmatic access to retail stores, channels, assortments, prices and discounts, promotions, loyalty programs, rebates, payment methods, and commerce headquarters parameters.

### Key Features

- Retail store, channel, and terminal master-data (list, read, create, update, delete)
- Product assortments and catalog hierarchies
- Pricing groups, discounts, and promotion campaigns
- Loyalty programs and rebate management
- POS payment methods and card types
- Retail sales and transaction headers
- Commerce fiscal integration records
- Cross-company queries spanning multiple legal entities (`dataAreaId`)
- OAuth 2.0 client-credentials and bearer-token authentication against Microsoft Entra ID (Azure AD)

## Setup

Microsoft Dynamics 365 Commerce is protected by Microsoft Entra ID (Azure AD). Acquire an access token via the client-credentials flow (or pass one in directly via a bearer-token config) and point the client at your tenant's `/data` endpoint.

## Quickstart

The connector is composed of per-domain submodules sharing a single `common:Connection`.
Import `common` to build the shared transport, then import whichever domain submodule you need.

```ballerina
import ballerinax/microsoft.dynamics365.commerce.common;
import ballerinax/microsoft.dynamics365.commerce.retail;

public function main() returns error? {
    common:Connection conn = check new (
        config = {
            auth: {
                tokenUrl: "https://login.microsoftonline.com/<tenant-id>/oauth2/v2.0/token",
                clientId: "<client-id>",
                clientSecret: "<client-secret>",
                scopes: ["https://<tenant>.operations.dynamics.com/.default"]
            }
        },
        serviceUrl = "https://<tenant>.operations.dynamics.com/data"
    );

    retail:Client r = check new (conn);
    retail:RetailStoresCollection stores = check r->listRetailStores(queries = {top: 5});
}
```

## Examples

Runnable examples live in [`examples/`](../examples) at the repository root. They use the bundled mock server so they can run without a live tenant.
