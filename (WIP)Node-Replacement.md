# PCS: Node Replacement

### Configure Pacemaker Cluster

- [PCS Cluster Setup](https://github.com/Seagate/cortx-csm/wiki/corosync-pacemaker-setup)

### Replace node

- Poweroff faulty node
    - Put node on standby if node is still running
    - If node is already poweroff then ignore this step
```
$ pcs cluster standby <faulty-node>
$ poweroff
```

### Remove faulty node from cluster

- To add identical node to cluster we need to remove old node

```
$ pcs cluster node remove <faulty-node>
```

### Update hosts on nodes [new and working]

- Update `/etc/hosts`
```
<ip1>   srvnode-1
<ip2>   srvnode-2
```

### Configure New Node for Pacmaker setup

- Follow Step-[1 to 3] From [PCS Cluster Setup](https://github.com/Seagate/cortx-csm/wiki/corosync-pacemaker-setup)
- Authorize new node from working node
```
$ pcs cluster auth srvnode-1 srvnode-2
```
- Add node to cluster (Execute from `<working node>`)
```
$ pcs cluster node add `<new node>`
```

