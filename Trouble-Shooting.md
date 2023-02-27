## 1) Connection refused after restarting

Sometimes after you reboot the master node, connecting to the cluster using `kubectl` returns a connection refused error: 
```
>kubectl get pods
the connection to the server <host>:6443 was refused - did you specify the right host or port?
```
