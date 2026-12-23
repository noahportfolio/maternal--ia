# Frontend — MaternaIA (Angular)

## Divisão de Pastas (para evitar conflitos)
- **Capitão:** `src/app/core/`, `src/app/pages/perfil/`, `src/app/pages/historico/`
- **Amanda:** `src/app/pages/chat/`, `src/app/shared/`

## Fluxo de Branches
- Capitão usa prefixo: `feat/front-setup`, `feat/front-perfil`, `feat/front-historico`
- Amanda usa prefixo: `feat/front-chat`, `feat/front-acessibilidade`, `feat/front-ui`

## Rodando localmente
1. `cd frontend`
2. `npm install`
3. `ng serve`
Acesse em `http://localhost:4200`.

*Dica:* Enquanto o backend finaliza, use os dados fictícios (mocks) definidos no contrato da API.

RESUMO ABAIXO

´´´

### Membro	Área	Pastas / Escopo Exclusivo
Capitão	|Frontend (Estrutura, Perfil & Histórico)	|frontend/src/app/core/, frontend/src/app/pages/perfil/, frontend/src/app/pages/historico/ | serviços HTTP (RxJS) e rotas.
Amanda	|Frontend (Chat, UI & Acessibilidade)	|frontend/src/app/pages/chat/, frontend/src/app/shared/components/, estilos globais (alto contraste, mobile-first) e leitura em voz alta (Web Speech API).

´´´ 

### Fluxo de Branches no GitHub
main — Código estável (protegida, só entra via Pull Request aprovado).
develop — Branch de integração onde todos juntam o trabalho da semana.
Branches individuais (criadas a partir da develop):
Capitão: feat/front-setup, feat/front-perfil, feat/front-historico, feat/front-api-service
Amanda: feat/front-chat, feat/front-acessibilidade, feat/front-leitura-voz, feat/front-design-system