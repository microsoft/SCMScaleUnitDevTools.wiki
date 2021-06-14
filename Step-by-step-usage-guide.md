# Deployment guide for scale unit and workloads

## Table of Contents

  * [Introduction](#introduction)
  * [Limitations, good to know](#limitations--good-to-know)
  * [Prerequisites](#prerequisites)
    + [Environments](#environments)
    + [AAD Application Registrations](#aad-application-registrations)
    + [ADFS Application Registrations](#adfs-application-registrations)
  * [Accessing the scale unit deployment tool](#accessing-the-scale-unit-deployment-tool)
  * [Editing the configuration file for your hub and scale unit environments](#editing-the-configuration-file-for-your-hub-and-scale-unit-environments)
  * [Running the tool](#running-the-tool)
    + [1. Initialize the hybrid topology (hub)](#1-initialize-the-hybrid-topology-hub)
    + [2. Initialize the hybrid topology (scale unit)](#2-initialize-the-hybrid-topology-scale-unit)
    + [3. Connecting the scale unit to the hub](#3-connecting-the-scale-unit-to-the-hub)
    + [4. Installing the workloads](#4-installing-the-workloads)
    + [5. Validating workload status](#5-validating-workload-status)

## Introduction

The multi-node supply chain topology for Dynamics 365 with Cloud and Edge Scale Units enables companies to execute mission critical manufacturing and distribution processes without interruptions.

This tool helps partners with access to self-hosted one-box development environments for Dynamics 365 Supply Chain management to configure two environments for cloud and edge preview. The tool supports environments that are LCS-hosted and VHD-image-based environments.

In cloud and edge development configuration one environment will the act as the hub the second a scale unit. 

The tool has several functions:

- Configure up to two "Tier 1" one-box environments to take the role of a hub and a scale unit. The tool also supports to use a single "Tier 1" one-box to host both hub and scale unit environment.
- Declare one of the two environments to become the hub.
- Declare the other of the two environments to become the scale unit and used as a subordinate to a hub.
- Assign the scale unit to the hub.
- Create workloads by configuring both hub and scale unit environments.

The tool is provided as a command line interface to initiate configuration activities. It expects a parameter file in XML format that you need to edit in the editor of your choice and provide parameter information for the following aspects of your development environments:

- Configuration information of an AAD application needed for the configuration tool to control the hub and scale unit environments.
- Information for the Hub environment for managing the configuration changes on the hub.
- Information for the scale unit environment.
- Workload definitions.

## Limitations, good to know
The following limitations apply to the preview of scale units and are good to know to plan for the best experience.

- Once enabled the scale unit feature and deployed workloads cannot be removed. The removal of workloads and disassociation or repurposing of scale units will be added in an upcoming release of the preview. To prepare for reconfiguration we recommend to take a database snap shot before enabling scale units and deploying workloads such that it is easy to revert. When you revert the scale unit configuration using a database backup, you should also remove the content from the Azure Storage accounts that has been created by LCS when deploying the environments. The content in that storage account is used for the communication between hub and scale units and before reconfiguring this content from the previous configuration should be removed. 

- There are a few limitation in application functionality that will be applied when using scale units. One of those is the use of manual number sequences. Please refer to [the documentation](https://docs.microsoft.com/en-us/dynamics365/supply-chain/cloud-edge/cloud-edge-landing-page) for more details.

## Prerequisites

This section states which prerequisites must be fulfilled before using the tool.

### Environments

If you deploy the hub and the scale scale unit in separate developer boxes, then you will need two clean LCS cloud-hosted developer boxes or VHDs (10.0.16 or higher). Otherwise, you will only need one clean LCS cloud-hosted developer box or VHD (10.0.16 or higher).

One (the Hub) should be deployed with Demo Data, the other (Scale Unit) must be deployed with Empty DB. If the Scale Unit does not have an empty database, workload installation will fail by getting stuck during installation (see "Upload Sessions" Menu Item).

In case you use a single developer box to host both the hub and the scale unit environment, the OneBox environment should be deployed with Demo Data, then you need to manually restore the Empty DB. You can find the `.bak` file for the Empty DB under your Build drive (`E:\AppRing3\10.0.689.10004\retail\Services\AOSService\Data`) with the name `AxBootstrapDB_Empty.bak`.

>Please note: Starting with tool version V2.2.0 the feature toggle "SysWorkloadTypeMES" will automatically be enable on both environments. This is relevant for 10.0.17 and later application versions until MES workloads will be generally available. Please find information on [features toggles here.](https://docs.microsoft.com/en-us/dynamics365/fin-ops-core/fin-ops/get-started/feature-management/feature-management-overview). 

### AAD Application Registrations

Create at least two Applications in Azure Active Directory.

The first will provide the authorization for the data flow between hub and the scale unit (**InterAOSAADConfiguration**). The other ones will control the access of the configuration tool to the development environments. You can use the same one here for multiple scale unit instances. However, in some cases, such as if one of your scale units is `LBD` environment, you need to use different app for authorization (ADFS).

The following procedure shows one way to complete this task. For detailed information and alternatives, see the links after the procedure.

* In a web browser, go to <https://portal.azure.com>.
* Enter the name and password of the user who has access to the Azure subscription.
* In the Azure portal, in the left navigation pane, select Azure Active Directory.
* Make sure that you're working with the instance of Azure AD that is used by Supply Chain Management.
* In the Manage list, select App registrations.
* On the toolbar, select New registration to open the Register an application wizard.

![Azure App registrations, Menu 'New registration'](https://user-images.githubusercontent.com/8451704/101079960-747c1980-35a8-11eb-821a-971007a26746.png)

* Enter a name for the application, select the Accounts in this organizational directory only option, and then select Register.
* Your new app registration is opened. Make a note of the Application (client) ID value, because you will need it later. This ID will be referred to later in this topic as the 'AppId'.

![View application details](https://user-images.githubusercontent.com/8451704/101080282-e48a9f80-35a8-11eb-8b8a-d658d3e121d1.png)

* In the **Manage list**, select **Certificate & secrets**. Then select one of the following buttons, depending on how you want to configure the app for authentication. (For more information, see the Authenticate by using a certificate or client secret section later in this topic.)
Use the option **New client secret** and create a key by entering a key description and a duration in the Passwords section, and then select Add. Make a copy of the key value which you need to enter in the configuration file.
(Please note, the configuration tool does not support certificates yet.)

![Application Certificates and Credentials](https://user-images.githubusercontent.com/8451704/101080347-fc622380-35a8-11eb-812a-fdde805dcd9a.png)

* For each of your application take a copy of both the secret the value and the ID and store it securely. You can only access the secret at the time when creating the key.

![Add new client secret](https://user-images.githubusercontent.com/8451704/101080428-126fe400-35a9-11eb-9385-e2cd699a9bcd.png)

### ADFS Application Registrations

Open the AD FS management console and under application groups open up the existing application group:

![ADFSMgmt](https://user-images.githubusercontent.com/7562660/110812789-31f16980-8288-11eb-8a4c-4b8e8ee1192c.png)

Create a new Server application and ensure you take note of the client identifier.

Additionally you need to setup the redirect URI for this application. If your environment url is ax.contoso.com the entries you would create are:
* https://ax.contoso.com/
* https://ax.contoso.com/namespaces/AXSF/

![ADFSUri](https://user-images.githubusercontent.com/7562660/110813529-dbd0f600-8288-11eb-89c4-f9670b7daa0b.png)

When configuring Application Credentials choose generate a shared secret and ensure you save it as it will only be available at this point.

![ADFSSecret](https://user-images.githubusercontent.com/7562660/110813835-281c3600-8289-11eb-8aa0-5f2097fe95d6.png)

Once the server application has been created you need to add it to the Web API. Under the Web API section select the application called Microsoft Dynamics 365 for Operation On-premises - Web API

![ADFSWebAPI](https://user-images.githubusercontent.com/7562660/110815214-8ac20180-828a-11eb-983a-8d87e126d1c7.png)

Navigate to the client Permissions tab and click on Add...

![ADFSClientPerms](https://user-images.githubusercontent.com/7562660/110815473-c361db00-828a-11eb-962d-905c3179cfe6.png)

Find the client application you previously created and click on Add.

![ADFSAdd](https://user-images.githubusercontent.com/7562660/110815753-02902c00-828b-11eb-9391-18f51423b04f.png)

The default scope of openid is the only one required.

Then click Ok and then Ok again.

## Accessing the scale unit deployment tool

Navigate to <https://github.com/microsoft/SCMScaleUnitDevTools> and download the latest release.
Alternatively, you can clone the repository and build the release yourself.

> Note that the release details can contain information about which application versions the tool works for, please check the release details before downloading to ensure that it works with your current versions.

The tool comes with an example configuration file "UserConfig.sample.xml". You can take a copy of the file for editing and place a copy with name "UserConfig.xml" in the same directory as the tool CLI.exe. The configuration file contains a number of configuration sections where you among other need to specify App Id (from above) and information on your one-box environments for hub and scale unit.
Once you have edited the configuration for your environment, you can use the tool with the same configuration both for Hub and scale unit environment. 

Do the next steps for example with the tool in a directory on the machine of hub environment using remote desktop access. Edit the configuration file (see below).

## Editing the configuration file for your hub and scale unit environments

Taking a copy of the configuration file "UserConfig.sample.xml" and save it in the same directory as the configuration tool CLI.exe with the name "UserConfig.xml". Open the created file for editing in your favorite XML or text editor.

You need to fill in the following pieces of information:

- Set the value under section **UseSingleOneBox** to `true` if you want to use the same OneBox to host both the hub and the scale unit; otherwise leave the value to `false`.
  - This will create two IIS sites, one for the hub and one for the scale unit. They will both point to the same `PackagesLocalDirectory` folder and share code.
    - On code changes, manually restart the scale unit batch service and IIS site; it will not be done automatically by the Visual Studio extensions.
    - If any tables/entities/queries/views are updated, make sure to also run DbSync against the scale unit DB; it cannot be done from Visual Studio.

- Under  section **InterAOSAADConfiguration**  you need to enter information that enables communication between Hub and Scale units.
  - In field **AppId** enter the application ID of the Azure application that authorizes data flow between hub and scale unit.
  - In field **AppSecret** enter the application secret of the Azure application that authorizes data flow between hub and scale unit.
  - The field **Authority** need to carry the URL specifying the security authority for your tenant. It should be in the following format for a tenant called CONTOSO: <https://login.windows.net/CONTOSO.onmicrosoft.com>

- Under the section **ScaleUnitConfiguration** you need to have a record of `ScaleUnitInstance` for each of the environments (one for the hub environment and one for the scale unit environment). Each `ScaleUnitInstance` record needs to have the following information defined:
  - In the field **Domain** enter the FQDN of the environment in the format 'Contoso.cloudax.dynamics.com', not including protocol or trailing '/'.
    > Note that all records need to have different domains. If `UseSingleOneBox` is set to `true` then hub can have the environment domain, in which case the scale unit records should take a different domain. As an example, if hub's domain is `hub.onebox.com` then the scale unit domain can be set to `scaleUnit.oneBox.com`. You will be able to access the scale unit rich client using the domain provided here.
  
  - The field **IpAddress** can be ignored except from the cases below
    - For hub if the environment type is `VHD` you need to set the ip address of the hub environment.
    - If the `UseSingleOneBox` has been set to `true` then local ip addresses of the form (`127.0.0.x`) should be defined on all the `ScaleUnitInstance` records.
      > Note that different ip addresses should be used for each record. For example if hub is set to `127.0.0.10` then the scale unit could be `127.0.0.11`

  - The field **AzureStorageConnectionString** is used for VHD based one-box environments and for `LCSHosted` environments when the `UseSingleOneBox` has been set to true.
    - For `VHD`: set this to an Azure storage account's connection string (this is needed to let Scale Unit(s) download data packages from the Hub)
    - In case the `UseSingleOneBox` setting is true, this field should be set on all scale unit `ScaleUnitInstance` records.
    > You can find instructions on how to create a compatible Azure storage account [here](https://github.com/microsoft/SCMScaleUnitDevTools/wiki/How-to-create-a-compatible-storage-account).

  - The field **AxDbName** should be set to the name for the AX DB. In the template file the value is prefilled with the default data base name 'AxDB'.
    > Note that when the `UseSingleOneBox` is set to true then this value should be different for each `ScaleUnitInstance`. For hub this should point to the DB with Demo Data and for the scale unit it should point to an Empty DB.

  - The field **EnvironmentType** indicates the type of the one-box environment and needs to be set. For VHD-based environments use value `VHD`, for LCS-hosted environments use value `LCSHosted`, and for LBD environments use value `LBD`.
	
  - The field **AuthConfiguration** contains information that grants the configuration tool the access to this scale unit instance. The same information can be used for multiple scale unit instances if they belong to the same tenant.
	- In field **AppId** enter the application ID of the Azure application that grants the configuration tool the access to this scale unit instance.
	- In field **AppSecret** enter the application secret of the Azure application that grants the configuration tool the access to this scale unit instance.
	- The field **Authority** need to carry the URL specifying the security authority for your tenant. It should be in the following format for a tenant called CONTOSO: <https://login.windows.net/CONTOSO.onmicrosoft.com>

- Under the section **Workloads** you need to specify the attributes that specify which workloads you will run in the scale unit. The template file has a definition for one MES and one WES workload that matches one production site and one warehouse in the demo data base. Workload definitions are composed of a unique Id, the name specifying the kind of workloads (must be one of the identifiers 'MES' or 'WES') and a number of parameters called *ConfiguredDynamicConstraintValue* that specify the responsibility context of workload.

  Manufacturing execution workloads are always configured per site.
  To create a manufacturing execution workload provide the following configuration elements:
  - The field **WorkloadInstanceId** must carry a unique GUID for the workload.
  - Set the field **Name** to the value *MES*.
  - The enumeration **ConfiguredDynamicConstraintValues** needs to contain two attribute groups of type **ConfiguredDynamicConstraintValue**. 
    - Specify in the first the field **DomainName** with value *LegalEntity* and the field **Value** with the value of the legal entity.
    - In the second **ConfiguredDynamicConstraintValue** attribute group use **DomainName** with value *Site* and for the field **Value** use the Id of the production site.

  Warehouse execution workloads are always configured per warehouse.
  To create a warehouse execution workload provide the following configuration elements:
  - The field **WorkloadInstanceId** must carry a unique GUID for the workload.
  - Set the field **Name** to the value *WES*.
  - The enumeration **ConfiguredDynamicConstraintValues** needs to contain three attribute groups of type **ConfiguredDynamicConstraintValue**.
    - Specify in the first the field **DomainName** with value *LegalEntity* and the field **Value** with the value of the legal entity.
    - In the second **ConfiguredDynamicConstraintValue** attribute group use **DomainName** with value *Site* and for the field **Value** use the Id of the warehouse site.
    - In the third **ConfiguredDynamicConstraintValue** attribute group use **DomainName** with value *Warehouse* and for the field **Value** use the Id of the warehouse.

## Running the tool

Once you have created the configuration file you need to copy the tool and configuration file to both the hub and the scale unit OneBox environments. Make sure your configuration (`UserConfig.xml`) is in the same directory as `CLI.exe`.

Use a Command Prompt **under administrative permissions** navigate to the directory of the tool and start the tool CLI.exe. The tool provides a command interface where you select the different operations using the keyboard. You might need to start the tool again after each command.

![CLI command interface](CLI1.png)

In case of an error, follow the guidance presented by the tool to solve the issue(s) and go once more through the steps in the section - all actions are idempotent, but still take time.

> If you find issues with using the tool that are not showing self-explanatory error messages, [please feel free to open an issue here](https://github.com/microsoft/SCMScaleUnitDevTools/issues).

You use the configuration tool in the following steps:

### 1. Initialize the hybrid topology (hub)

On the hub OneBox environment run the tool and run the following steps:

1. Select "1. Initialize the hybrid topology"
1. Select "1. Hub: hubName (@@)"
1. Select "1. Stop services"

    ![Command option for initializing the hybrid topology as a Hub environment](InitializeHubOneBox.png)

    > Please note: This is a task sequence! You typically initiate the sequence with the first step ("Stop services") and then the follow up steps in the screen will run automatically.

If no error has occurred, this environment is now ready to be configured to take the role of a Supply Chain Management hub.

In case of an error, you may also start with the first step that failed from the list of steps.

### 2. Initialize the hybrid topology (scale unit)

On the scale unit environment run the tool and run the following steps:

1. Select "1. Initialize the hybrid topology"
1. Select "2. Scale Unit: scaleUnitName (@A)"
1. Select "1. Stop services"

    The command will stop the service and the run the remaining commands to complete the action.

If no error has occurred, this environment is now ready to be configured to take the role of a Supply Chain Management scale unit.

In case of an error, you may also start with the first step that failed from the list of steps.

### 3. Connecting the scale unit to the hub

On either the hub or the scale unit environment commence the following steps in the tool:

1. Select "2. Prepare environments for workload installation"
1. Select "1. Hub: hubName (@@)"

If no error has occurred, your hub environment is now configured as the hub in your Scale Unit setup.

On either the hub or the scale unit environment run the tool with the following steps:

1. Select "2. Prepare environments for workload installation"
1. Select "2. Scale unit: scaleUnitName (@A)"

If no error has occurred, your scale unit environment is now as the spoke in your Scale Unit setup.

### 4. Installing the workloads

On either the hub or the scale unit environment you can create the workload information on the hub using the tool:

1. Select "3. Install workloads"
1. Select "1. Hub: hubName (@@)"

On either the hub or the scale unit environment you can create the workloads on the scale unit using the tool:

1. Select "3. Install workloads"
1. Select "2. Scale unit: scaleUnitName (@A)"

If no error has occurred, your scale unit environment is now either initializing or already running the workloads and ownership of the respective business processes has been transferred from the hub environment to the scale unit.

### 5. Validating workload status

You can check that the workloads are running correctly on both the hub and scale unit environment.

On the hub or scale unit environment run the tool with the following commands to see the workload status on the hub:

1. Select "4. Show workloads installation status"
1. Select "1. Hub: HubName (@@)"

On the hub or scale unit environment run the tool with the following commands to see that workload installation status on the scale unit:

1. Select "4. Show workloads installation status"
1. Select "1. Scale unit: scaleUnitName(@A)"

The command will return all running workloads with their status.

![Workload status](ShowWorkloadInstallationStatus.png)

When all workloads are in "Running" status both on hub and scale unit, the deployment is completed, and you can test the workload functionality in the actual environments.
