Because of the complexities outlined in the Domain Join Process Overview, the basic delegation procedure described in the Delegation of Control Overview is not sufficient. Additional modifications are required to ensure that a computer account can join the domain in all circumstances. The following procedure can be performed either at the root of the domain, the Computers OU, or one or more specific OUs.
We recommend designating a specific OU to hold all subordinate AD Bridge joined systems and that delegation is granted over this OU. This is the preferred method since scoping the location for an account to create computer objects in the domain is more secure. Additionally, joining systems directly to a targeted OU ensures that they will receive the appropriate security and configuration setting (for example, GPO) without delay.
For more information about the basic rights required for joining a computer to a specific OU, please see the following knowledgebase article from Microsoft under the section “Users cannot join a computer to a domain”: https://support.microsoft.com/en-us/help/932455
Following the KB article grants the minimum required rights to limit any errors on domain join. However,AD Bridge requires additional rights not required natively by Windows systems. While domain join errors may not be immediately present when following the KB article only, we recommend you complete the procedure below to ensure optimal operation of AD Bridge.
Granting a user or group Full Control to all computer objects in a subset of the directory (Container or OU) can be sufficient. This might conflict with the desired security policy of the organization. The following procedure outlines the minimal rights required by AD Bridge to work in all join scenarios.
To delegate control, first identify a specific user or (preferably) group with the right to join. Then, using Active Directory Users and Computers, perform the following tasks:
	1. Right-click the OU to add computers to, and then click Delegate Control.
	2. In the Delegation of Control Wizard, click Next.
	3. Click Add to add a user or group to the Selected users and groups list, and then click Next. We strongly recommend using a group, even if that group only contains one user.
	4. On the Tasks to Delegate page, click Create a custom task to delegate, and then click Next.
	5. Click Only the following objects in the folder,
		○ From the list, select Computer objects.
		○ Select the following options below the object list:
			§ Create selected objects in this folder
			§ Delete selected objects in this folder
	6. Click Next.
	7. In the Permissions list, select the General and Property-Specific check boxes.
	8. Select the required permissions shown in the table below.
	9. Click Next, and then click Finish.
Permissions
	• Read permissions are not absolutely required, but preferred since Write permissions are granted.
	• Using a Write permission allows any value to be placed in the attribute without validation. Using only a Validated Write permission might be more secure. However, this might limit AD Bridge's ability to create hashed names when conflicts occur.
For more information on the Microsoft requirements, please see https://support.microsoft.com/en-us/help/932455.
Permission	Microsoft Requirement	AD Bridge Requirement
Reset Password	X	 
Read and write Account Restrictions	X	 
Validated write to DNS host name	X	 
Validated write to service principal name	X	 
Read Description	 	X
Write Description	 	X
Read dNSHostName	 	X
Write dNSHostName	 	X
Read msDS-SupportedEncryptionTypes	 	X
Write msDS-SupportedEncryptionTypes	 	X
Read Operating System	 	X
Write Operating System	 	X
Read Operating System Version	 	X
Write Operating System Version	 	X
Read operatingSystemServicePack	 	X
Write operatingSystemServicePack	 	X
Read operatingSystemHotFix	 	X
Write operatingSystemHotFix	 	X
Read servicePrincipalName	 	X
Write servicePrincipalName	 	X
Delegate Control to Move Computer Objects on Rejoin
AD Bridge supports the ability to target a computer to a specific OU at join time. If the delegation procedure specified in the previous section has been performed, users will be able to join new computer objects in all scenarios, including a targeted OU. However, when attempting to re-join a computer with an existing object already in AD (including pre-staged computer objects), additional complications can arise when requesting a targeted OU.
When rejoining the domain and targeting a specific OU (using the domainjoin-cli --ou parameter), LDAP requests a move on the computer object in the AD hierarchy (even if specifying the same OU the object already resides). The modification of the object requires the ability to write to specific attributes of the object which will need to be properly delegated.
To allow rejoins when using the targeted --ou parameter the appropriate modDNRequest LDAP operations need to be performed on the existing object. The following permissions must be delegated:
	• DELETE_CHILD on the source container or DELETE on the object being moved
	• CREATE_CHILD on the destination container.
	• WRITE_PROP on the object being moved for two properties: name/Name and cn (or whatever happens to be the cn: RDN attribute for the class. For example, ou for organizational units).
The DELETE_CHILD and CREATE_CHILD are standard permissions granted to an OU if the steps in “Delegate Control to Join AD Bridge Computers to the Domain” are followed (specifically Step #5). Ensure these permissions are granted on any additional OUs the computer objects will be moved between.
The WRITE_PROP permissions need to be assigned using ADSIEdit as the necessary permissions are not exposed using Active Directory Users and Computers.
To use ADSIEdit to set the appropriate WRITE_PROP permissions, perform the following on each required OU:
	1. Launch adsiedit.msc.
	2. Connect to the Default Naming Context for the domain.
	3. Right-click the OU and choose Properties.
	4. Click the Security tab.
	5. Click Advanced.
	6. Click Add to add the security principal.
	7. Enter the group name to delegate and click OK.
	8. Select the Properties tab.
	9. From the menu, select Descendent Computer Objects.
	10. Select the following Allow permissions:
		○ Read and Write canonicalName
		○ Read and Write name
		○ Read and Write Name
Click OK on all open dialog boxes.