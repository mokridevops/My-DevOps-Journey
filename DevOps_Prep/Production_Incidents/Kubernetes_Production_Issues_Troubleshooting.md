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


  

