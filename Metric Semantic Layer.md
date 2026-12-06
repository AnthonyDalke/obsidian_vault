# Metric Semantic Layer

- Article from Lyft engineering blog
- Houses both natural language descriptions and authoritative SQL metric calculations
- Implemented as a Python package

## Metric definitions

See [Data Modeling for Analytics Engineers](Data%20Modeling%20for%20Analytics%20Engineers.md) for the upstream modeling decisions behind metric definitions.

- Key components
	- YAML config file defining:
		- Operational owner (group)
		- Data sources (table name)
		- Jinja SQL for view
		- Time attribute and granularity
		- Dimension list (name and definition)
		- Metric list (name, description, type, owner, and agg function)

## Querying and consumption

See [MCP for Data Engineers](MCP%20for%20Data%20Engineers.md) for the host, client, and server roles behind agent access to resources and tools such as a metrics service.

- API for metadata
- "Query builder"
- Data stored in a lakehouse (e.g., Trino, Redshift, Clickhouse)
- Downstream consumption comes from a metric query UI, dashboards, ML models, data catalogs, and DQ monitoring tools
- A metrics MCP facilitates use by AI agents and skills
- Call metrics defined in the layer with Python functions
- Metrics should get used in at least two places to warrant inclusion in the semantic layer

## Ownership

See [The Case for a Semantic Layer (MIT)](The%20Case%20for%20a%20Semantic%20Layer%20%28MIT%29.md) for a broader perspective on governance.

- Ownership falls to both a business and operational owner
	- Should consist of teams, not individuals
	- The business owner determines definitions and usage guidelines
	- The operational owner ensures a steady supply of data for metrics
	- Both sides need to weigh in on changes
