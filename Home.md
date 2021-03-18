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



# Installing VM from CLI

Using xe commands 

`xe template-list`

This will should output a long list of useful templates.

Next we need the output list of storage repositories; the storage repository 'local storage'.

`xe sr-list`

Here we combine the output results to build the VM.  However no actual installation occurs at this point. This then outputs the UUID of the VM in the console. 

`xe vm-install template=<template> new-name-label=<name_for_vm> sr-uuid=<storage_repository_uuid>` 

`*example (xe vm-install template="Ubuntu Bionic Beaver 18.04" new-name-label="Ubuntu 18.04.3 Desktop amd64")`

Save the UUID and VM name you used some where easy to find.

`UUID=784b1b7f-0c13-4e9a-9d06-6a3edd9c90c2`

`NAME="Ubuntu 18.04.3 Desktop amd64"`


Now by executing the command 

`xe vm-list` 

We can see a list of VMs which are currently installed on the host, displaying UUIDs for each and their current state.

Now we look at the network.  

`xe network-list` or `xe network-list bridge=xenbr0 --minimal`

Here we list XenServer's networks and save desired network UUID you wish to attach to your new VM: 

This will outputs the UUID of the bridge xenbr0 which is the default bridge for a fresh install of XenServer. 

`xe network-list bridge=xenbr0 --minimal`

Here is an example of the output.

`xe network-list`

    > uuid ( RO)                : 23e21c78-dfa0-e6f4-9dcd-73da08870fe8                                                                                                                                                 
    >           name-label ( RW): Host internal management network
    >     name-description ( RW): Network on which guests will be assigned a private link-local IP address which can be used to talk XenAPI
    >               bridge ( RO): xenapi


    > uuid ( RO)                : ae1299a0-c0db-bf00-7702-7e4ab09e1abd
    >           name-label ( RW): Pool-wide network associated with eth0
    >     name-description ( RW): 
    >               bridge ( RO): xenbr0

***

We will use the Network for the eth0 port

`NETWORK=ae1299a0-c0db-bf00-7702-7e4ab09e1abd`

* example `xe vif-create vm-uuid=784b1b7f-0c13-4e9a-9d06-6a3edd9c90c2 network-uuid=ae1299a0-c0db-bf00-7702-7e4ab09e1abd mac=random device=0`

This creates a virtual network interface for the VM with a random MAC address.

Lastly, we will obtain the UUID of the virtual disk's so we can later update its size:

`xe vm-disk-list vm="$NAME"`

    > Disk 0 VBD:
    > uuid ( RO)             : 01ff5ffe-bde2-becc-ada1-9d1289e017a2
    >     vm-name-label ( RO): Ubuntu 16.04.1 Desktop amd64
    >        userdevice ( RW): 0


    > Disk 0 VDI:
    > uuid ( RO)             : 5eac954c-d6ce-4e0d-91de-85f9bd70123b
    >        name-label ( RW): 0
    >     sr-name-label ( RO): Local storage
    >      virtual-size ( RO): 10737418240

Record the UUID:

`VDI=5eac954c-d6ce-4e0d-91de-85f9bd70123b`


# NetInstaller

`xe vm-param-set uuid=<vm_uuid> other-config:install-repository=<http://http://archive.ubuntu.com/ubuntu/dists/precise-updates/>`

This will define the install location for the net installer of the OS.


# Increasing the size of the Cirtual Disk image

Lastly, update the size of your virtual disk. The below command will increase the size to 15GB:

`xe vdi-resize uuid=5eac954c-d6ce-4e0d-91de-85f9bd70123b disk-size=15GiB`

# Start a VM

`xe vm-start uuid=<vm_uuid>`

This will power on the VM and it will launch. 

Connect to the VM using: 

`xe console uuid=<vm_uuid>`

This will then bring up a dialogue saying that you've connected to the console of your VM. The above are some basic configurations required to start a new virtual machine. You may now also want to update the information concerning you CPUs and memory, however, you can do that anytime after you perform the actual OS installation. 


# More information

For more info go to [xcp-ng.org forums page](https://xcp-ng.org/forum/)