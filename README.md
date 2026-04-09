# devops-proyecto-3

## Kubernetes - Nginx + MySQL + phpMyAdmin

Despliegue de una aplicación completa en Kubernetes local con Minikube.

## Tecnologías

- Kubernetes (Minikube)
- Nginx Alpine
- MySQL 8
- phpMyAdmin

## Cómo desplegar

```bash
kubectl apply -f nginx-deployment.yaml
kubectl apply -f nginx-service.yaml
kubectl apply -f mysql-deployment.yaml
kubectl apply -f mysql-service.yaml
kubectl apply -f phpmyadmin-deployment.yaml
kubectl apply -f phpmyadmin-service.yaml
Acceso
bash
minikube service phpmyadmin
Usuario: root
Contraseña: root123

Verificar estado
bash
kubectl get pods
kubectl get services
Autor
luismigueles

text

---

## ✅ Guarda y sube

```powershell
git add README.md
git commit -m "docs: fix README formatting"
git push