## ssh
```
ssh -i <private_key> <user>@<ip> 
```


## docker 
```
docker ps
docker ps | grep <key>
docker logs -f <container_id>
```

## k8s

```
############################## Nodes ##############################
kubectl get nodes -n genctl  -o wide # list nodes

############################## Pods ##############################
kubectl get pod -n genctl  -o wide # list pods
kubectl get pods --all-namespaces
kubectl describe pod vm-instance-controller-5cbc7564d6-kgztf -n genctl

kubectl create -f z-compute-agent-deploy-iam.yaml

kubectl apply -f z-compute-agent-deploy-iam.yaml

kubectl logs -f compute-action-controller-698d69f7f9-btwr7 -n genctl


############################## label node ##############################
kubectl label no $NODE LabelKey-
kubectl get no -o wide --show-labels 
kubectl label node <compute_node_name> genctl.vmTaint=NoScheduleVM --overwrite # No scheduler node.  To stop the VM scheduler from scheduling on a node, add a label to the node:
kubectl label node <compute_node_name> genctl.vmTaint- # To remove the label genctl.vmTaint:
kubectl label node <compute_node_name> genctl.role.control=—
kubectl label node pok1-qz1-sr1-rk010-s05 genctl.role.compute=false --overwrite
kubectl label node <compute_node_name> genctl.profileClass=bz2f


kubectl describe configmap cm-compute -n genctl 

# update configmap to set loglevel=debug
kubectl patch configmap cm-compute -n genctl --type='json' -p='[{"op": "replace", "path": "/data/loglevel", "value": "debug"}]'
kubectl patch configmap cm-compute-z -n genctl --type='json' -p='[{"op": "replace", "path": "/data/loglevel", "value": "debug"}]'



## Scale down
kubectl -n genctl patch daemonset compute-agent-z -p '{"spec": {"template": {"spec": {"nodeSelector": {"non-existing": "true"}}}}}'

## Scale up 
kubectl -n genctl patch daemonset compute-agent-z --type json -p='[{"op": "remove", "path": "/spec/template/spec/nodeSelector/non-existing"}]'



# Show Status of all active compute actions, look for migrate commands:

kubectl get computeaction --namespace <vm-namespace> -o yaml




kubectl commands 

 kubectl get nodes

 kubectl apply –f migration.yaml

 kubectl get computeaction <computeaction> -n <namespace> -o json

 kubectl patch computeaction <ACTION> -n <NAMESPACE> -p '{"spec":{"shouldCancel":true}}'

 kubectl delete computeaction ops-mig123 -n genctl

 kubectl get vmmigration -n genctl

 kubectl get vmmigration opsmig1234 -n genctl -o json

 kubectl get virtualmachines –A

 kubectl get virtualmachine <vm-uuid> -n <vm-ns> -o json 



kubectl get VirtualDisk 7221-575ce453-6cae-42d3-bf45-fde6d9bb9a32-xpg86 -n 8c998e95615646bdae948214c4c8d8bc -o yaml


kubectl get VirtualNic 7221-d84bfc32-5f1b-4e58-a744-95a1f3de810d-w5p8b -n 8c998e95615646bdae948214c4c8d8bc -o yaml





For each "deployment" controller that you want to update, you will need to update the deploy object:

kubectl edit deploy -n genctl vm-instance-controller

in editor:

change the "image:" to "vm-instance-controller:dev"

change the "imagePullPolicy:" to "Never"



For each "dameonset" controller that you want to update, the command is different:

kubectl edit ds compute-agent -n genctl

as with the deployment controllers, in editor:

change the "image:" to "compute-agent:dev"

change the "imagePullPolicy:" to "Never"


```


############################## update pod 
docker load -i <image_name.tar>

```



## Git 
```

git remote add upstream git@github.com:MingxiaGuo/Computer-Science.git # 配置upstream


# 更新我自己的fork repository里面的master 分支，保证这个分支和remote master 同步，并且保证submodule的指针是和upstream 上的是一致的。
git checkout master
git fetch -p ; git fetch -p upstream
git merge upstream/master
git submodule update --recursive --init
git push (这一步相当于把我fork 出来的compute-workspace 的repository 同步成和upstream 最新的状态)
git pull
```