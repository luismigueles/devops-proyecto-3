echo "# devops-proyecto-3" > README.md
echo "## Kubernetes - Nginx + MySQL + phpMyAdmin" >> README.md
echo "" >> README.md
echo "### Cómo desplegar" >> README.md
echo '```bash' >> README.md
echo "kubectl apply -f nginx-deployment.yaml" >> README.md
echo "kubectl apply -f nginx-service.yaml" >> README.md
echo "kubectl apply -f mysql-deployment.yaml" >> README.md
echo "kubectl apply -f mysql-service.yaml" >> README.md
echo "kubectl apply -f phpmyadmin-deployment.yaml" >> README.md
echo "kubectl apply -f phpmyadmin-service.yaml" >> README.md
echo '```' >> README.md
powershell
git add README.md
git commit -m "docs: add README"
git push