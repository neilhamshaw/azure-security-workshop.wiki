## Encryption at Rest and applying disk encryption to a running VM

In the previous section, one of the Azure Security Center recommendations is to apply disk encryption to our VMs. Whilst the disk image files are encrypted within the Azure Storage Account using Storage Service Encryption as standard, there may be an additional requirement to encrypt the contents of the disk. This is possible using **Azure Disk Encryption** the help of **Azure Key Vault**.

Full details about Azure Key Vault can be found here: [https://azure.microsoft.com/en-us/services/key-vault/](https://azure.microsoft.com/en-us/services/key-vault/)

### 6.1 - Create the Azure Key Vault

**Section 6.1.1** covers the creation of a Key Vault using the Azure Portal, whilst section **6.1.2** details the Azure CLI command required to achieve the same objective.

Whichever option is chosen, the following is important when creating a Key Vault:

- For Azure Disk Encryption to work, the Key Vault and the Virtual Machines must be located in the same Azure region and subscription.

- The Key Vault name must adhere to the following convention:
    - Vault name must only contain alphanumeric characters and dashes and cannot start with a number.
    - Vault name must be between 3-24 alphanumeric characters. The name must begin with a letter, end with a letter or digit, and not contain consecutive hyphens.

#### 6.1.1 - Create Key Vault using the Azure Portal

Create a new Key Vault from the portal following the steps below

1. In the Azure Portal, click on Create a resource from the side panel (it is typically at the very top).

2. On the **New** panel, enter **Key Vault** in the **Search the Marketplace** field. The option **Kay Vault** should pre-populate as you type. Select this option.

    ![KeyVaultMarketplace](images/lab6/Lab6-Marketplace.png)

3. Click **Create** on the next screen to begin the creation process.

4. Complete the **Create key vault** screen with details similar to those shown below (the Key Vault Name **must** be unique to be valid within Azure DNS services), selecting the relevant subscription, Resource Group etc.

    ![CreateKeyVault](images/lab6/Lab6-CreateKeyVault.png)

Deployment of a Key Vault should take less than a minute.

Proceed to step 6.2


#### 6.1.2 - Create a Key Vault using the Azure CLI

In the Azure Cloud Shell, ensure the shell is set to **Bash** and use the following command to create the Key Vault:

Parameters:

- **--resource-group**: The resource group used throughout the workshop
- **--name**: This is the name given to the new Key Vault. Ensure the naming standards shown above are followed
- **--sku**: Determines the pricing model used for the Key Vault. Use **standard**
- **--location**: The region the Application Gatway will be created in. Enter **westeurope**
    

Command:

```Bash
az keyvault create --resource-group <resource-group-name> --name <new-keyvault-name> --sku standard --location westeurope
```

### 6.2 - Prerequisites to go before running encryption

You can enable encryption by using a template, PowerShell cmdlets, or CLI commands. The following sections explain in detail how to enable Azure Disk Encryption.

*Important: It is mandatory to snapshot and/or backup a managed disk based VM instance outside of, and prior to enabling Azure Disk Encryption. A snapshot of the managed disk can be taken from the portal, or Azure Backup can be used. Backups ensure that a recovery option is possible in the case of any unexpected failure during encryption.*

There are some prerequistes to check before enabling disk encryption. They can be found here:
https://docs.microsoft.com/en-us/azure/security/azure-security-disk-encryption-prerequisites


We have summarized them for you here. 


**On Powershell**

1. Make sure you have PowerShell version 6 installed on your local machine.
2. Verify the installed versions of the AzureRM module. The AzureRM module version needs to be 6.0.0 or higher.

    ```PowerShell
    Get-Module AzureRM -ListAvailable | Select-Object -Property Name,Version,Path
    ```

3. If needed, update the Azure PowerShell module. Using the latest AzureRM module version is recommended (This will require administrative rights to the PowerShell session).

    ```PowerShell
    Update-Module -Name AzureRM
    ```
4. Install the Azure Active Directory PowerShell module

    ```
    Install-Module AzureAD
    ```

5. Verify the installed versions of the module

    ```
    Get-Module AzureAD -ListAvailable | Select-Object -Property Name,Version,Path
    ```
6. Set up an Azure AD app and service principal
    
    We need an Azure Active Directory (AAD) application that will be used to write secrets to KeyVault as an authentiation step. Also,  we need a secret of the AAD application that was created on the earlier step. Recommendation is to run through the powershell script that handles this
    
As a reference, I will use the following names for the AAD App name and client secret. Running through the script, this App will be registered with AAD and will be authorized to use KeyVault. This client secret will be written in KeyVault

```text
aadAppName: keyvault-dasanc-app
aadClientSecret: dasancsec
```
   
**On Az CLI:**
   
```
az ad sp create-for-rbac --name "ServicePrincipalName" --password "My-AAD-client-secret" --skip-assignment
```
    
Note: The appId returned is the Azure AD ClientID used in other commands. It's also the SPN you'll use for az keyvault set-policy. The password is the client secret that you should use later to enable Azure Disk Encryption. Safeguard the Azure AD client secret appropriately
    
7. Set the key vault access policy for the Azure AD app with Azure CLI

    ```
    az keyvault set-policy --name "MySecureVault" --spn "<spn created with CLI/the Azure AD ClientID>" --key-permissions wrapKey -- secret-permissions set
    ```
    
8. Set key vault advanced access policies

The Azure platform needs access to the encryption keys or secrets in your key vault to make them available to the VM for booting and decrypting the volumes. Enable disk encryption on the key vault or deployments will fail.

You can also set key vault advanced access policies through the Azure portal
Select your keyvault, go to Access Policies, and Click to show advanced access policies.
Select the box labeled Enable access to Azure Disk Encryption for volume encryption.
Select Enable access to Azure Virtual Machines for deployment and/or Enable Access to Azure Resource Manager for template deployment, if needed.
Click Save.

![image of key vault advanced](/images/keyvault-advancedset.PNG)

### 6.3 Enable encryption on existing or running VMs with Azure CLI

You have 3 options to enable VM encryption: Azure CLI, PowerShell commands or a script

### 6.3.1 Azure CLI

```bash
az vm encryption enable -g Sec-Foundation-MTC --name "sql-vm1" --disk-encryption-keyvault "KeyVault-MTC-Sec" --aad-client-id "David Sanchez" --aad-client-secret "<your-secret>"--volume-type ALL
```


### 6.3.2 Powershell

```PowerShell
$rgName = 'MySecureRg';
 $vmName = 'MySecureVM';
 $KeyVaultName = 'MySecureVault';
 $KeyVault = Get-AzureRmKeyVault -VaultName $KeyVaultName -ResourceGroupName $rgname;
 $diskEncryptionKeyVaultUrl = $KeyVault.VaultUri;
 $KeyVaultResourceId = $KeyVault.ResourceId;

 Set-AzureRmVMDiskEncryptionExtension -ResourceGroupName $rgname -VMName $vmName -DiskEncryptionKeyVaultUrl $diskEncryptionKeyVaultUrl -DiskEncryptionKeyVaultId $KeyVaultResourceId;
```

*Note: you can also run disk encryption with key encryption key (out of scope of this lab)*

**Finally, verify the disks are encrypted**
```
az vm encryption show --name "MySecureVM" --resource-group "MySecureRg"
```

![image od disk-enc](/images/disk-enc.PNG)


### 6.3.3 Use the script

You can also use the script, that runs all the previous commands for you
Use the AzureDiskEncryptionPreRequisiteSetup.ps1 on this repository, and run it on Powershell

The script will require the Resource Group name, KeyVault name, Location, Subscription ID, and AAD App name and client secret
We recommend using PowerShell ISE 

Full instructions are here: https://docs.microsoft.com/en-us/azure/security/quick-encrypt-vm-powershell

This should be the final result of the script

![sql vm encrypted](/images/sql-vm-encrypted.PNG)

Verify the disks are encrypted: To check on the encryption status of a IaaS VM, use the Get-AzureRmVmDiskEncryptionStatus cmdlet

```
Get-AzureRmVmDiskEncryptionStatus -ResourceGroupName <resource-group-name> -VMName <vm-name>

```
**Go back to Azure Security Center**

Finally, if we get back to Azure Security Center, on the recommendations panel we will no longer see the recommendation on the SQL VM to apply disk encryption (it will need some time to refresh the new status)


<< [Back to home page](/README.md)

<< [Previous Lab](lab-05-security-centre.md) . . . . . [Next Lab](lab-07-site-to-site-vpn.md) >>
