# Known limitations

- Delivery sends no external notification. A client must call the delivery endpoint.
- A short acknowledgement from another speaker ends the target's turn and its batch.
- A dropped transcription stream ends capture. Speech until the next Start is lost, and that Start creates a new case.
- Discovery requires every topic that preceded each conflict, so with few conversations a coincidental topic can block a match. Evidence uses only earlier batches and is missed when the pattern's last topic and the attack share a batch.
- Decisions use the first speaker labels. Later corrections are stored but do not revise completed decisions.
- Batch closure and one sequential worker delay recommendations. Replay mid-conversation p95 is 11.82 s, and backlog grows above about 2.1 assessments per second in the tested workload.
- The model recommends interventions in victim distress and caring confrontation where silence is expected. Agreement on replay labels does not establish helpful feedback in real conversations.
- Assessment failures other than provider HTTP 400/422 responses retry without backoff or an attempt limit. Rejected batches advance progress without an assessment. Readiness does not check provider availability or backlog.
- Model scores and the 0.7 selection threshold are not calibrated accuracy claims.
- The server has no authentication or per-case access control, and any local process can read or change any case.
- Speech, scores, and logs are stored unencrypted with default file permissions. There is no retention limit or delete operation.
