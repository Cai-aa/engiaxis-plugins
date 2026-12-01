---
name: cad-connector
description: Parametric CAD modeling and verification rules for SolidWorks, CATIA V5, UG / Siemens NX, Creo Parametric, and EPLAN connected via EngiAxis Connector.
---

# CAD Connector Workflow (SolidWorks / CATIA V5 / Siemens NX / Creo Parametric / EPLAN)

1. Always inspect the active document, units, and feature tree before modifying geometry.
2. Follow right-hand Z-up millimeter conventions unless the target document specifies another unit system (remember SolidWorks COM APIs often operate in meters internally: `0.001 m = 1 mm`).
3. Build features in stable topological order: primary base solid -> datum bosses/cuts -> patterns -> fillets and chamfers last.
4. Keep `NX_MCP_ALLOW_EXECUTE=0` for Siemens NX unless arbitrary NXOpen execution is explicitly authorized.
5. For Creo Parametric (Creo MCP v0.8.0, CREOSON on `127.0.0.1:9056` + optional native Toolkit), start with `creo_session_health`, `creo_session_capabilities`, and `creo_session_active_model`; read back existing dimensions via `creo_inspect_dimensions` and pass `expected_value` to `creo_edit_dimension` / `creo_edit_dimension_batch`, regenerate, and verify before calling `creo_document_save`. For native Toolkit modeling, wait for `creo_inspect_native_connection` (`connected: true`) before `creo_build_submit`, poll `creo_build_job` (`verified_reopen`), query IDs via `creo_build_reference_index`, and deliver verified outputs with `creo_build_deliver` or `creo_build_deliver_export`.
6. Verify bounding-box dimensions, body count, and STEP/STL exports deterministically before reporting completion.
