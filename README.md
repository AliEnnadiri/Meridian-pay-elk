# Meridian Pay ELK Pipeline

Audit technique et architecture de traitement de flux transactionnels.

## Structure
- `logstash/` : Pipeline d'ingestion avec gestion du dead-letter (taux de rejet : 2,55%).
- `kibana/` : Dashboard d'analyse exécutive.

## Lancement
Pour démarrer l'infrastructure :
```bash
docker-compose up -d