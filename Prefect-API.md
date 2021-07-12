Snippets working with the Prefect GraphQL API


Get latest flow versions by project name
```gql
query getFlowsForProject($project: String!){
  project(where: { name: { _ilike: $project} }) {
    flows(distinct_on: name, order_by: {name: asc, version: desc}) {
      name
      description
      parameters
      id
    }
  }
}
```

```json
{
  "project": "dufour"
}
```

Trigger a flow based on flow id, including parameters

```gql
mutation ($payload: create_flow_run_input!) {
  create_flow_run(input: $payload) {
    id
  }
}
```

```json
{
  "payload": {
    "flow_id": "<FLOWID>",
    "parameters": {"NAME":"Zürich"},
    "idempotency_key": "<uniquekeytorunarequestonlyonce>"
  }
}
```