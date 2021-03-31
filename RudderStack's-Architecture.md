RudderStack has two major components, namely:

- **Control Plane**: The control plane allows you to manage the configuration of your sources and destinations. There are two options for setting up the connections:

  - [Managed Control Plane](https://app.rudderlabs.com/signup?type=freetrial): This is the easiest way to manage your source and destination configurations.
  - [RudderStack Config Generator](https://github.com/rudderlabs/rudder-server/wiki/RudderStack-Config-Generator): RudderStack also allows you to manage your source and destination configurations without having to sign up and use our hosted services. **Please note that you cannot create transformations or Live Debugger with the RudderStack Config Generator**.

- **Data Plane**: This is the core engine that is responsible for:
  - Receiving and buffering the event data
  - Transforming the event data into the required destination format, and
  - Relaying it to the destination

For a detailed understanding of the RudderStack architecture, please check our [documentation](https://docs.rudderstack.com/get-started/rudderstack-architecture).

A high-level view of RudderStack's architecture is as shown:

![Architecture](https://user-images.githubusercontent.com/59817155/98810368-23fc1b00-2445-11eb-9519-025867b94de1.png)