## ssh
```
ssh -i <private_key> <user>@<ip> 
```
## scp
```
scp -i <id_rsa> [user@]SRC_HOST:]file1 [user@]DEST_HOST:]file2
```

## docker 
```
docker ps
docker ps | grep <key>
docker logs -f <container_id>
docker load -i <image_name.tar>
```

## k8s

```
############################## Nodes ##############################
kubectl get nodes -n <name_space>  -o wide # list nodes
kubectl describe node <node_name> -n <name_space> # describe node
kubectl get node -o wide --show-labels   # show label

############################## label node ##############################
kubectl label no $NODE LabelKey-
kubectl get no -o wide --show-labels 
kubectl label node <compute_node_name> genctl.vmTaint=NoScheduleVM --overwrite # No scheduler node.  To stop the VM scheduler from scheduling on a node, add a label to the node:
kubectl label node <compute_node_name> genctl.vmTaint- # To remove the label genctl.vmTaint:
kubectl label node <compute_node_name> genctl.role.control=—
kubectl label node pok1-qz1-sr1-rk010-s05 genctl.role.compute=false --overwrite
kubectl label node <compute_node_name> genctl.profileClass=bz2f

############################### annotate node ##################################  
kubectl annotate node --overwrite dal2-qz2-sr2-rk070-s13 genctl.reservedMemoryMiB=40960  

############################## Pods ##############################
kubectl get pod -n <name_space>  -o wide # list pods
kubectl get pods --all-namespaces
kubectl describe pod vm-instance-controller-5cbc7564d6-kgztf -n genctl
kubectl create -f z-compute-agent-deploy-iam.yaml
kubectl apply -f z-compute-agent-deploy-iam.yaml

kubectl -n genctl patch daemonset compute-agent-z -p '{"spec": {"template": {"spec": {"nodeSelector": {"non-existing": "true"}}}}}' ## Scale down
kubectl -n genctl patch daemonset compute-agent-z --type json -p='[{"op": "remove", "path": "/spec/template/spec/nodeSelector/non-existing"}]'  ## Scale up 

kubectl logs -f <pod_name> -n <name_space> # show pod log

############################### update configmap to set loglevel=debug ############################## 
kubectl patch configmap cm-compute -n genctl --type='json' -p='[{"op": "replace", "path": "/data/loglevel", "value": "debug"}]'
kubectl patch configmap cm-compute-z -n genctl --type='json' -p='[{"op": "replace", "path": "/data/loglevel", "value": "debug"}]'


############################### Resources ###############################
kubectl get computeaction <computeaction> -n <namespace> -o json
kubectl patch computeaction <ACTION> -n <NAMESPACE> -p '{"spec":{"shouldCancel":true}}'
kubectl delete computeaction ops-mig123 -n genctl
kubectl get virtualmachines –A
kubectl get virtualmachine <vm-uuid> -n <vm-ns> -o json 
kubectl get virtualmachine <vm-uuid> -n <vm-ns> -o yaml 
kubectl describe configmap cm-compute -n genctl 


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






## Git 
```

git remote add upstream git@github.com:MingxiaGuo/Computer-Science.git # 配置upstream
```

更新我自己的fork repository里面的master 分支，保证这个分支和remote master 同步，并且保证submodule的指针是和upstream 上的是一致的
```
git checkout master
git fetch -p ; git fetch -p upstream
git merge upstream/master
git submodule update --recursive --init
git push (这一步相当于把我fork 出来的compute-workspace 的repository 同步成和upstream 最新的状态)
git pull
```