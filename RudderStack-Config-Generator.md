RudderStack has two components - the **Control Plane** and the **Data Plane**. The Data Plane reliably delivers your event data, while the Control Plane manages the configuration of your sources and destinations.

The easiest way to manage these configurations is through RudderStack's [Hosted Control Plane](https://app.rudderstack.com/). It is free, requires no setup, and allows you to send events without any limitation.

You can also use the **RudderStack Config Generator** if you wish to manage the source and destination configurations locally, by exporting to or importing them from a JSON file.

## Setup
Follow the instructions below to start the RudderStack Config Generator.
- Clone [RudderStack Control Plane Lite](https://github.com/rudderlabs/config-generator) repository.

  ```$ git clone https://github.com/rudderlabs/config-generator.git```

- Navigate to Config Generator directory.
 
- Install dependencies using npm. Please make sure that [Node.js 10.6](https://nodejs.org/en/download/) and npm are installed.

  ```$ npm install```

- Start the RudderStack Config Generator

  ```$ npm start```

Note: The RudderStack Config Generator starts on the port 3000 i.e. [http://localhost:3000]().

On a successful setup, you should see the following:

![Config Generator Successful Setup](https://camo.githubusercontent.com/a7e257d4e2288279f124eb8ece6b58727c9000e2/68747470733a2f2f626c6f627363646e2e676974626f6f6b2e636f6d2f76302f622f676974626f6f6b2d32383432372e61707073706f742e636f6d2f6f2f6173736574732532462d4c71353836464f5174666a4a504b62643031572532462d4d304c69644f566b6c484f6b4c5945756c53342532462d4d304d33667a7972622d5548694e4247376a3025324653637265656e73686f74253230323032302d30322d3138253230617425323031322e32302e3537253230504d2e706e673f616c743d6d6564696126746f6b656e3d61336632346164382d666537322d346665642d383935332d386534633739306636636664)

## Exporting Workspace Configuration

After adding the required sources and destinations, you can export your workspace configuration. This workspace config is required by the RudderStack Server. To learn more about adding sources and destinations in RudderStack, refer to our documentation on [Adding a Source and Destination in RudderStack](https://docs.rudderstack.com/how-to-guides/adding-source-and-destination-rudderstack).

To export the workspace configuration, click on the `EXPORT` button present at the right top of the Connections page. Keep a note of the downloaded workspace configuration file location.

## Start RudderStack With The Exported Workspace Config File
For RudderStack to pick up the exported workspace config file, please follow the steps below:

If you are running [RudderStack on Docker](https://docs.rudderstack.com/get-started/installing-and-setting-up-rudderstack/docker):
- Open `rudder-docker.yml`.
- Uncomment the `volumes` section under the `backend` service. Replace `<absolute_path_to_workspace_config>` with the absolute path of the downloaded workspace configuration file location.
- In the `environment` section under `backend` service, uncomment the environment variable `RSERVER_BACKEND_CONFIG_CONFIG_FROM_FILE=true`.

For a [Native RudderStack Installation](https://docs.rudderstack.com/get-started/installing-and-setting-up-rudderstack/native-installation):
- Open `.env` file. 
- Add `RSERVER_BACKEND_CONFIG_CONFIG_FROM_FILE=true` to the file
- Also add `RSERVER_BACKEND_CONFIG_CONFIG_JSONPATH=<absolute_path_to_workspace_config>`. Replace `<absolute_path_to_workspace_config>` with the absolute path of the downloaded workspace configuration file location.

If you have setup [RudderStack on a developer machine](https://docs.rudderstack.com/get-started/installing-and-setting-up-rudderstack/developer-machine-setup):
- Open `config/config.toml`. Look for `configFromFile` and `configJSONPath` under `[BackendConfig]`. Set `configFromFile` to true and `configJSONPath` to the absolute path of the downloaded workspace configuration file location.

## Contact Us

In case you come across any issues while using the RudderStack Config Generator, please feel free to contact us. You can also start a conversation on our [Discord](https://discordapp.com/invite/xNEdEGw) channel. We will be happy to help you!