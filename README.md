# Meridian Pay ELK Pipeline

Audit technique et architecture de traitement de flux transactionnels.

## Description du Projet
Ce projet présente l'architecture d'un pipeline de données basé sur la stack **Elastic (ELK)** pour le traitement de logs bancaires. Il inclut la gestion de la résilience (dead-letter queue), le typage strict des données, et une interface de supervision Kibana.

## Structure du Dépôt
- `logstash/` : Pipeline d'ingestion conditionnelle et isolation des erreurs.
- `elasticsearch/` : Templates de mapping pour garantir l'intégrité des données financières.
- `kibana/` : Tableaux de bord de pilotage exécutif.
- `docs/` : Rapport d'audit complet (`Meridian_Pay_Audit_Post_Mortem.pdf`).

## Pré-requis
- Docker et Docker Compose installés.

## Lancement
Pour démarrer l'infrastructure complète :
```bash
docker-compose up -d
