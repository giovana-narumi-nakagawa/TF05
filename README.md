# TF05 - Sistema de Monitoramento e Automação

## Aluno
- **Nome:** Giovana Narumi Nakagawa
- **RA:** 6324523
- **Curso:** Análise e Desenvolvimento de Sistemas

## Funcionalidades
- Healthchecks inteligentes (HTTP, TCP, Database)
- Dashboard de monitoramento em tempo real
- Sistema de alertas (email, webhook)
- Automação completa de deploy
- Rollback automático
- Scripts de manutenção
- Backup automatizado

## Como Executar

### Pré-requisitos
- Docker e Docker Compose
- Bash (para scripts de automação)

### Execução Completa
```bash
git clone https://github.com/giovana-narumi-nakagawa/TF05.git
cd TF05

# Build automatizado
./scripts/build.sh

# Deploy automatizado
./scripts/deploy.sh

# Acessar dashboard
open http://localhost:3000