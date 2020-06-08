# Introduction 

RudderStack is an open-source, enterprise-ready Segment alternative written in Go. It is a platform for collecting, storing and routing customer event data to dozens of tools. 

RudderStack runs as a single Go binary with PostgreSQL as the only external dependency. It also needs the destination-specific (e.g. Google Analytics, Amplitude,etc.) transformation code, which is essentially Node.js scripts.

This wiki contains some additional useful information about RudderStack and its functionalities.

# Useful Links

- [RudderStack Architecture](https://github.com/rudderlabs/rudder-server/wiki/RudderStack-Architecture)
- [RudderStack Setup Instructions](https://docs.rudderstack.com/administrators-guide/installing-and-setting-up-rudderstack)
- [RudderStack Client SDKs](https://github.com/rudderlabs/rudder-server/wiki/RudderStack-Client-SDKs)
- [RudderStack Config Generator](https://github.com/rudderlabs/rudder-server/wiki/RudderStack-Config-Generator)
- [Data Modeling using RudderStack and DBT](https://github.com/rudderlabs/rudder-server/wiki/Data-Modeling-using-RudderStack-and-DBT)
  - [Identity Resolution using DBT and RudderStack](https://github.com/rudderlabs/dbt-id-resolution)
  - [Events Registry using DBT and RudderStack](https://github.com/rudderlabs/dbt-events-registry)
  - [Customer Journey Analysis using DBT and RudderStack](https://github.com/rudderlabs/dbt-customer-journey-analysis)
  - [Sessionization using DBT and RudderStack](https://github.com/rudderlabs/dbt-sessionization)
- [Looker Integration for RudderStack](https://github.com/rudderlabs/looker-snowflake-webapp)
- [RudderStack Telemetry](https://github.com/rudderlabs/rudder-server/wiki/RudderStack-Telemetry)
- [Other Useful RudderStack Documentation](https://docs.rudderstack.com/)