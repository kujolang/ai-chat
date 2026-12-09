# Context budget performance

The budgeter measures the fixed tool schema and framing bytes once per request. It still measures changing messages and checks the exact provider-request byte limit as before.

On Intel macOS with Node 22.23.5, seven alternating runs compacted a 143-message synthetic transcript with 60 schemas. The model-budget median fell from 627.41 ms to 501.79 ms, a 20.0% reduction. With a configured provider byte limit, the median fell from 578.50 ms to 457.96 ms, a 20.8% reduction. Reports and outgoing messages matched in both cases. All 31 context, receipt and continuity tests passed locally.
