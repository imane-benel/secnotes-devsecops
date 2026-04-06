# SecNotes (version vulnérable)

**Usage strictement pédagogique et local/lab.**
Ne jamais exposer cette application sur Internet ou dans un environnement de production.

## Objectif
SecNotes est une mini API Express + MongoDB conçue pour accompagner un support DevSecOps :
- GitLab CI/CD
- GitLab Runner local
- SonarQube local
- Docker
- Kubernetes local
- Terraform / AWS

## Vulnérabilités pédagogiques incluses
- V1: NoSQL Injection
- V2: Secrets en dur
- V3: Absence de validation d'entrée
- V4: IDOR / contrôle d'accès insuffisant
- V5: Dépendances obsolètes / vulnérables
- V6: Hashage faible (MD5)
- V7: Dockerfile non sécurisé
- V8: Logs trop verbeux
- V9: Secrets Kubernetes en clair (base64)
- V10: CORS trop permissif

## Démarrage rapide
```bash
npm install
docker run -d --name secnotes-mongo -p 27017:27017 mongo:6
npm start