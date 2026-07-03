# Wiki.js + PostgreSQL — Infraestrutura de Produção com Docker Compose

Passo a passo completo para entregar o desafio.

## 1. Pré-requisitos

- Docker Desktop instalado (inclui Docker Compose).
- Git instalado.
- Conta no GitHub (ou GitLab).

Confirme no terminal:
```bash
docker --version
docker compose version
git --version
```

## 2. Estrutura de pastas

Crie uma pasta para o projeto e entre nela:
```bash
mkdir wikijs-docker
cd wikijs-docker
```

Dentro dela você terá estes arquivos (já prontos, veja os anexos):
```
wikijs-docker/
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```

## 3. Criar o `.env` real

O `.env.example` é só o modelo. Copie ele para criar o `.env` de verdade:
```bash
cp .env.example .env
```
Abra o `.env` e troque a senha por algo forte:
```
POSTGRES_DB=wikidb
POSTGRES_USER=wikiuser
POSTGRES_PASSWORD=uma-senha-bem-forte-aqui
```
Esse arquivo **não vai para o Git** (o `.gitignore` já cuida disso).

## 4. Entendendo o `docker-compose.yml` (para narrar no vídeo)

- **`db` (PostgreSQL)**
  - Não tem `ports:` mapeado → a porta 5432 não é exposta ao host. Só quem está na rede `wiki-network` enxerga o banco.
  - `volumes: db_data:/var/lib/postgresql/data` → garante que os dados do banco sobrevivem a um `docker compose down`.
  - `healthcheck` usa `pg_isready`, testando a cada 10s se o Postgres já aceita conexões.

- **`wiki` (Wiki.js)**
  - `depends_on: db: condition: service_healthy` → o Wiki.js só inicia depois que o healthcheck do banco reportar `healthy`. Isso resolve o problema de "subir antes da hora".
  - `ports: "3000:3000"` → é a única porta acessível pelo navegador.
  - `volumes: wiki_storage:/wiki/storage` → guarda uploads e módulos locais.

- **`networks: wiki-network`** → rede interna isolada. Os dois serviços conversam entre si usando o nome do serviço como hostname (`db`).

- **Variáveis `${...}`** → nenhuma senha fica escrita no `docker-compose.yml`; tudo vem do `.env`.

## 5. Subir o ambiente

```bash
docker compose up -d
```

Verifique o status (aguarde o `db` ficar `healthy` antes do `wiki` iniciar):
```bash
docker compose ps
```

Acompanhar logs, se quiser:
```bash
docker compose logs -f
```

## 6. Acessar o Wiki.js

Abra o navegador em:
```
http://localhost:3000
```
Siga o assistente de instalação: crie o usuário administrador e finalize a configuração inicial. Crie uma página de teste qualquer (ex: "Página de Teste - Persistência").

## 7. Testar a persistência de dados (parte obrigatória do vídeo)

```bash
docker compose down
docker compose up -d
```
Acesse `http://localhost:3000` de novo e confirme que a página criada **continua lá**. Isso prova que os Named Volumes funcionam (o `down` sem `-v` remove containers, mas não os volumes).

Cuidado: nunca rode `docker compose down -v` se quiser manter os dados — o `-v` apaga os volumes.

## 8. Subir para o Git

```bash
git init
git add .
git commit -m "Infraestrutura Wiki.js + PostgreSQL com Docker Compose"
git branch -M main
git remote add origin <URL_DO_SEU_REPOSITORIO>
git push -u origin main
```
Confirme que o `.env` **não aparece** no repositório (só o `.env.example`).

## 9. Roteiro sugerido para o vídeo (máx. 5 min)

Baseado na Opção B (Live Code dos Pontos Críticos), que é mais rápida de gravar:

1. **(0:00–0:30)** Mostre a estrutura de pastas já pronta e explique rapidamente a arquitetura de duas camadas.
2. **(0:30–2:00)** Grave ao vivo digitando o `healthcheck` do `db` e o `depends_on: condition: service_healthy` do `wiki`, explicando por que isso resolve a ordem de inicialização.
3. **(2:00–3:00)** Grave ao vivo a seção `networks` e explique por que o `db` não tem `ports:` — isolamento de rede.
4. **(3:00–3:30)** Mostre o `.env` (com a senha borrada/oculta na tela) e o `.gitignore`, explicando o "Zero Hardcoding".
5. **(3:30–4:15)** Rode `docker compose up -d`, mostre `docker compose ps` com o `db` como `healthy`, acesse `http://localhost:3000` no navegador.
6. **(4:15–5:00)** Teste de persistência: `docker compose down`, `docker compose up -d`, mostre a página que criou continua lá.

## 10. Checklist final (mapeado aos critérios de avaliação)

- [ ] Vídeo com no máximo 5 minutos, mostrando código sendo escrito (40%)
- [ ] Teste de persistência (down/up sem perder dados) demonstrado no vídeo (20%)
- [ ] `db` sem `ports:` expostas + rede interna `wiki-network` (15%)
- [ ] `depends_on` + `healthcheck` com `pg_isready` funcionando (15%)
- [ ] Sem senhas no `docker-compose.yml`, `.env` no `.gitignore`, `.env.example` no repositório (10%)
