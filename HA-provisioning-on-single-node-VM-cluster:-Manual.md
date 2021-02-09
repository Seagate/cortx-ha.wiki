# Pre-requisites:
1. Make sure that all cortx components except cortx-ha have been installed and configured.

2. Install cortx-py-utils if not installed already.

    [Install steps](https://github.com/Seagate/cortx-utils/tree/main/py-utils)
	
3. Install and setup Corosync/Pacamaker:

    3.1 Make sure /etc/hosts is reflected properly or DNS is updated to resolve host names.
    ```
	E.g.
	$ cat /etc/hosts
	10.230.241.214 srvnode-1
    ```
    3.2 Install EPEL Repository, corosync, pacemaker and pcsd.
    ```
	$ yum -y install epel-release
	$ yum -y install corosync pacemaker pcs
    ```	
    3.3 Enable pacemaker, corosync, and pcsd service
    ```
	$ systemctl enable pcsd
	$ systemctl enable corosync
	$ systemctl enable pacemaker
    ```	
    3.4 Start pcsd service
    ```
	$ systemctl start pcsd
    ```	
    3.5 Configure a password for the 'hacluster' user.
           **Here for given wiki "admin" is used as password.**
    ```
	$ echo <new-password> | passwd --stdin hacluster
    ```
	
# Install cortx-ha:
1. Add repository for Cortx
    ```
	$ yum-config-manager --add-repo <Link to the cortx_iso>
    ```
2. Install cortx-ha
    ```
	$ yum -y install cortx-ha
    ```
		
# Confstore for cortx-ha single node mini-provisioning:

If the confstore file exists already then follow just the steps (#1.2) herein for encrypting the password and
update the same in the existing file.

If the confstore file does not exist then:
1. Create a JSON configuration file which will be used by confstore as a backend.
    ```
	Example JSON file:
	{
	  "cluster": {
		"cluster_id": "123e4567-e89b-12d3-a456-426614174000",
		"server_nodes": {
		  "d77257ffb49f4263b57a62e85d91c9c9": "srvnode-1"
		}
	  },
	  "corosync-pacemaker": {
		"cluster_name": "cortx_cluster",
		"user": "hacluster",
		"secret": "gAAAAABgCSb6rPYYM_59JNS8hLAnQt-J1FniehFJ-XW6QGE2T38rSVXoE1VnUkSE5R2qh8NuAtvxs5SCQ8khTa2LmUnF2fBhYA=="
	  }
	}
    ```
    1.1 To get the machine id i.e. "d77257ffb49f4263b57a62e85d91c9c9" in above, run:
    ```
	$ cat /etc/machine-id
    ``` 
    Replace "d77257ffb49f4263b57a62e85d91c9c9" in the example JSON file with the output of this command.

    1.2 Encrypt the pacemaker cluster password.
        
    Open python3 prompt and run following commands:
    ```
	$ from cortx.utils.security.cipher import Cipher, CipherInvalidToken
	$ key = Cipher.generate_key(cluster_id, 'corosync-pacemaker')
    ```
    Here use cluster_id from the existing/above JSON file.
    ```
	$ encrypt_text = Cipher.encrypt(key, 'admin'.encode('ascii'))
    ```
    Here 'admin' is the password that we want to use (from step 3.5 above).
    ```
	$ print(encrypt_text)
	b'gAAAAABgCSb6rPYYM_59JNS8hLAnQt-J1FniehFJ-XW6QGE2T38rSVXoE1VnUkSE5R2qh8NuAtvxs5SCQ8khTa2LmUnF2fBhYA=='
    ```
    Add/update this encrypted password as "secret" in the existing/above JSON file.

    Save this file to some location on the VM e.g. //root/example_configV1.json

# cortx-ha mini-provisioning:

### HA:Post_Install
```
$ ha_setup post_install --config 'json:///root/example_configV1.json'
```
### HA:Config
```
$ ha_setup config --config 'json:///root/example_configV1.json'
```
With above two commands the cortx-ha should be provisioned. Following two commands are empty for now and provided just for the completeness.
### HA:Init
```
$ ha_setup init --config 'json:///root/example_configV1.json'
```
### HA:Test
```
$ ha_setup test --config 'json:///root/example_configV1.json'
```
If need to revert the cortx-ha configuration done through post_install and config commands then run:
### HA:Cleanup
```
$ ha_setup cleanup --config 'json:///root/example_configV1.json'
```

# Starting the cortx cluster:
````
$ cortx cluster start
````