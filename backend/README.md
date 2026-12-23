# Backend & IA — MaternaIA (FastAPI)

## Responsabilidades (Stark)
- API RESTful em FastAPI (`POST /perfil`, `POST /chat`, `GET /historico`)
- Persistência local com SQLite
- Módulo de IA com prompt acolhedor, adaptado ao perfil (típico ou PCD) e avisos de segurança médica
- Dockerfile, `docker-compose.yml` e workflow de CI no GitHub Actions

## Fluxo de Branches
- `feat/back-api`, `feat/back-db`, `feat/ia-engine`, `chore/devops-ci`

## Rodando localmente
1. `cd backend`
2. Crie o ambiente virtual e instale: `pip install -r requirements.txt`
3. Configure a chave da IA no arquivo `.env`
4. `uvicorn main:app --reload`
Documentação automática (Swagger): `http://localhost:8000/docs`
