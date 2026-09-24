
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

