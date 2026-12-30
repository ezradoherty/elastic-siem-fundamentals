# SIEM fundamentals with the Elastic Stack

University coursework in a controlled lab environment. I practiced SIEM fundamentals: exploring Windows logs, writing KQL queries and building dashboards.

## Dashboard

![Kibana dashboard with an event timeline and top destination IPs](dashboard-full.png)

Events over time and top destination IPs, starting September 14, 2026. Routine multicast DNS traffic (224.0.0.251 and ff02::fb) makes up over half of the destinations.

## Event codes

![Kibana Lens chart of the top 15 event codes](event-codes.png)

The 15 most frequent event codes in the Windows event logs (Winlogbeat), charted in Kibana Lens.

## Queries and filters

Kibana Query Language (KQL) against the `winlogbeat-*` index pattern, September 14 to 18, 2026.

| Discover search | Hits | What it does |
|---|---|---|
| `4104` | 13,441 | Free-text search for PowerShell script-block events |
| `event.code: "4104"` | 13,241 | Matches the event code field only |

The free-text search also matches "4104" in other fields, so the field-scoped query is more precise.

![Discover search for event.code 4104 with 13,241 hits](search-event-code-4104.png)

Field-scoped search: `event.code: "4104"`.

![Discover free-text search for 4104 with 13,441 hits](search-free-text-4104.png)

Free-text search: `4104`.

Lens settings for the event-code ranking:

| Setting | Value |
|---|---|
| Chart | Bar vertical stacked |
| Horizontal axis | Top 15 values of `event.code` |
| Rank by | Count of records, descending |
| Group other values as "Other" | Off |
| Vertical axis | Count of records |

## Tools

Elastic Stack 7.17, Kibana Discover, dashboards and Lens, KQL, Winlogbeat.
