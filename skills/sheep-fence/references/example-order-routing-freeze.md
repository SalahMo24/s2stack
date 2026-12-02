# Example: order routing and a read-only freeze

An illustrative case built to carry the lessons the rules come from.

## Setup

- A web store has **direct customers**, who sign up on the site, and **marketplace customers**,
  created through a partner integration and stored in their own table. Both get a customer id of
  the same shape, a prefixed string such as `cus_8f3k2…`, and call the same order endpoints:
  create cart, add payment method, place order.
- Orders are moving from a **legacy order module** to a **new order service**. A router in the API
  layer decides where each call goes.

## Two changes in the same window

1. **A routing flag.** `orders.new-service-for-direct` was meant to send direct customers to the new
   service. The router tested the id's shape, not its source:

   ```ts
   function routeOrderCall(customerId: string, flags: Flags): Backend {
     if (flags.isOn("orders.new-service-for-direct") && customerId.startsWith("cus_")) {
       return "new-order-service"; // marketplace ids carry the same prefix
     }
     return "legacy-orders";
   }
   ```

   The new service knows direct customers only, so marketplace customers got "customer not found"
   at place order.
2. **A data migration** set the legacy order tables read-only, because ownership was moving to the
   new service.

The first fix sent marketplace ids back to the legacy module. Routing was then right, but the
legacy module could no longer write, so marketplace orders still failed. Each change was planned and
reviewed on its own, and neither plan listed the marketplace order journey.

## Rows that catch both

Decision: order-endpoint routing, flag off → on.

| Population | How it reaches the decision | Input shape and source | Before | After | Journey end reached? | Intended? |
| --- | --- | --- | --- | --- | --- | --- |
| Direct customer | id from site sign-up | `cus_…` id, direct customer table | legacy | new | yes | yes |
| Guest buyer | session token | opaque token | legacy | legacy | yes | yes |
| **Marketplace customer** | **id from the partner integration** | **`cus_…` id, marketplace customer table** | **legacy** | **new, which cannot find it** | **no** | **no** |

Path switched off (dimension 7): legacy writes to the order tables.

| Flow still landing on the legacy module | Reaches a frozen write? |
| --- | --- |
| **Marketplace orders (before the flag, and after the routing fix)** | **yes: order and payment-method writes** |

Concurrent changes (dimension 13): the routing flag and the migration both touch the marketplace
order journey, so its fence check runs with both live.

## Fence journey

| ID | Journey | Shared surface | Check |
| --- | --- | --- | --- |
| F1 | Marketplace customer places an order and it is recorded | router branch + `cus_…` id shape; legacy read-only freeze | End-to-end order in staging with a real marketplace-issued id, flag on and freeze on, asserting the order is recorded and visible in the customer's order history |

A check that only asserted "marketplace id routed to the legacy module" would have passed after the
first fix and missed the freeze. The check has to reach the end of the journey.

## The lesson behind four rules

Tried on a case like this one, a first draft of this method found the shape check and flagged
`cus_…` ids moving backend, but split populations by client version. Its check used a direct
customer's id, so it would have passed. Four rules come from that miss and from the freeze: one row
per variant, list every source of a shape, the check uses the protected population's input, and
check the journey to its end.
