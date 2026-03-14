# Ingress Lab Files + Quick Run

## 1) Enable ingress controller
```bash
minikube addons enable ingress
kubectl get pods -n ingress-nginx
kubectl get ingressclass
```

## 2) Deploy backend apps
```bash
kubectl apply -f 01-deployments-and-services.yaml
kubectl get deploy,svc
```

## 3) Apply each task file
### Task 2
```bash
kubectl apply -f 02-ingress-basic-path.yaml
kubectl get ingress
kubectl describe ingress basic-ingress
```

### Task 3
```bash
kubectl delete ingress basic-ingress
kubectl apply -f 06-ingress-full-lab.yaml
kubectl describe ingress lab-ingress
```

### Task 4
```bash
kubectl delete ingress lab-ingress
kubectl apply -f 03-ingress-host-based.yaml
kubectl describe ingress host-ingress
```

### Task 5
```bash
kubectl delete ingress host-ingress
kubectl apply -f 05-ingress-path-types.yaml
kubectl describe ingress pathtype-demo
```

### Task 6
```bash
kubectl delete ingress pathtype-demo
kubectl apply -f 04-ingress-default-backend.yaml
kubectl describe ingress ingress-with-default
```

## 4) Get ADDRESS
```bash
kubectl get ingress
```

خذ قيمة ADDRESS واستخدمها بدل `<ADDRESS>`.

## 5) Test examples
```bash
curl --resolve "myapp.local:80:<ADDRESS>" http://myapp.local/
curl --resolve "myapp.local:80:<ADDRESS>" http://myapp.local/api
curl --resolve "myapp.local:80:<ADDRESS>" http://myapp.local/admin
curl --resolve "api.myapp.local:80:<ADDRESS>" http://api.myapp.local
curl --resolve "admin.myapp.local:80:<ADDRESS>" http://admin.myapp.local
curl --resolve "other.myapp.local:80:<ADDRESS>" http://other.myapp.local
```

## Expected responses
- `/` -> `webapp-svc`
- `/api` -> `api-svc`
- `/admin` -> `admin-svc`
- unknown path with task 3 or unknown host with task 4 -> غالباً `404 Not Found`
- unknown path with task 6 -> `webapp-svc`
