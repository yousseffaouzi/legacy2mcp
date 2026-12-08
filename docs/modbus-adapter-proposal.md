# Read-only Modbus TCP adapter — proposal for OWASP #112

Status: draft for maintainer review, not an accepted implementation.
Upstream issue: https://github.com/OWASP/legacy2mcp/issues/112
Baseline: eceef3cd903fafe9ae86f50bbbda287d03356a60

## Scope

Expose a named, fixed measurement per MCP tool. The server owns schema validation,
authorization and audit logging. The adapter owns the Modbus protocol and decoding.
No physical hardware is needed for qualification. Never implement write function
codes in this version, even when an operator attempts to enable writes.

## Proposed configuration (subject to maintainer approval)

```yaml
adapters:
  - id: meter
    type: modbus_tcp
    config:
      host: 127.0.0.1
      port: 15020
      timeout_seconds: 3
      allow_write_operations: false
      measurements:
        - name: voltage
          description: Read simulated voltage
          device_id: 1
          address: 0
          kind: input
          data_type: float32
          word_order: big
          scale: 1.0
          units: V
        - name: ready
          device_id: 1
          address: 0
          kind: discrete
          data_type: bool
```

The sample addresses are synthetic and do not describe any vendor device.
Addresses are zero-based protocol offsets. Device IDs 1–247 are proposed for
v1 (no broadcast). Each measurement fixes its address, device ID and count;
tool callers cannot override them. Use FC1 (coil), FC2 (discrete), FC3 (holding)
or FC4 (input). Bit reads require bool; register reads allow int16, uint16,
int32, uint32 and float32. Multi-register word order is explicit, with standard
big-endian bytes within each register. Apply finite scaling only to numeric
values; reject nonfinite decoded results. Validate register width and end address,
unique names, finite timeout, port bounds and incompatible options. Reject unknown
configuration fields and allow_write_operations: true. Proposed names and type
identifier are not final.

## Tool contract

- Tool name: meter_read_voltage, using the existing adapter ID prefix.
- Input schema: object with empty properties and additionalProperties: false.
- Output example: {"value": 230.1, "units": "V"}.
- Metadata: adapter_type and side_effect: read.
- Only configured endpoint, unit IDs, addresses and read operation types are used.
- Reject unknown tools and unexpected arguments before network I/O, including
  direct adapter invocations. No raw Modbus packets, register ranges or write APIs.
- Return sanitized AdapterError on connection failure, timeout, protocol exception,
  malformed or short response, or nonfinite values. Do not expose raw backend errors.
- Lazy optional PyModbus import; ensure connection cleanup on every failure.
- Modbus TCP does not itself provide authentication or encryption. Keep simulator
  on loopback; deployment requires an authorized network and appropriate isolation.
  No live equipment writes or production connectivity are in scope.

## Implementation map

1. src/legacy2mcp/config.py: strict settings models, AdapterConfig type/accessor.
2. src/legacy2mcp/adapters/modbus_adapter.py: BaseAdapter implementation, decoder,
   explicit read dispatch and cleanup. Use async client or appropriately offloaded
   sync I/O; verify the supported PyModbus API against its actual release.
3. src/legacy2mcp/server.py: build_adapter registration.
4. pyproject.toml: optional modbus extra and test dependency strategy compatible
   with upstream Python 3.10–3.12 CI.
5. tests/test_modbus_adapter.py: unit tests and offline loopback simulator.
6. tests/test_end_to_end.py or dedicated end-to-end fixture: server call and audit.
7. docs/configuration.md, docs/security.md, examples/modbus/config.template.yaml,
   CHANGELOG.md: required documentation.

## Acceptance matrix

| Check | Evidence required |
|---|---|
| Discovery | Exact names, no writes, strict schemas |
| Config rejection | Duplicate names, malformed fields, invalid ranges/types, write flag |
| Authorization | Unknown tools, address overrides, device overrides rejected before I/O |
| Wire behavior | Simulator receives only the configured read FC, unit ID, count and address |
| Decode | Signed/unsigned values, float32, both word orders, bits, scaling, invalid response |
| Failure | Timeout, failed connect, exception PDU, malformed data and cleanup |
| Audit | Real server call produces expected audit event; role restrictions preserved |
| Optional extra | Core import works without PyModbus; missing dependency has clear error |
| Regression | ruff check .; pytest tests/ -q; supported Python matrix |

## Evidence and gates

An independent exploratory contract prototype using an injected fake transport
was rerun locally on 2026-12-08: 18 tests passed. This is not evidence for real
PyModbus, the upstream server or simulator. No upstream runtime code is modified
by this proposal. The current execution environment lacks PyModbus, MCP and Zeep
and cannot resolve github.com for cloning or dependency installation; full
qualification requires a suitable development environment.

- Gate A: maintainer confirms issue claim and proposed configuration.
- Gate B: integrate source on a feature branch and qualify simulator and audit.
- Gate C: independently review diff and regression evidence.
- Gate D: submit upstream PR with accurate limitations and test evidence.
