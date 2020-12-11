# One-Box deployment guide for cloud scale units

## Intro

The multi-node supply chain topology for Dynamics 365 with Cloud and edge scale units enables companies to execute mission critical manufacturing and distribution processes without interruptions.

This tool helps partners with access to self hosted one-box development environments for Dynamics 365 Supply Chain management to configure two environments for cloud and edge preview. The tool supports environments that are LCS hosted and in the future as well VHD image based environments.

In cloud and edge development configuration one environment will the act as the hub the second a scale unit.

The tool has several functions

- Configure two one-box environments to take the role of a hub and a scale unit
- Declare one of the two environments to become the hub 
- Declare the other of the two environment to become the scale unit and used as a subordinate to a hub
- Assign the scale unit to the hub
- Create workloads by configuring both hub and scale unit environments

The tool is provided as a command line interface to initiate configuration activities. It expects a parameter file in XML format that you need to edit in the editor of your choice and provide parameter information for the following aspects of your development environments

- Configuration information of an AAD application needed for the configuration tool to control the hub and scale unit environments
- Information for a "logical environment" which essentially is the configuration of a hub with scale units
- Information for the Hub environment, its AOS endpoint and a AOS Id for managing the configuration changes on the hub.
- Information for the scale unit environment, its AOS endpoint and scale unit information.
- Workload definitions

## Prerequisites

Create an Application in Azure Active Directory
The access of the configuration tool to the development environments for hub and scale units is controlled by an Azure Active Directory application.

To enable the configuration tool to interact with a specific Supply Chain Management server, you must register a web service application for the Supply Chain Management tenant in Azure Active Directory (Azure AD). The following procedure shows one way to complete this task. For detailed information and alternatives, see the links after the procedure.

1. In a web browser, go to <https://portal.azure.com>.
1. Enter the name and password of the user who has access to the Azure subscription.
1. In the Azure portal, in the left navigation pane, select Azure Active Directory.
1. Make sure that you're working with the instance of Azure AD that is used by Supply Chain Management.
1. In the Manage list, select App registrations.
1. On the toolbar, select New registration to open the Register an application wizard.

:::image type="content" source="AzureApplication1.png" alt-text="App registrations, menu 'New Registration'":::

1. Enter a name for the application, select the Accounts in this organizational directory only option, and then select Register.
1. Your new app registration is opened. Make a note of the Application (client) ID value, because you will need it later. This ID will be referred to later in this topic as the AppId.

:::image type="content" source="AzureApplication2.png" alt-text="View application details":::

1. In the **Manage list**, select **Certificate & secrets**. Then select one of the following buttons, depending on how you want to configure the app for authentication. (For more information, see the Authenticate by using a certificate or client secret section later in this topic.)
  
    - **Upload certificate** – Upload a certificate to use as a secret. We recommend this approach, because it's more secure and can also be automated more completely. If you're running the warehouse app on Windows devices, make a note of the Thumbprint value that is shown after you upload the certificate. You will need this value when you configure the certificate on Windows devices.
    - **New client secret** – Create a key by entering a key description and a duration in the Passwords section, and then select Add. Make a copy of the key, and store it securely.

    :::image type="content" source="AzureApplication3.png" alt-text="Application Certificates and Credentials":::

1. For each of your application take a copy of both the secret the value and the ID and, and store it securely. You can only access the secret at the time when creating the key.

    :::image type="content" source="AzureApplication4.png" alt-text="Add new client secret":::

## Get the scale unit deployment tool

Navigate to <https://github.com/microsoft/SCMScaleUnitDevTools> and download the latest release.
Alternatively you can clone the repository and build the release yourself.

The tool comes with an example configuration file "UserConfig.sample.xml". You can take a copy of the file for editing and place a copy with name "UserConfig.xml" in the same directory as the tool CLI.exe. The configuration file contains a number of configuration sections where you among other need to specify App Id (from above) and information on your one-box environments for hub and scale unit.
Once you have edited the configuration for your environment, you can use the tool with the same configuration both for Hub and scale unit environment.

Start with the tool in a directory on the machine of hub environment using remote desktop access. Edit the configuration file (see below).

## Edit the configuration file for your hub and scale unit environments

Taking a copy of the configuration file "UserConfig.sample.xml" and save it in the same directory as the configuration tool CLI.exe. Open the created file for editing in your favorite XML or text editor.
You need to fill in the following pieces of information:

- Under section **EnvironmentType** the type of the one-box environment needs to be set. We will have support for VHD based environments (use value 'OneBox') and LCS cloud hosted environments (use value 'LCSDevBox'). 
Please note: The current release the tools supports  ONLY 'LCSDevBox'. The update for 'OneBox' is coming soon.
- Under section **AxDbName** the database name for the AX DB must be recorded. In the template file the value is prefilled with the default data base name 'AxDB'.
- Under  section **AADConfiguration**  you need to enter information that grants the configuration tool the access to the one-box environments.
  - In field **AppId** enter the application ID of the first Azure application for the tool.
  - In field **AppSecret** enter the application secret of the first Azure application for the tool.
  - The field **Authority** need to carry the URL specifying the security authority for your tenant. It should be in the following format for a tenant called CONTOSO: <https://login.windows.net/CONTOSO.onmicrosoft.com>
  - Optionally the field **AADTenantId** can be used to specify  the tenant, though if empty, the value from web.config will be used
- Under the section **ScaleUnitConfiguration** you need to record information for the URLs for the environment that take the role of hub and scale unit and specify  the second Azure application that secures the communication between the AOSes.
  - In the field **HubDomain** enter the FQDN of the hub environment in the format 'ContosoHub.cloudax.dynamics.com', not including protocol or trailing '/'.
  - The field **HubIpAddress** should be left empty for the current release. It will be used for VPN based environments. 
  - In the field ScaleUnitDomain enter the FQDN of the scale unit environment in the format  'ScaleUnit.cloudax.dynamics.com', not including protocol or trailing '/'.
  - In the field  **ScaleUnitName** you can leave value to the default value or change to a name of your choice. It has no influence on the functionality of the scale unit. In a scale unit management user experience the scale unit would be shown with this name.
  - In field **AppId** enter the application ID of the second Azure application that authorizes data flow between hub and scale unit.
  - In field **AppSecret** enter the application secret of the second Azure application.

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
    - In the second **ConfiguredDynamicConstraintValue** attribute group use **DomainName** with value *Site* and for the field **Value** use the Id of the warehouse site record in F&O.
    - In the third **ConfiguredDynamicConstraintValue** attribute group use **DomainName** with value *Warehouse* and for the field **Value** use the Id of the warehouse record in F&O.

## Running the tool

Once you have created the configuration file you need to copy the tool into a directory both on the hub and the scale unit. Make sure your configuration is in the came directory like the CLI.exe

Use a Command Promt under administrative permissions navigate to the directory of the tool and start the tool CLI.exe. The tools provides a command interface where you select the different operation using the keyboard. You might need to start the tool again after each command.

:::image type="content" source="CLI1.png" alt-text="CLI command interface":::
On the hub environment run the tool and run the following steps:

If you find issues with using the tool that are not show self explanatory error messages, [please free to open an issue here](https://github.com/microsoft/SCMScaleUnitDevTools/issues).

You use the configuration tool in the following steps:

### 1. Enable your future hub  and scale unit environments to take their roles

1. Select "1. Enable the scale unit feature"
1. Select "1. Hub"
1. Select "1. Stop services"

    The command will stop the service and the run the following command automatically "2. Configure Hub",  "3. Run DB Sync", "4. Start services"

If no error has occurred, this environment is now ready to be configured to take the role of a Supply Chain Management hub.

In case of an error, please follow the presented guidance to solve the situation and go once more through this the configuration steps in this section. You may also start with the first steps that as failed from the list of commands.

On the scale unit environment run the tool and run the following steps:

1. Select "1. Enable the scale unit feature"
1. Select "2. Scale Unit"
1. Select "1. Stop services"

    The command will stop the service and the run the following command automatically "2. Configure Scale Unit",  "3. Run DB Sync", "4. Start services"

If no error has occurred, this environment is now ready to be configured to the role of a Supply Chain Management scale unit.

In case of an error, please follow the presented guidance to solve the situation and go once more through this the configuration steps in this section.

### 2. Configure the scale unit and prepare the communication between scale unit to the hub

On either the hub or the scale unit environment run the tool and run the following steps:

1. Select "2. Configure scale unit"
1. Select "1. Hub"

If no error has occurred, your hub environment is now aware of the scale unit environment.

In case of an error, please follow the presented guidance to solve the situation and go once more through this the configuration steps in this section.

On either the hub or the scale unit environment run the tool and run the following steps:

1. Select "2. Configure scale unit"
1. Select "2. Scale unit"

If no error has occurred, your scale unit environment is now aware of the hub environment.

In case of an error, please follow the presented guidance to solve the situation and go once more through this the configuration steps in this section.

### 3. Create workloads

On either the hub or the scale unit environment you can create the workload information on the hub using the tool:

1. Select "3. Install workloads on environment"
1. Select "1. Hub"

On either the hub or the scale unit environment you can create the workloads on the scale unit using the tool:

1. Select "3. Install workloads on environment"
1. Select "2. Scale unit "

If no error has occurred, your scale unit environment is now running the workloads and ownership of the respective processes has been transferred from the hub environment to the scale unit.

## Next steps

You can check that the workloads are running correctly on both the hub and scale unit environment.

On the hub or scale unit environment run the tool with the following commands to see that workload connection status on the hub:

1. Select "4. Show workloads installation status"
1. Select "1. Hub"

The command will return all running workloads with their status.

```json
SYS workload installation status: Running
MES workload installation status: Running
WES workload installation status: Running
```

On the hub or scale unit environment run the tool with the following commands to see that workload installation status on the scale unit:

1. Select "4. Show workloads installation status"
1. Select "1. Scale unit"

```json
SYS workload installation status: Running
MES workload installation status: Running
WES workload installation status: Running
```

When all workloads are in running status bot on hub and scale unit, the deployment is completed and you can test the workload functionality in the actual the environments.
