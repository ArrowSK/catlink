# Experimental explicit supplemental dispensing

Development-only action catlink.fresh2_dispense_portions. Matches the Pet Nutrition adapter contract: explicit HA device ID, strict integer portions 1–5, response containing the same device_id, portions and status acknowledged. Response is not physical confirmation.

Uses the existing device control lock, fresh detail, enabled Scheduled mode, explicit idle/error-free status and at least one enabled native meal from the timing endpoint. The existing opt-in and device registry resolution remain mandatory. A single existing foodOut POST is issued, without altering manual portion settings, mode or schedules. Existing button behaviour is unchanged. No retries. These are conservative preconditions, not proof of offline fallback adequacy, daily accounting, schedule identity or absence of external races. The caller must implement those gates, durable reservations and independent reconciliation. The action does not itself enforce a daily nutritional limit. Do not expose it to unattended automation until the full controller has passed release gates.

No hardware calls in tests. Real response types, IDLE semantics, timing rows, HA service response registration, offline operation, app concurrency and physical dispensing remain to be verified separately. No production deployment.
