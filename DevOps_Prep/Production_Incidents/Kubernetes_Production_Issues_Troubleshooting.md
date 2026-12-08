# POD STUCK IN PENDING
apiVersion: v1
kind: Pod
metadata:
 name: pending-pod
spec:
 containers:
 - name: nginx
   image: nginx:1.23
 nodeSelector:
   disktype: ssd



We can test this in KLLRCODA:

  <img width="527" height="454" alt="image" src="https://github.com/user-attachments/assets/8f4ee08d-24ca-4a67-99d9-bd9daff4df78" />

  vi pod-pending.yaml
  copy and paste the above manifest.yaml file in pod-pending.yaml file
  <img width="769" height="956" alt="image" src="https://github.com/user-attachments/assets/1ae33e4d-1e11-4a7d-8f57-93f080825693" />


  you can apply this manifest file:
  kubectl apply -f pod-pending.yaml
  pod/pending-pod created


<img width="556" height="440" alt="image" src="https://github.com/user-attachments/assets/4c09c2d4-0ad4-421b-96d5-2a8bf13e21cf" />

> kubectl get pods
> kubectl get pods -w  (this is to wait and see what is happening to pods)

<img width="717" height="644" alt="image" src="https://github.com/user-attachments/assets/f1883fc2-a915-491c-a8a7-bec927f2f1b9" />

lets wait and see if the pod is still in pending state:

<img width="784" height="892" alt="image" src="https://github.com/user-attachments/assets/e98e8aca-d117-46b0-8d80-322bca35c378" />

since the pod is still in pending state, we have to troubleshoot why it is in pending state?

Troubleshooting steps:

-> kubectl desctibe pod <pod-name>
> kubectl describe pod pending-pod

<img width="750" height="866" alt="image" src="https://github.com/user-attachments/assets/4ba4cf89-4e84-4286-aae0-100722fa85c5" />


<img width="1892" height="959" alt="image" src="https://github.com/user-attachments/assets/c7a9c38e-9167-4cbe-b799-97cf15fe884a" />

it is sayingh 0 of 2 nodes are available which didn't match Pod's node affinity/selector.
