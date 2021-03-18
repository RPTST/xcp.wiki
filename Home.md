Welcome to the my wiki!


# How to Create a local ISO repository

# CLI

Using the command line

Create the directory:

`mkdir -p /var/opt/xen/ISO`

Now, its time to create/register our new storage repository with XenServer:

`xe sr-create name-label ="ISO Repository" type=iso device-config:location=/var/opt/xen/ISO device-config:legacy_mode=true content-type=iso`

The new storage repository was created. To list your XenServer storage repository run:

`xe sr-list`


# CIFS

Using a CIFS share

Run the following command to create the Storage Repository by using the following command:

`xe-mount-iso-sr //server/share -o username=arg,password=arg,domain=arg,sec=ntlmv2`

If using XenServer 7 or above append cache=none to the command:

`xe-mount-iso-sr //server/share -o username=arg,password=arg,domain=arg,sec=ntlmv2,cache=none`

* Note: Depending on the Security Mode used, you might need to use different “sec” options, which includes:

> * none - attempt to connection as a null user (no name)
> * krb5 - Use Kerberos version 5 authentication
> * krb5i -  Use Kerberos authentication and packet signing
> * ntlm - Use NTLM password hashing
> * ntlmi Use NTLM password hashing with signing
> * ntlmv2 Use NTLMv2 password hashing
> * ntlmv2i Use NTLMv2 password hashing with packet signing
> * ntlmssp - Use NTLMv2 password hashing encapsulated in Raw NTLMSSP message
> * ntlmsspi - Use NTLMv2 password hashing encapsulated in Raw NTLMSSP message, and force packet signing

***


# NFS

Using NFS file share

Run the following command to create the Storage Repository by using the following command:

`showmount -e 192.168.0.15`

`mount -t nfs 192.168.0.15:/iso /mnt/`

`xe sr-create name=iso type=iso content-type=iso device-config:location=192.168.0.15:/iso name-label=iso device-config:nfsversion=4`


# Web UI

Using the web UI

Create an SMB / CIFS / NFS ISO Storage Repo in XOA by going to;

`New --> Storage --> Then select SMB from the "Select storage type" dropdown list`.

Then fill in all the other required details and you should be good to go.



For more info go to [xcp-ng.org forums page](https://xcp-ng.org/forum/)