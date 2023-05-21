Welcome to the k8-notes wiki!

k get node
k get pod
k get svc
k get deploy
k get cm
k get serviceacount

--

k get node -o wide
k get pod -A (#list all pod in all the namespace)
k get pod --all-namespace
k get pod -n kube-system

--

k describe node node01
k describe pod nginx
k describe deploy nginx-deployment
k describe service

--

#Pod and Deployment
k run nginx --image=nginx

--

#Logs and troubleshooting
k logs -f nginx -n namespace
k logs -f nginx --previous

--

#Edit - pod,deploymeny and service
k edit pod nginx

------

#Create
k create -f pod.yaml

For static Pod
--restart=always

--watch command to watch



k create svc
k create cm time-config --from-literal=TIME_FRQ=10
k create deployment <name> --image= --replicas=2

#Replace and Delete
k delete pod nginx
k replace --force -f pod.yaml

------

#Rollout

k rollout status deployment/nginx-deployment
k rollout history deployment/nginx-deployment
k rollout undo deployment/nginx-deployment

------

#upgrade deployment to higher image version

k set image deployment/nginx-deployment nginx=nginx:1.1.1
k set image deployment frontend webapp=nginx/nginx:1.1.1

------

Schedule and Unschedule

k drain node01 --ignore-daemonsets
k uncordon node01

------

#How to run command inside the pod

k exec -it nginx -- cat /etc/log.txt
k exec nginx nslookup / dig / ip route / route / arp/ ifconfig
k exec -it nginx -- nslookup devang.com > /root/CKA/xyz.txt

> --dry-run=client

k run time-check --image=busybox -o yaml --dry-run=client -- /bin/sh -c "while true;do curl http:// ; sleep 1 ; done" > /tmp/save-log.txt

-----

CNI

k logs weave-net weave

-----

#ClusterIP range

cat /etc/k8/manifesto/kube-apiserver.yaml

-----

#How to set default env within namespace

k config set-context --current --namespace=xyz

-----

#nodeName: node01 --> on POD --> which state that this pod should placed on node01

-----

#etcd-backup

ETCDCTL_API=3 etcdctl --cacert=<trusted-ca-file> --cert=<cert-file> --key=<key-file> snapshot save <backup-file-location>

--cacert /etc/kubernetes/pki/etcd/ca.crt
--cert /etc/kubernetes/pki/etcd/server.crt
--key /etc/kubernetes/pki/etcd/server.key

-----
ETCDCTL_API=3 etcdctl snapshot restore --data-dir <data-dir-location> snapshotdb
ETCDCTL_API=3 etcdctl snapshot status --write-out=table snapshotdb

-----

#make defination file using yaml

k run nginx --image=nginx -o yaml > nginx-pod.yaml

----

#Scale deployent

k scale deployment 

----

#Set lables on Pod

k run nginx --image=nginx --labels="tier=msg"

-----

#Expose services to Pod

k expose pod nginx --port 6379 --name <service>
k expose deploy nginx --name nginx-serivce --type NodePort --port 8080

-----

#Node output in Json file

k get nodes -o json
k get nodes -o jsonpath='{.items[*].status[?(@.type=="")].nodeInfo}' > 

-----

To Create Ingress - we need

namespace
serviceacount
configmap

k create configmap ingress-nginx-controller -n namespace
k create serviceaccount ingress-nginx-sa -n namespace

k create ingress <ingress-name> -n namespace --rule="/wear=wear-service:8080"

-----

#Taint and Toleration

k taint node node01 app=blue:NoSchedule
k taint node node01 app=blue:NoSchedule-

k create role developer --resource=pod,svc,deploy --verb="*" -n namespace

-----

decode secret using jsonpath

k get secret <s-name> -n <name-space> -o jsonpath='{.data}'

echo 'xyz123' | base64 --decode
This is the Secret

--

container:
env:
 - name:
   value: 

------

