## Utilising Network Security Groups (NSG)

Network Security Groups filter traffic to and from resources in an Azure virtual network. They can be applied at subnet or virtual machine level, and filter the traffic based on a set of rules.

Further information on network security groups (NSG) can be found in the Azure documentation:

[https://docs.microsoft.com/en-us/azure/virtual-network/security-overview](https://docs.microsoft.com/en-us/azure/virtual-network/security-overview)

The infrastructure we have deployed (as we have deployed it) is wide open for access, and poses a security risk. All traffic can flow between all subnets and all servers. For example:

- Anybody can attempt to remotely access the web server using Remote Desktop tools if they know the server Public IP address
- If a user gained remote access to the Web Server, they can attempt to get remote access to the database server (the user will be able to find the credentials) or run remote services.

The only thing currently preventing access to uncommon ports on the Windows servers is the Windows Firewall.

Network Security Groups can be used as a first-step method to protect/restrict traffic to resources. For example, in the N-tier architecture shown, any services in the web tier should not communicate directly with any resource in the database tier, it should all happen via the API. To enforce this, security needs to be put in place which blocks all but the necessary incoming traffic *to* the database subnet. This can be done using Network Security Groups.

### 1.2 - Creating the security group
This section creates the security group and the relevant rules to protect the database tier.

1. Back in the Azure Portal Cloud Shell, enter the following CLI command to create a Network Security Group named **SQLServer-NSG** in the Resource Group created earlier. NSGs are considered a networking resource, so the **network** element of the Azure CLI is used:

    Parameters:
    
    - **--name**: The name of the security group. In this case, **SQLServer-NSG**
    - **--resource-group**: Your Resource Group created during the initial setup
    - **--location**: The region to deploy the resource in. Enter **westeurope**

    Command:

    ```
    az network nsg create --name SQLServer-NSG --resource-group <resource-group-name> --location <location>
    ```

    When the command completes, the terminal will output all properties of the security group (too many to list here), and you can also see the new NSG in the Azure console. There are one or two ways to locate resources quickly:
    
    1. In the search bar at the top of the Azure Portal, search for **SQLServer-NSG** and click on the resource.
    2. Click **All resources** from the menu bar on the left, and locate the resource in the list. If the resource list is too long, apply filters to the list in the **All resources** pane:

    [[/images/lab1/Lab1-resource-filters.PNG|alt="Resource Filters"]]

    Checking the **Overview** details of the **SQLServer-NSG** group will show that, by default, a network security group will be pre-populated with three **inbound** rules (in order of execution):
    1. allow any VNet to VNet traffic
    2. allow any traffic from the Azure load balancer to the VNet
    3. deny all inbound traffic (that does not match any other rule)

    There are also three **outbound** rules:
    1. allow any traffic outbound to the VNet
    2. allow all traffic outbound to the Internet
    3. deny all outbound traffic

    These rules can also be shown by running this CLI command (notice the **show** parameter which fetches the resource details rather than **create** used above):

    Parameters:

    - **--resource-group**: Your Resource Group created during the initial setup
    - **--name**: The name of the security group, **SQLServer-NSG**
    - **--query**: The CLI has a query function/parameter which filters the output of the command to a specific property. Adding **defaultSecurityRules[]** will show all of the default rules in the output.
    - **--output**: This parameter describes how to format the output. The default output is in **JSON** format but allowed values are: `json, jsonc, table, tsv, yaml or none`

    Command:

    ```
    az network nsg show --resource-group <resource-group-name> --name SQLServer-NSG --query "defaultSecurityRules[]" --output table
    ```

    These rules cannot be deleted. What we *can* do however, is create a new series of rules in the security group with a **higher priority** (a higher execution order) to filter the traffic *before* the default rules are evaluated. The next steps will cover this.

2.  Allow inbound traffic from the business tier subnet.

    Create a new rule within your new security group. Like typical firewall rules, security group rules are based on information about the source, destination, protocol, port and action (allow/deny).

    This rule will allow any traffic into the database tier from the business tier. This is done by specifying the CIDR of the business tier subnet (10.0.2.0/24) as the source. Any resources/VMs within this subnet can communicate with the database tier. **Please note** that this can be further tied down to specific VMs and this is covered later in this lab.

    ```
    az network nsg rule create --name AllowFromBiz --nsg-name SQLServer-NSG --priority 110 --resource-group <resource-group-name> --description "Allow all traffic from the Business Tier" --access Allow --direction Inbound --source-address-prefix 10.0.2.0/24 --source-port-ranges * --protocol * --destination-address-prefix * --destination-port-ranges *
    ```

3. Allow inbound traffic from the database tier subnet itself.

    This rule allows communication between the database VMs, which is needed for database replication and failover. Use the database (SQL) subnet range 10.0.3.0/24 as the source:

    ```
    az network nsg rule create --name AllowFromSQL --nsg-name SQLServer-NSG --priority 120 --resource-group <resource-group-name> --description "Allow all intra SQL traffic within the Database Tier" --access Allow --direction Inbound --source-address-prefix 10.0.3.0/24 --source-port-ranges * --protocol * --destination-address-prefix * --destination-port-ranges *
    ```

4. Allow RDP access from the Jump Box.

    Allowing RDP traffic on the RDP port (3389) from the Jump Box lets remote administrators connect to the database servers from the Jump Box. By only specifying the RDP port, users of the Jump Box will not be able to connect via any other method, port or protocol.

    Use the management subnet range 10.0.0.128/25 as the source:

    ```
    az network nsg rule create --name AllowRDPFromJB --nsg-name SQLServer-NSG --priority 130 --resource-group <resource-group-name> --description "Allow RDP traffic from the Jump Box" --access Allow --direction Inbound --source-address-prefix 10.0.0.128/25 --source-port-ranges * --protocol TCP --destination-address-prefix * --destination-port-ranges 3389
    ```

5. Deny all other inbound traffic from the VNet.

    Now we have set up the base access requirements, we need to block all other traffic from within the VNet. Instead of a source address, we can use the **VirtualNetwork** tag in the rule:

    ```
    az network nsg rule create --name DenyFromVNet --nsg-name SQLServer-NSG --priority 140 --resource-group <resource-group-name> --description "Deny general VNet traffic" --access Deny --direction Inbound --source-address-prefix VirtualNetwork --destination-port-ranges *
    ```

6. Deny all inbound traffic from the Internet.

    Create the final rule yourself using the commands above as the pattern. Set your own description, and use these properties:

    - **Name:** DenyFromInternet
    - **Priority:** 150
    - **Source Address:** Internet

#### Rule Priority
Consider the following when creating security group rules...

- Security group rules run in priority order, with the rule given the *lowest* priority number being evaluated *first*.
- Leave a reasonable gap between your rule numbers. It makes for a lot of work to try and retro-fit a new rule with a higher priority in between rules (for example) numbered 4,5 and 6 than it does with numbers 140, 150 and 160.
- The first **Deny** rule encountered by the evaluation instantly denies the access.

### 1.3 - Attach the security group to the SQL Server network interface Card (NIC)

Follow these steps to attach the new NSG to the network interface of the SQL VM...

[[/images/lab1/Lab1-Attach-NSG-NIC.PNG|alt="Attach NSG"]]

Alternatively you can use the following CLI command to make this attachment. The command references the NIC resource and attaches the security group to the NIC.

**Note:** The name of the NIC for the SQL server is **sql-vm1-nic1**

```
az network nic update --resource-group <resource-group-name> --name sql-vm1-nic1 --network-security-group SQLServer-NSG
```

### 1.4 - Overview and final steps

Your NSG rule set should look similar to this...

[[/images/lab1/Lab1-NSG-SQL-NIC.PNG|alt="NSG Inbound"]]

Confirm that you can RDP from the Jump Box to the SQL server and also from the Business VM but not from the Web VM (you will need to RDP to the Jump Box first, then RDP to the Business and Web VMs to finally RDP to the SQL VM)

[[/images/lab1/Lab1-RDP-blocked-from-web.PNG|alt="RDP Blocked"]]

An earlier test saw you try and ping the SQL server from the Jump Box. If you try this test again, despite the traffic being allowed on the Windows Firewall, the ping test should fail.