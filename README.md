# neptunesoftware-dxp-mcp-goods-receipt
Inventory Counting MCP Template

## Table of Contents
- [Overview](#overview)
- [Prerequisites](#prerequisites)
  - [Neptune DXP SAP Integration Hub Prerequisites](#neptune-dxp-sap-integration-hub-prerequisites)
  - [Neptune DXP Open Edition Prerequisites](#neptune-dxp-open-edition-prerequisites)
  - [Neptune DXP Version Compatibility](#neptune-dxp-version-compatibility)
    - [Neptune DXP SAP Integration Hub Version](#neptune-dxp-sap-integration-hub-version)
    - [Neptune DXP Open Edition Version](#neptune-dxp-open-edition-version)
  - [Recommended Naming Conventions & Namespaces](#recommended-naming-conventions--namespaces)
- [Manual Steps Guide for Neptune DXP Open Edition + SAP (with SAP Integration HUB installed)](#manual-steps-guide-for-neptune-dxp-open-edition--sap-with-sap-integration-hub-installed)
- [Step 1. Import the included transport file to your SAP system](#step-1-import-the-included-transport-file-to-your-sap-system)
- [Step 2. Access the Hub MCP Designer in your Neptune DXP Open Edition instance](#step-2-access-the-hub-mcp-designer-in-your-neptune-dxp-open-edition-instance)
- [Step 3. Configure a remote system connection in Neptune DXP Open Edition](#step-3-configure-a-remote-system-connection-in-neptune-dxp-open-edition)
- [Step 4. Navigate to the Agent tool in your Neptune DXP Open Edition instance](#step-4-navigate-to-the-agent-tool-in-your-neptune-dxp-open-edition-instance)

## Overview

This bundle demonstrates a **SAP Physical Inventory Counting** workflow, providing a simple reference implementation for retrieving material stock information, recording inventory counts, and posting the results to SAP.

If you're interested in using this marketplace template with AI-powered editors and assistants, for example, Claude Code, Claude Desktop, Cursor, and Windsurf, manage your design-time artifacts directly through natural-language instructions... 
This documentation [MCP Server](https://docs.neptune-software.com/neptune-dxp-open-edition/24.15/mcp-server/overview.html) explains how to connect a supported MCP client, how authorization works for end users, which artifacts you can manage through MCP, and how to resolve common connection issues. Instructions are intended for developers, designers, and administrators who use Neptune DXP - Open Edition.

### Features

The bundle supports the following use cases:

- 📦 **View Materials**
  - Retrieve and display all materials/articles for a specified plant and storage location, or for the user's current location.

- 📊 **View Material Stock**
  - Display the current stock of a material across all plants and storage locations.

- ❓ **Answer Questions About Materials**
  - Provide information about materials, stock availability, plants, and storage locations.

- ✍️ **Enter Counted Quantities**
  - Guide users through entering the physical quantities counted during an inventory count.

- ✅ **Post Inventory Counting**
  - Submit the inventory count results to SAP once the counted quantities have been confirmed.

## Prerequisites
Before implementing this integration scenario, ensure that the following prerequisites are met.

### Neptune DXP SAP Integration Hub Prerequisites:
- Neptune DXP SAP Integration Hub - Minimum version 1.1.0
- A valid Neptune Subscription License is active. 
- The SAP user must have the required SAP authorizations to access, create & activate custom ABAP artifacts, including data provider classes (_**'ZCL'**_) and using the transaction _**'SE24'**_.
- The SAP user must be authorized to read and write data in the SAP backend system through _Function Modules_ and _BAPIs_ that are consumed by the custom ABAP logic.
- The SAP user must have the required SAP authorizations to import Transport Order files to their SAP system.
- Neptune DXP – SAP Integration Hub is installed and configured in your SAP system -> You can read more on how to install [Neptune DXP - SAP Integration Hub](https://docs.neptune-software.com/neptune-sap-edition/24.15/cockpit-overview/sap-integration-manual-installation.html) here. 

### Neptune DXP Open Edition Prerequisites:
- Neptune DXP Open Edition - Minimum version 24.15.0
- A valid Neptune Subscription License is active.
- A connection to your SAP system has been configured using the [Remote Systems](https://docs.neptune-software.com/neptune-dxp-open-edition/24.15/cockpit-overview/security-remote-systems.html) tool in Neptune DXP Open Edition.
- In Neptune DXP Open Edition, the user must have [Role](https://docs.neptune-software.com/neptune-dxp-open-edition/24.15/cockpit-overview/security-role.html) based access to create and maintain artifacts, including _'MCP server connections'_ via the [Hub MCP Designer](https://docs.neptune-software.com/neptune-dxp-open-edition/24.15/cockpit-overview/sap-integration-hub-mcp-designer.html) and _agents_ via the [Agents](https://docs.neptune-software.com/neptune-dxp-open-edition/24.15/cockpit-overview/ai-agents.html).
- The user must have [role](https://docs.neptune-software.com/neptune-dxp-open-edition/24/cockpit-overview/security-role.html) based access to create and maintain [Proxy Authentication](https://docs.neptune-software.com/neptune-dxp-open-edition/24/cockpit-overview/security-proxy-auth.html) artifacts that need to be added to a remote system connection in Neptune DXP Open Edition.


## Neptune DXP Version Compatibility
While the Neptune DXP - SAP Integration Hub and Open Edition cater to different user environments and have unique requirements, leveraging this bundle with an end-to-end solution across both versions in mind, requires understanding their compatibility.

Users can only import the MCP Goods Receipt bundle into DXP version 24.15.0 of Neptune DXP Open Edition

### Neptune DXP SAP Integration Hub Version
Recommended Version: _**Neptune DXP SAP Integration Hub 1.1.0**_
Released: Q2/2026

### Neptune DXP Open Edition Version
Recommended Version: _**Neptune DXP - Open Edition 24.15.0**_
Released: Q2/2026

## Recommended Naming Conventions & Namespaces
To ensure a streamlined and consistent import process for the provided source files that implement the exposure of ABAP-based business logic in the SAP backend system, it is recommended to retain the naming conventions and namespaces as defined in the included artifacts of the Transport Order file.

The included transport order file for SAP includes the implementation of an ABAP Data Provider Class, which serves as the central integration component for the MCP Server connection (this MCP Server connection is also included in the SAP package & created via the Hub MCP Designer in Neptune DXP Open Edition).

## Manual Steps Guide for Neptune DXP Open Edition + SAP (with SAP Integration HUB installed)
This guide provides a step-by-step walkthrough for manually configuring and unlocking the full capabilities of this Marketplace template with Neptune DXP Open Edition and SAP (with SAP Integration Hub installed).

To complete the setup successfully, follow each step in order. During this process, you will:

* Import the included SAP transport request to deploy the required ABAP objects and MCP server connection to your SAP system.
* Configure and review the MCP server in the Hub MCP Designer, including the tools that will be exposed to the AI Agent.
* Create and validate the MCP remote system connection in Neptune DXP Open Edition, then import the available tools.
* Configure and test the included AI Agent, including assigning an AI model, validating the remote connection, selecting the available tools, and testing the agent in the Playground.

### Step 1. Import the included transport file to your SAP system

Begin by dowloading the included transport file [_**transport_K_R_996129.zip**_](https://github.com/dvieira-neptune/neptunesoftware-dxp-mcp-inventory-counting/blob/master/transport_K_R_996129.zip) located at the root of the repository.
In this .zip file, you'll find a "K996129.NAI" and a "R996129.NAI" file to be imported to your SAP system.
These will contain the custom ABAP Data Provider Class _(TCode SE24)_ and an MCP server connection _(will be visible in the Hub MCP Designer in your Neptune DXP Open Edition instance)_

### Step 2. Access the Hub MCP Designer in your Neptune DXP Open Edition instance

After successfully importing the included transport order .zip file to your SAP system... Navigate to your Neptune DXP Open Edition cockpit and access the _**Hub MCP Designer**_ tool.
<img width="1804" height="446" alt="image" src="https://github.com/user-attachments/assets/09fd1ac6-4a7c-4cab-80a9-1ada029e40b6" />

In this tool, you can create & maintain your own MCP server connections, configuring the tools that you want the AI agent to use - to send & get data from your SAP system.
<img width="1808" height="915" alt="image" src="https://github.com/user-attachments/assets/95fc5c67-c230-4186-8ff9-279ed4605110" />

Ensure that you enable / disable the tools available from this marketplace template to be used via an AI Agent.
<img width="1806" height="903" alt="image" src="https://github.com/user-attachments/assets/909abfc1-b3c7-4d41-b905-00bdc82710ca" />

### Step 3. Configure a remote system connection in Neptune DXP Open Edition

Now that the MCP server connection was configured _(in the previous step)_, the next step is to condfigure a remote system connection in your Neptune DXP Open Edition via the [Remote Systems](https://docs.neptune-software.com/neptune-dxp-open-edition/24.15/cockpit-overview/security-remote-systems.html) tool.

This bundle comes with a preconfigured Model Context Protocol (MCP) remote connection _**(You will still need to add a URL and Authentication)**_:
<img width="1824" height="316" alt="image" src="https://github.com/user-attachments/assets/891cd20b-6638-41a9-a2b2-0a1e607a3c98" />

Copy the SAP Path that's included in the Hub MCP Designer from the previous step:
<img width="1804" height="918" alt="image" src="https://github.com/user-attachments/assets/02446612-a2e2-4fcb-89e9-cc5cb12c312b" />

Paste the SAP Path in the Remote System URL:
<img width="1808" height="800" alt="image" src="https://github.com/user-attachments/assets/f4e0a74d-6b46-42e5-b73f-ff0ed9b5194a" />

Ensure that you add authentication to this remote system connection:
<img width="1826" height="324" alt="image" src="https://github.com/user-attachments/assets/a831247d-5108-4154-a635-4c229cc33e50" />

You can then verify if the connection is successful after the authentication is added:
<img width="1807" height="799" alt="image" src="https://github.com/user-attachments/assets/33f515ce-eb61-4a0d-8539-bc6064779d60" />

Finally, press the "Import Tools" button & Save:
<img width="1807" height="799" alt="image" src="https://github.com/user-attachments/assets/58238975-803e-4c40-b3c3-ade7620392f5" />

_**NOTE:**_ Ensure that this newly configured remote system connection is targeting the SAP system that has SAP Integration Hub installed and it's the same system where you'll import the included transport file. _**(details provided in Step. 1)**_

### Step 4. Navigate to the Agent tool in your Neptune DXP Open Edition instance
With the MCP server in place, the next step is to validate the included AI agent that will leverage the SAP business logic exposed through your MCP tools.
<img width="1809" height="454" alt="image" src="https://github.com/user-attachments/assets/8b9ff3a5-5517-47af-b869-f13eaf008f41" />

**_NOTE: Ensure to assign a Model to this AI Agent, you will need to manully configure this step in order to fully leverage the AI Agent capabilities_**
<img width="1798" height="605" alt="image" src="https://github.com/user-attachments/assets/205bb7d9-7b4d-4c14-a31e-c06418011cb7" />

To create your own Reference AI Model, you read more in our public documentation about [Models](https://docs.neptune-software.com/neptune-dxp-open-edition/24.15/cockpit-overview/ai-models.html) 
<img width="1218" height="355" alt="image" src="https://github.com/user-attachments/assets/99c01935-9999-441a-ba0f-88772679ca75" />

Within the agent configuration, you can define instructions that guide how the agent should interact with users and when it should invoke MCP tools. These instructions help the agent determine which information needs to be collected from the user, how to pass that information to SAP, and how to present the results returned from SAP.
<img width="1813" height="924" alt="image" src="https://github.com/user-attachments/assets/95533a98-01a7-4554-8499-3a572c39533d" />

The final step of the Ai Agent configuration, is to configure the Remote MCP Connections. The included agent will have the Remote MCP Connection already applied, you'll need to press the Test Connection button to validate the configuration from Step 3:
<img width="1805" height="709" alt="image" src="https://github.com/user-attachments/assets/d1ee3683-9a7f-4e37-9058-520b262731f0" />

Once the connection is validated, press the Tool Selection button:
<img width="1805" height="709" alt="image" src="https://github.com/user-attachments/assets/9fb23cbe-ef19-4ced-ad8d-8cd2d28216a5" />

For this example, select all the tools:
<img width="769" height="703" alt="image" src="https://github.com/user-attachments/assets/86944abf-9019-449d-8fd0-dbcf8bdd60f3" />

Now you can test the Agent via the Playground tab:
<img width="1804" height="917" alt="image" src="https://github.com/user-attachments/assets/b6a11f4c-b08f-4a2c-a041-d242f5951994" />




