# Scenario format

How to write golden scenarios as data, run them, and fake the named boundaries. Examples are TypeScript with Node's built-in `http` and a generic test runner (`describe`/`it`/`expect`); the shape carries to any language.

## The table

One table per area (one public operation or a small group). Write it first; a reviewer reads it as the spec.

| ID | Name | Given | When | Then | Requirement |
|----|------|-------|------|------|-------------|
| ORD-001 | Places an order for an in-stock item | Item `A` stock 3; payment vendor returns `200 approved` | `POST /orders {item: A, qty: 1}` | `201`, body `{status: "placed"}`; vendor received amount 1000 | R-3.1 |
| ORD-002 | Rejects quantity above the stated maximum | Item `A` stock 100 | `POST /orders {item: A, qty: 11}` | `422`, `{reason: "qty_above_max"}`; vendor received nothing | R-3.4 (max 10) |
| ORD-003 | Accepts the maximum quantity | Item `A` stock 100 | `POST /orders {item: A, qty: 10}` | `201`, `{status: "placed"}` | R-3.4 |
| ORD-004 | Reports vendor timeout as retryable | Vendor delays 2 s; timeout set to 200 ms | `POST /orders {item: A, qty: 1}` | `503`, `{reason: "payment_timeout"}`; no order stored | R-3.7 |
| ORD-005 | Stock write fails after a successful read | Store: `reserveStock` fails, reads succeed | `POST /orders {item: A, qty: 1}` | `503`, `{reason: "store_unavailable"}`; vendor received nothing | R-3.8 |

Rules for the table:

- **ID** is stable: never renumber, retire an ID with its row.
- **Name** is a plain sentence a non-author understands.
- **Then** is one exact outcome (rule 6): outcome code, public shape, audit record, what the vendor received.
- **Requirement** points to the spec line the row proves. A row with no requirement is either a missing spec line or a test of implementation.

## Runner sketch

Rows are data; one small runner per area turns them into tests. The runner imports only the public client, the fakes and the fixtures.

```ts
// golden/orders/orders.scenarios.ts
// Every row goes through the public HTTP API; no internal module is imported.
import { startSystem, type SystemHandle } from "../harness/system";     // starts the built artefact as a process
import { scriptedVendor, type VendorScript } from "../harness/vendor";
import { storeFake, type StoreFaults } from "../harness/store";

type Scenario = {
  id: string;
  name: string;
  requirement: string;
  given: { vendor: VendorScript; storeFaults: StoreFaults; seed: Record<string, number> };
  when: { method: "POST" | "GET"; path: string; body: unknown };
  then: { status: number; body: Record<string, unknown>; vendorReceived: unknown[] };   // body: promised fields only
};

export const scenarios: Scenario[] = [
  {
    id: "ORD-002",
    name: "Rejects quantity above the stated maximum",
    requirement: "R-3.4",
    given: { vendor: { respond: { status: 200, body: { result: "approved" } } }, storeFaults: {}, seed: { A: 100 } },
    when: { method: "POST", path: "/orders", body: { item: "A", qty: 11 } },
    then: { status: 422, body: { reason: "qty_above_max" }, vendorReceived: [] },
  },
  // ...
];

// golden/orders/orders.golden.test.ts
describe("orders", () => {
  for (const s of scenarios) {
    it(`${s.id} ${s.name} [${s.requirement}]`, async () => {
      const vendor = await scriptedVendor(s.given.vendor);
      const store = await storeFake(s.given.seed, s.given.storeFaults);
      const system: SystemHandle = await startSystem({ VENDOR_URL: vendor.url, STORE_URL: store.url, PAYMENT_TIMEOUT_MS: "200" });
      try {
        const res = await fetch(system.url + s.when.path, {
          method: s.when.method,
          headers: { "content-type": "application/json", authorization: system.testToken },
          body: JSON.stringify(s.when.body),
        });
        expect(res.status).toBe(s.then.status);
        expect(await res.json()).toMatchObject(s.then.body);   // promised fields only (rule 7)
        expect(vendor.received()).toEqual(s.then.vendorReceived);
        expect(vendor.harnessErrors()).toEqual([]);
        expectNoSecrets([await system.logs(), JSON.stringify(vendor.received())], system.secrets); // rule 12, every row
      } finally {
        await Promise.all([system.stop(), vendor.close(), store.close()]);
      }
    });
  }
});
```

Notes:

- Start the system the way it runs (built artefact, real config loading), with timeouts and windows set short through configuration (rule 14). Starting once per area and resetting fakes per row is fine when start-up is slow.
- `then.body` lists the fields the spec promises, and the runner compares only those. Use whole-object equality only where the spec fixes the whole shape; otherwise a spec-valid rewrite that adds a field fails every row. `toMatchObject` tolerates extra object fields but still checks array order: where the spec leaves a list's order open, sort both sides before comparing, or assert `expect.arrayContaining(expected)` together with the length.
- `expectNoSecrets` scans every captured output (logs, responses, what vendors received) for the tokens and credentials the harness issued.
- For a library, the "system" is the package's index: import only from it, and the scenario's `when` is a call on its exported API.

## A scripted vendor as a real local HTTP server

A real server on an ephemeral port exercises the system's real HTTP client, timeouts, body parsing and connection handling. An interception library patches the client and hides exactly the faults that break in production.

```ts
// golden/harness/vendor.ts
import { createServer, type IncomingMessage, type ServerResponse } from "node:http";
import type { AddressInfo } from "node:net";

// The optional fields below are raw input shapes (how a row is written), allowed at the boundary.
export type VendorScript =
  | { respond: { status: number; body: unknown; headers?: Record<string, string>; delayMs?: number } }
  | { truncateAfterBytes: number; body: string }   // sends part of the body, then destroys the socket
  | { oversizedBytes: number }                     // body larger than the system's stated limit
  | { dropConnection: true };                      // closes the socket without a response

export async function scriptedVendor(script: VendorScript) {
  const received: unknown[] = [];
  const harnessErrors: string[] = [];
  const respond = async (req: IncomingMessage, res: ServerResponse) => {
    received.push({ method: req.method, path: req.url, body: await readJson(req) });
    if ("dropConnection" in script) return req.socket.destroy();
    if ("truncateAfterBytes" in script) {
      res.writeHead(200, { "content-length": String(Buffer.byteLength(script.body)) });
      res.write(Buffer.from(script.body).subarray(0, script.truncateAfterBytes));
      return req.socket.destroy();
    }
    if ("oversizedBytes" in script) {
      res.writeHead(200, { "content-type": "application/json" });
      return res.end("x".repeat(script.oversizedBytes));
    }
    const { status, body, headers = {}, delayMs = 0 } = script.respond;
    await new Promise((r) => setTimeout(r, delayMs));
    res.writeHead(status, { "content-type": "application/json", ...headers });
    res.end(JSON.stringify(body));
  };
  // A rejected handler must not become an unhandled rejection: record it, drop the socket, and fail the row.
  const server = createServer((req, res) => {
    respond(req, res).catch((error: unknown) => {
      harnessErrors.push(error instanceof Error ? error.name : "non-error rejection");
      req.socket.destroy();
    });
  });
  await new Promise<void>((r) => server.listen(0, "127.0.0.1", r));
  const { port } = server.address() as AddressInfo;
  return {
    url: `http://127.0.0.1:${port}`,
    received: () => received,          // observer for "vendor received X" and "never called"
    harnessErrors: () => harnessErrors, // the runner expects this to be empty on every row
    close: () => new Promise<void>((r) => server.close(() => r())),
  };
}

type ReceivedBody = { kind: "empty" } | { kind: "json"; value: unknown } | { kind: "not_json"; bytes: number };

async function readJson(req: IncomingMessage): Promise<ReceivedBody> {
  const chunks: Buffer[] = [];
  for await (const c of req) chunks.push(c as Buffer);
  const text = Buffer.concat(chunks).toString("utf8");
  if (text === "") return { kind: "empty" };
  try {
    return { kind: "json", value: JSON.parse(text) };
  } catch {
    return { kind: "not_json", bytes: Buffer.byteLength(text) };
  }
}
```

`vendorReceived` rows then name the body state: `{ method: "POST", path: "/charges", body: { kind: "json", value: { amount: 1000 } } }`.

Extend the script per need: a sequence of responses for retries and recovery, a redirect to a second server (whose own `received()` proves "redirect not followed"), or a slow stream whose `req.on("close")` proves the client stopped reading. Feed recorded vendor payloads in as `body`.

## A store fake that fails per operation

The fault switch is keyed by operation, so a write failing after a successful read is a row of its own. A single global "store down" switch is how a suite missed exactly that bug in the trial (see `evidence.md`).

Prefer a real container (database, cache) and inject faults at the network or with the engine's own tools (revoke a permission, lock a table, pause the container). When the dependency's interface (its port) is narrow, a fake of that interface is fine: a small server speaking the store's protocol for a system run as a process, or, for a library whose public API takes the store as a parameter, an object implementing that public interface. It replaces the dependency, never a class of your own:

```ts
// golden/harness/store.ts — stands in for the store, the boundary the spec names
export type StoreOperation = "getStock" | "reserveStock" | "saveOrder";
export type StoreFault = "fail" | { delayMs: number } | { failAfterCalls: number };
export type StoreFaults = Partial<Record<StoreOperation, StoreFault>>;
// When one operation reads several keys in a flow (settings, then history), key the fault by
// operation and key as well, so "the second read fails" is a row of its own.

export async function storeFake(seed: Record<string, number>, faults: StoreFaults) {
  // Serve the store's protocol (or its HTTP API) on an ephemeral port.
  // For each request: look up faults[operation]; "fail" returns the store's real error response,
  // delayMs sleeps past the system's timeout, failAfterCalls fails partway through a multi-step flow.
  // ...
}
```

Rows then name the fault exactly: `storeFaults: { reserveStock: "fail" }` (write fails after read succeeds), `storeFaults: { saveOrder: { failAfterCalls: 1 } }` (fails partway), and a recovery row where the fault clears between two calls.

Other languages: the same three pieces apply. In Go, `net/http/httptest.NewServer` is the scripted vendor; in Python, a `http.server` thread or an async server on port 0; in the JVM, an embedded server such as a mock web server bound to a real socket.
