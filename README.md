TASK 5: Build a Kubernetes Cluster Locally with Minikube
-----------------------------------------------------------
1. Install Prerequisites:
   - Docker
   - kubectl
   - Minikube

2. Start Minikube:
   minikube start --driver=docker
   kubectl get nodes

3. Create Deployment:
   kubectl apply -f deployment.yaml
   kubectl get deployments
   kubectl get pods

4. Create Service:
   kubectl apply -f service.yaml
   kubectl get svc

5. Access App:
   minikube service my-app-service

6. Scale Deployment:
   kubectl scale deployment my-app --replicas=4
   kubectl get pods

7. Describe & Logs:
   kubectl describe pod <pod-name>
   kubectl logs <pod-name>

Deliverables:
- Screenshots of kubectl get pods, get svc, and browser view.
