Operating System: Server 2019 GUI

IP Address: 172.16.1.14

Notes: 

Server Manager GUI with access to the resources provided by the domain controllers 

- DNS

- Active Directory Domain Services

- User Management

- Group Policy 

Step-by-Step Instructions on how to set a corporate wallpaper. 

1. Prepare the Wallpaper File

    Go into properties with your file and share it to the follwoing groups: 

![image](https://github.com/user-attachments/assets/a966b6d5-dd76-4625-b761-15faa6660475)


2. Open Group Policy Management Console (GPMC)

    On your domain controller, open the GPMC:

        Start > Administrative Tools > Group Policy Management.

3. Create and Link a New GPO

    In GPMC, right-click your domain or the target Organizational Unit (OU), then select Create a GPO in this domain, and Link it here…

    Name the GPO (e.g., "Desktop Wallpaper Policy").

4. Edit the GPO

    Right-click the new GPO and select Edit.

    Navigate to:
    User Configuration > Policies > Administrative Templates > Desktop > Desktop

    Double-click Desktop Wallpaper.

5. Configure the Wallpaper Setting

    Set the policy to Enabled.

    In the Wallpaper Name field, enter the UNC path to your wallpaper image.

    Select the desired Wallpaper Style (Fill, Fit, Stretch, Tile, Center).

Click Apply and then OK.

6. (Optional) Prevent Users from Changing the Wallpaper

    Navigate to:
    User Configuration > Policies > Administrative Templates > Control Panel > Personalization

    Double-click Prevent changing desktop background.

    Set to Enabled and apply.

7. Link the GPO to the Appropriate OU

    In GPMC, ensure the GPO is linked to the OU containing the users you want to target.

        Note: The wallpaper policy applies to users, not computers, so the OU must contain user accounts.

8. Update Group Policy on Client Machines

    On client machines, run the following command in Command Prompt to apply the new policy immediately:

`gpupdate /force`

Alternatively, have users log off and log back in, or restart their machines.