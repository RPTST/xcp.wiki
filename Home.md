Welcome to the my wiki!


How to Create a local ISO repository using the command line (CLI)

Create the directory:

`mkdir -p /opt/xensource/packages/iso`

Now, its time to create/register our new storage repository with XenServer:

`xe sr-create name-label ="ISO Repository" type=iso device-config:location=/opt/xensource/packages/iso device-config:legacy_mode=true content-type=iso`

The new storage repository was created. To list your XenServer storage repository run:

`xe sr-list`

Using the web UI you should be able to create an SMB / CIFS ISO Storage Repo in XOA by going to;
`New --> Storage --> Then select SMB from the "Select storage type" dropdown list`.
Then fill in all the other required details and you should be good to go.

For more info go to `https://xcp-ng.org/forum/`