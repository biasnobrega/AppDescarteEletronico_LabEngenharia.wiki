Link da apresentação: https://canva.link/neaisav62klhfm7
<img width="1123" height="748" alt="Screenshot 2026-09-24 at 16 48 53" src="https://github.com/user-attachments/assets/f4ac6c74-126e-42ba-9585-4dc7f42c1d6d" />


## Frontend estático: S3 + CloudFront

**Decisão:** o site estático (welcome, login, bundle React) é hospedado em um bucket S3 privado, servido pela internet através do CloudFront (CDN).

**Motivos:**

1. **HTTPS obrigatório.** O login federado com Google via Cognito segue o OAuth 2.0, que exige HTTPS. Além disso, navegadores bloqueiam chamadas HTTPS para o API Gateway quando a página é servida por HTTP (mixed content). O CloudFront provisiona certificado automaticamente; o S3 sozinho não entrega HTTPS de forma prática.

2. **Bucket S3 isolado da internet pública.** Com Origin Access Control (OAC), o bucket permanece privado — só a distribuição CloudFront pode ler os objetos. O site segue público para o usuário final, mas o armazenamento nunca é acessado diretamente, reduzindo o vetor de ataque.

3. **Cache em edge locations.** O bundle fica cacheado em PoPs próximos ao usuário (São Paulo, Rio, Fortaleza). O ganho de latência é modesto nesta aplicação — o gargalo real está na inferência do Bedrock no scan, e a CDN não afeta esse caminho — mas o cache reduz custo de bandwidth do S3 e melhora carregamentos iniciais e novos releases.

**Custo:** dentro do free tier nos primeiros 12 meses (1 TB de saída/mês via CloudFront). Após o período gratuito, CloudFront + S3 sai mais barato que servir direto do S3, dado o custo menor de transferência via CDN.

## API + Compute: API Gateway HTTP API + Lambda

**Decisão:** A API do Ecotech é servida por **API Gateway HTTP API** com autorização JWT nativa do Cognito, encaminhando requests para funções **AWS Lambda** em Node.js 20 sobre arquitetura ARM (Graviton). Cada endpoint do app (`/scan`, `/collection-points`, `/pickups`, `/me/history`) corresponde a uma Lambda dedicada.

**Motivos:** 

1. **Pay-per-request casa com tráfego irregular.** Lambda cobra por invocação e milissegundo de execução. Fora dos requests, nada roda e nada é cobrado — o que mantém o custo em praticamente zero para um projeto pessoal de uso esporádico.

2. **Integração nativa com Cognito e IAM.** O API Gateway HTTP API valida o JWT do Cognito automaticamente (JWT Authorizer) antes de acionar a Lambda. Cada Lambda tem uma execution role IAM com o mínimo de permissões que ela realmente precisa (princípio de menor privilégio).

3. **Sem servidor pra manter.** Não há EC2 pra atualizar, escalar ou reiniciar. Deploy é upload de um pacote. ARM Graviton entrega ~20% de economia frente a x86 com performance equivalente em Node.js.

**Alternativas descartadas:** 
- **ECS Fargate / EC2 / App Runner:** cobram por hora rodando, mesmo em idle. Inviável pra tráfego irregular de projeto pessoal.
- **Uma Lambda única com router (Hono/Fastify):** simplifica deploy, mas mistura permissões IAM entre endpoints. Uma Lambda por endpoint mantém o princípio de menor privilégio.
- **API Gateway REST API:** ~70% mais caro que HTTP API, com features (Lambda authorizer complexo, request validation avançada) que o Ecotech não precisa.

**Custo:** Free tier permanente: 1M invocações de Lambda por mês + 400.000 GB-s; 1M requests/mês no API Gateway HTTP API nos primeiros 12 meses. Um projeto pessoal fica muito abaixo desses limites.

**Observação:** Cold start (~200–800 ms na primeira invocação após inatividade) não é otimizado neste estágio: a latência do scan é dominada pela inferência do Bedrock (2–5 s), então cold start é insignificante em comparação.

## Modelo de IA para identificação: Amazon Bedrock (Nova Lite)

**Decisão:** A identificação de resíduos por foto é feita via **Amazon Bedrock**
com o modelo **Nova Lite**, invocado pela Lambda `/scan`. Sem
treinamento próprio: **prompt engineering** identifica o item, e a
tabela de referência do banco (ver ADR 04) calcula preço.

**Motivos:**

1. **Modelos de fundação já reconhecem eletrônicos e cabos** de cara
   — foram treinados em bilhões de imagens. Isso elimina o custo de
   coletar dataset e treinar modelo próprio.

2. **Bedrock dá acesso gerenciado a vários modelos com uma única
   API.** Trocar de Nova Lite pra Nova Pro ou Claude Haiku é mudar
   um parâmetro, não migrar de serviço.

3. **Identificação e precificação separadas.** O modelo diz *o que*
   é o item; a tabela do banco diz *quanto vale*. Evita alucinação
   de preço e permite usar o modelo mais barato.

**Alternativas descartadas:**

- **Rekognition DetectLabels:** só devolve labels genéricas ("phone",
  "computer"), sem descrever materiais.
- **Rekognition Custom Labels / fine-tuning:** exigem dataset próprio
  e cobram por hora rodando. Sem retorno claro nesta fase.
- **Nova Micro:** não suporta imagem.

**Custo:** Com Nova Lite, cada scan sai por fração de centavo. 1000 scans em
desenvolvimento ficam abaixo de US$ 1.


## Banco de dados relacional: RDS PostgreSQL

**Decisão:** Todos os dados persistentes do Ecotech (usuários, histórico de scans,
pontos de coleta, agendamentos e as tabelas de referência de materiais
e preços) ficam em uma única instância **Amazon RDS for PostgreSQL**
no tipo `db.t4g.micro` (ARM Graviton). A extensão **PostGIS** é
habilitada para consultas geográficas.

**Motivos:**

1. **Os dados são relacionais por natureza.** Um usuário tem muitos
   scans; um usuário faz muitos agendamentos; um agendamento aponta
   pra um ponto de coleta; um scan referencia um tipo de resíduo que
   se decompõe em materiais. SQL foi feito exatamente pra esse modelo
   — `JOIN`, filtros compostos e agregações ficam triviais.

2. **PostGIS resolve queries geográficas.** "Pontos de coleta a menos
   de 5 km do usuário que aceitam determinado material" vira uma query
   direta com índice espacial, sem precisar de serviço extra (Amazon
   Location) ou modelagem manual de geohash.

3. **Custo controlado com portabilidade.** RDS Postgres tem free tier
   de 12 meses (750h/mês da instância + 20 GB de storage), custo baixo
   depois disso, e o engine é open-source — dá pra migrar pra fora da
   AWS sem reescrever nada, se um dia quiser.

**Alternativas descartadas:**
- **DynamoDB:** mais barato (free tier permanente), mas exige planejar Global Secondary Indexes por padrão de acesso. Filtros flexíveis e
 JOINs viram múltiplas operações no cliente. Ganho de custo não compensa a fricção pro modelo relacional do Ecotech.
- **Aurora Serverless v2:** sem free tier; mesmo com *scale to zero* recente, cobra storage sempre. Justifica-se em cargas com alta variação — não é o caso.
- **Aurora provisioned:** overkill absoluto pro volume esperado.
- **RDS MySQL / MariaDB:** viáveis, mas Postgres traz PostGIS de fábrica e melhor suporte a tipos JSON, `ENUM` e constraints avançadas.

**Custo:** Dentro do free tier nos primeiros 12 meses (`db.t4g.micro` + 20 GB gp3 + 20 GB backup). Depois disso, aproximadamente US$ 12/mês com a instância ligada 24/7 — pode ser reduzido desligando a instância fora de janelas de uso.

## Backend

### Linguagem e runtime: TypeScript sobre Node.js 20 LTS

**Decisão:** Todo o backend do Ecotech é escrito em **TypeScript** e executa no runtime **Node.js 20 LTS**, tanto em desenvolvimento (Fastify local no Codespaces, TG2) quanto em produção (AWS Lambda, TG3). O código fonte vive em `backend/src/*.ts` e é executado em dev com `tsx watch` (sem passo de build) e empacotado como JavaScript ES Modules pro deploy em Lambda.

**Motivos:**

- **Mesma linguagem do frontend.** O frontend já é React + TypeScript. Manter TypeScript no backend elimina troca de contexto, permite compartilhar tipos de domínio (ex.: `ScanResult`, `CollectionPoint`) via arquivos `.ts` versionados e reduz bugs de contrato entre API e UI.
- **TypeScript pega erros antes de subir pra nuvem.** Em serverless, um bug só aparece depois do deploy e consome ciclo de CloudWatch pra diagnosticar. Tipagem estática elimina a maior parte desses erros no editor.
- **Node 20 é LTS e suportado em todos os runtimes da AWS Lambda.** Sai de free tier mais lento, tem suporte nativo a `fetch`, Web Streams e ESM, e é o runtime recomendado pela própria AWS pra novas Lambdas.
- **Ecossistema maduro pros serviços que o Ecotech usa.** `@aws-sdk/client-bedrock-runtime`, `pg`, `fastify` e `node-pg-migrate` são todos first-class em Node e mantidos ativamente.

**Alternativas descartadas:**

- **Python 3.12:** excelente pra IA e muito usado em Lambda, mas obrigaria o time a manter duas linguagens e dois ecossistemas de tipagem (TypeScript no front + mypy no back). Ganho de familiaridade com SDKs de ML não compensa o overhead.
- **Go:** cold start de ~100 ms e binários pequenos são atraentes, mas afasta do frontend, exige reescrita de todos os tipos compartilhados e adiciona uma curva de aprendizado desnecessária pro escopo do TG.
- **JavaScript puro (sem TypeScript):** elimina o `tsc`, mas perde a tipagem que é o principal ganho de produtividade descrito acima.

**Custo:** zero. Runtime e linguagem são gratuitos; o custo real é o do serviço de compute (Lambda), coberto na seção abaixo.

---

### Framework HTTP: Fastify 5

**Decisão:** O servidor HTTP é construído com **Fastify 5**. No TG2 ele roda standalone escutando em `0.0.0.0:3001` dentro do Codespaces. No TG3, cada Lambda importa só os handlers e o Fastify pode ser mantido como roteador interno (via `@fastify/aws-lambda`) ou substituído por handlers puros do runtime — a lógica de negócio não muda.

**Motivos:**

- **Performance alta com baixo overhead.** Fastify é consistentemente ~2x mais rápido que Express em benchmarks de JSON, o que importa duplamente em Lambda, onde cada milissegundo é cobrado.
- **Validação de schema nativa com JSON Schema.** Dá pra declarar body/query/params e Fastify valida automaticamente antes do handler rodar — sem precisar de Zod/Joi como dependência extra.
- **Logger estruturado embutido (Pino).** JSON logs saem prontos pro CloudWatch Logs Insights, sem configurar nada.
- **Tipagem TypeScript de primeira classe.** `FastifyInstance`, `FastifyRequest<{ Body: X }>` etc. integram com o resto do código tipado.

**Alternativas descartadas:**

- **Express 5:** padrão histórico do Node, mas mais lento, sem validação integrada e com tipagem comunitária (não oficial).
- **Hono:** mais rápido que Fastify e ótimo em edge runtimes, mas o ecossistema de plugins é bem menor; Fastify tem plugins oficiais pra Postgres, auth, rate limit, etc.
- **Handler puro de Lambda sem framework:** possível, mas obrigaria a reimplementar roteamento, parsing de body e validação em cada função. Em dev (TG2) o Fastify ainda é necessário pra ter um servidor local.
- **NestJS:** opinionated e com DI/decorators que fazem sentido em monolitos grandes; peso excessivo pra um backend com ~4 endpoints.

**Custo:** zero. Dependência open-source, nenhum serviço associado.

---

### Acesso ao banco: driver `pg` (node-postgres)

**Decisão:** O acesso ao PostgreSQL é feito com o driver oficial **`pg` (node-postgres)** usando um `Pool` de conexões reutilizado entre invocações. A connection string vem da env var `DATABASE_URL` (`postgres://ecotech:ecotech@localhost:5432/ecotech` em dev, Secret do Secrets Manager em produção). Não há ORM — queries são SQL puro.

**Motivos:**

- **SQL puro é mais previsível que ORM.** O time já consegue escrever a query exata que quer, com `JOIN`, `WHERE ST_DWithin(...)` do PostGIS, agregações e CTEs sem lutar contra abstrações. Query lenta é diagnosticada direto no `EXPLAIN ANALYZE`.
- **Pool reutilizável entre invocações Lambda.** Declarar o `pg.Pool` no escopo do módulo (fora do handler) permite que invocações subsequentes na mesma execution environment reaproveitem conexões abertas, cortando latência de conexão em warm starts.
- **Driver oficial, mantido pelo mesmo mantenedor do pg-promise e do próprio PostgreSQL em Node.** Zero camadas intermediárias.
- **PostGIS funciona de forma transparente.** Queries espaciais são apenas strings SQL; o driver retorna GeoJSON ou WKT normalmente.

**Alternativas descartadas:**

- **Prisma:** ótimo DX e type-safety, mas gera overhead de cold start (~100–200 ms adicionais) por causa do engine binário, não suporta PostGIS nativamente e precisa de workaround pra extensões.
- **Drizzle ORM:** mais leve que Prisma e TypeScript-first, mas ainda assim adiciona uma camada entre o código e o SQL que não traz ganho real num backend pequeno. Pode ser reconsiderado se o número de queries crescer muito.
- **TypeORM / Sequelize:** APIs mais antigas, documentação inconsistente e tipagem mais fraca.

**Custo:** zero. Driver open-source. O custo relevante é o da instância RDS, coberto em ADR 04.

---

### Migrations: node-pg-migrate

**Decisão:** Mudanças de schema são versionadas como arquivos SQL em `backend/migrations/` e aplicadas pela ferramenta **node-pg-migrate** via `npm run migrate:up`. Cada migration tem `up` e `down`, e o próprio seed inicial (tabela `hello_messages` do TG2, futuras tabelas de materiais e preços) entra como migration.

**Motivos:**

- **Schema fica no git.** Qualquer dev clona o repo, roda `npm run migrate:up` e tem o banco idêntico ao de todo mundo. Nada depende de um dump manual.
- **Rollback declarado.** Como cada migration tem `down`, dá pra reverter em caso de problema sem restaurar backup.
- **Compatível com CI/CD.** No TG3, uma Lambda `migrator` ou um step do pipeline aplica as migrations antes de promover a nova versão da API.
- **SQL direto, sem DSL proprietária.** Não precisa aprender uma linguagem intermediária como no Prisma Migrate ou no Flyway Java.

**Alternativas descartadas:**

- **Prisma Migrate:** acoplada ao Prisma Client (descartado acima).
- **Flyway / Liquibase:** padrão enterprise, mas obrigam Java no ambiente — adiciona complexidade sem ganho real.
- **Scripts SQL manuais:** não têm ordenação nem rastro de o que já rodou. Cedo ou tarde alguém roda a mesma migration duas vezes.

**Custo:** zero. Open-source.

---

### Compute em produção: API Gateway HTTP API + AWS Lambda (Node.js 20, ARM Graviton)

**Decisão:** Em produção (TG3), o backend é um conjunto de **funções AWS Lambda em Node.js 20 na arquitetura ARM (Graviton)**, disparadas por um **Amazon API Gateway HTTP API**. Cada endpoint do app corresponde a uma Lambda com responsabilidade única: `POST /scan` (foto → Bedrock → RDS), `GET /collection-points` (pontos próximos via PostGIS), `POST /pickups` (agendamentos) e `GET /me/history` (histórico do usuário). O API Gateway valida o JWT do Cognito via JWT Authorizer antes de encaminhar, e cada Lambda tem uma execution role IAM separada que concede acesso só ao que ela precisa (Bedrock, RDS, CloudWatch).

**Motivos:**

- **Modelo pay-per-request.** Lambda cobra por invocação e por milissegundo de execução. Fora dos requests, nada roda e nada é cobrado — pro tráfego irregular de um projeto de TG/portfólio, o custo fica em praticamente zero, enquanto um servidor sempre ligado cobraria o mês inteiro mesmo sem uso.
- **Integração nativa com o resto da stack.** API Gateway HTTP API faz a validação do JWT do Cognito sem código de autenticação manual, e IAM controla via execution role o que cada Lambda enxerga. A função de histórico, por exemplo, não ganha acesso ao Bedrock — princípio do menor privilégio sai de graça.
- **Uma Lambda por endpoint em vez de router único.** Uma Lambda monolítica com Fastify simplificaria o deploy, mas misturaria permissões IAM (a função de histórico teria acesso ao Bedrock sem motivo). Com uma Lambda por rota, cada permissão é escopada ao que o endpoint realmente usa.
- **ARM Graviton é ~20% mais barato** que x86, com performance equivalente ou melhor em Node.js. Ativação é uma flag no deploy, sem alteração de código.
- **Sem gerenciamento de servidor.** Não existe EC2 pra patchear, escalar ou reiniciar. Deploy é upload de zip, e a AWS escala de 0 a N invocações concorrentes sozinha.
- **Cold start não é problema aqui.** A primeira invocação após inatividade leva ~200–800 ms, mas o tempo do `/scan` é dominado pela inferência do Bedrock (1–2 s com Nova Lite). Pagar Provisioned Concurrency pra eliminar cold start não se justifica neste estágio.

**Alternativas descartadas:**

- **ECS Fargate:** cobra por hora rodando mesmo sem tráfego. Faria sentido pra um backend com uso contínuo e previsível — não é o caso.
- **EC2:** exige gerenciar patching, auto scaling e reinícios manualmente. Custo fixo e trabalho operacional desproporcionais pro volume esperado.
- **App Runner:** mais simples que ECS, mas ainda cobra por hora de container ativo. Perde pro pay-per-request da Lambda neste tráfego.
- **Backend Node.js 24/7 em uma VM (modelo tradicional, como roda hoje no TG2 em Codespaces):** adequado pra desenvolvimento, mas em produção cobraria instância ligada o tempo todo pra um app com rajadas curtas e muito tempo ocioso.
- **Uma Lambda monolítica com router (Fastify/Hono) em vez de uma por rota:** considerada, mas descartada porque consolidaria permissões IAM e tiraria o benefício do menor privilégio por endpoint.

**Custo:** free tier **permanente** da Lambda cobre 1M requests/mês + 400.000 GB-segundos de execução. API Gateway HTTP API tem free tier de 1M requests/mês nos 12 primeiros meses e depois US$ 1,00 por milhão de requests. Pro volume de um projeto pessoal/acadêmico, o backend inteiro fica em US$ 0/mês nos primeiros 12 meses e provavelmente abaixo de US$ 1/mês depois disso.
