## 02.1 Personas e Cenários

## 👥 Personas

As personas foram definidas para representar os principais perfis de usuários do **EcoTech**. A partir delas, é possível compreender melhor as necessidades, objetivos, dificuldades e comportamentos dos usuários que utilizarão o sistema.

O projeto considera principalmente dois tipos de usuários: **B2C**, representando usuários comuns, e **B2B**, representando empresas e indústrias.

---

# 👤 Persona 1 — Usuário B2C

### 🧑 Perfil

| Informação | Descrição |
|---|---|
| **Nome** | Mariana Oliveira |
| **Idade** | 24 anos |
| **Profissão** | Estudante universitária |
| **Perfil** | Usuária comum |

### 📋 Sobre

Mariana possui alguns equipamentos eletrônicos antigos em casa que não utiliza mais, como cabos, fontes, carregadores e pequenos aparelhos.

Ela gostaria de descartar esses materiais corretamente, mas não sabe exatamente **quais materiais podem ser reciclados, quanto eles podem valer ou onde encontrar um ponto de coleta próximo**.

### 🎯 Objetivos

- Identificar os resíduos eletrônicos que possui;
- Descobrir se os materiais possuem algum valor;
- Encontrar um ponto de coleta próximo;
- Realizar o descarte de maneira correta;
- Economizar tempo durante o processo;
- Evitar o descarte inadequado.

### 😕 Dificuldades

- Não sabe identificar corretamente alguns resíduos;
- Não conhece os locais adequados para descarte;
- Não sabe se determinado ponto aceita o material;
- Não conhece o possível valor dos resíduos;
- Tem dificuldade para encontrar informações centralizadas.

### 💡 Necessidades

Mariana precisa de uma solução simples que permita:

- Tirar uma foto do resíduo;
- Identificar o material utilizando IA;
- Informar peso ou quantidade;
- Consultar uma estimativa de valor;
- Visualizar pontos de coleta;
- Verificar quais materiais cada ponto aceita;
- Encontrar o ponto mais adequado;
- Visualizar uma rota até o local.

### 📱 Comportamento

Mariana utiliza principalmente o **smartphone** e prefere soluções rápidas e intuitivas. Ela não possui conhecimento técnico sobre reciclagem ou gestão de resíduos eletrônicos.

---

# 🏢 Persona 2 — Usuário B2B

### 👨 Perfil

| Informação | Descrição |
|---|---|
| **Nome** | Carlos Mendes |
| **Idade** | 39 anos |
| **Profissão** | Gerente de operações |
| **Perfil** | Usuário empresarial |

### 📋 Sobre

Carlos trabalha em uma empresa que utiliza diversos equipamentos eletrônicos e, consequentemente, possui uma quantidade significativa de resíduos eletrônicos.

A empresa precisa encontrar formas adequadas de destinar esses materiais, mas possui dificuldades para encontrar pontos que tenham **capacidade suficiente, aceitem os materiais e ofereçam serviços compatíveis com suas necessidades**.

### 🎯 Objetivos

- Gerenciar grandes quantidades de resíduos;
- Identificar os materiais presentes nos lotes;
- Encontrar pontos de coleta adequados;
- Verificar a capacidade dos locais;
- Solicitar retirada dos resíduos;
- Acompanhar as coletas;
- Organizar o histórico de resíduos da empresa.

### 😕 Dificuldades

- Grande quantidade de resíduos;
- Dificuldade para encontrar pontos com capacidade disponível;
- Necessidade de verificar quais materiais são aceitos;
- Necessidade de organizar diferentes lotes;
- Dificuldade para acompanhar solicitações de coleta;
- Distância até os pontos de coleta.

### 💡 Necessidades

Carlos precisa de uma solução que permita:

- Cadastrar a empresa;
- Cadastrar lotes de resíduos;
- Informar quantidade e peso;
- Identificar os materiais;
- Encontrar pontos compatíveis;
- Verificar a capacidade dos pontos;
- Solicitar retirada;
- Acompanhar o status das coletas;
- Consultar o histórico de resíduos.

### 📊 Comportamento

Carlos utiliza computadores e smartphones durante sua rotina de trabalho e precisa de informações objetivas para tomar decisões rapidamente.

---

# 🎬 Cenários

Os cenários representam situações reais nas quais as personas utilizam o EcoTech para resolver seus problemas.

---

## 🎬 Cenário 1 — Identificação de um Resíduo

### 👤 Persona

**Mariana Oliveira — Usuária B2C**

### 📍 Situação

Mariana encontra uma caixa com vários cabos e fontes antigas em sua casa. Ela não sabe exatamente quais materiais são aqueles e se podem ser reciclados.

### ▶️ Ação

Mariana acessa o EcoTech e utiliza a funcionalidade de identificação por imagem.

Ela tira uma foto do material e envia para o sistema.

### 🤖 Resposta do Sistema

A Inteligência Artificial analisa a imagem e apresenta uma identificação provável do resíduo e dos materiais presentes.

Mariana informa também o peso ou a quantidade do material.

### ✅ Resultado

O sistema apresenta as informações disponíveis e uma estimativa relacionada ao valor do resíduo.

Mariana consegue entender melhor o que possui e decidir como realizar a destinação.

---

## 🎬 Cenário 2 — Encontrando um Ponto de Coleta

### 👤 Persona

**Mariana Oliveira — Usuária B2C**

### 📍 Situação

Depois de identificar seus resíduos, Mariana precisa encontrar um local adequado para realizar o descarte.

### ▶️ Ação

Ela acessa o mapa de pontos de coleta disponível no EcoTech.

### 🗺️ Resposta do Sistema

O sistema apresenta os pontos de coleta próximos e suas informações, incluindo:

- Endereço;
- Materiais aceitos;
- Capacidade;
- Horário de funcionamento;
- Disponibilidade;
- Serviços oferecidos.

### ✅ Resultado

O EcoTech indica os pontos mais adequados considerando as características do resíduo e a localização.

Mariana seleciona um dos pontos e visualiza a rota para chegar até o local.

---

## 🎬 Cenário 3 — Solicitação de Retirada

### 👤 Persona

**Carlos Mendes — Usuário B2B**

### 📍 Situação

A empresa de Carlos possui um lote grande de resíduos eletrônicos e não consegue realizar o transporte por conta própria.

### ▶️ Ação

Carlos cadastra o lote no sistema e informa:

- Tipo de material;
- Quantidade;
- Peso aproximado;
- Localização.

Em seguida, solicita a retirada.

### 🤖 Resposta do Sistema

O EcoTech verifica os pontos de coleta compatíveis e analisa se eles possuem capacidade e estrutura adequadas para receber o material.

### ✅ Resultado

Carlos consegue solicitar a retirada e acompanhar o andamento da coleta pelo sistema.

---

## 🎬 Cenário 4 — Escolha do Ponto para uma Empresa

### Persona

**Carlos Mendes — Usuário B2B**

### Situação

Carlos possui uma grande quantidade de resíduos e encontra dois pontos de coleta próximos à empresa.

Porém, um deles não possui capacidade suficiente para receber todo o material.

### Ação

Carlos consulta os pontos disponíveis no EcoTech.

### Resposta do Sistema

O sistema considera diferentes informações, como:

- Distância;
- Tipo de material;
- Quantidade;
- Capacidade do ponto;
- Disponibilidade.

### ✅ Resultado

O sistema recomenda o ponto que apresenta melhores condições para receber o lote.

Dessa forma, Carlos não precisa escolher apenas pelo critério de distância.

---

# Relação entre Personas e Requisitos

As personas ajudam a demonstrar por que determinadas funcionalidades são necessárias no EcoTech.

| Persona | Necessidade | Requisitos relacionados |
|---|---|---|
| **Mariana — B2C** | Identificar resíduos | RF02 |
| **Mariana — B2C** | Estimar valor | RF03 |
| **Mariana — B2C** | Encontrar pontos de coleta | RF04 e RF05 |
| **Mariana — B2C** | Visualizar rotas | RF06 |
| **Mariana — B2C** | Consultar informações dos pontos | RF07 |
| **Carlos — B2B** | Gerenciar resíduos em maior quantidade | RF10 |
| **Carlos — B2B** | Verificar capacidade dos pontos | RF11 |
| **Carlos — B2B** | Solicitar retirada | RF08 |
| **Carlos — B2B** | Acompanhar coletas | RF13 |
| **Carlos — B2B** | Manter histórico | RF12 |


---

## 02.2 Análise de Usuários

A análise de usuários busca compreender quem utilizará o EcoTech, suas necessidades, objetivos e dificuldades.

### Usuários B2C

Usuários comuns que possuem resíduos eletrônicos e precisam identificar, valorizar e encontrar um local adequado para descarte.

### Usuários B2B

Empresas e indústrias que possuem maiores quantidades de resíduos e precisam de recursos adicionais para gerenciamento, coleta e destinação.

---

## 02.3 Análise de Tarefas

A análise de tarefas busca identificar as principais ações que o usuário deverá realizar durante a utilização do sistema.

Entre as principais tarefas estão:

1. Criar uma conta ou realizar login;
2. Enviar ou tirar uma foto do resíduo;
3. Informar peso ou quantidade;
4. Consultar a identificação do material;
5. Verificar o possível valor;
6. Consultar pontos de coleta;
7. Escolher um ponto adequado;
8. Visualizar uma rota;
9. Solicitar uma retirada, quando disponível;
10. Acompanhar a solicitação.

---

## 02.4 Modelo Conceitual

O modelo conceitual representa os principais elementos envolvidos no funcionamento do EcoTech e as relações entre eles.

Os principais conceitos envolvidos são:

- Usuário;
- Empresa;
- Resíduo eletrônico;
- Identificação por IA;
- Valor estimado;
- Ponto de coleta;
- Rota;
- Solicitação de retirada;
- Coleta.

---

## 02.5 Brainstorm

O brainstorm foi utilizado para levantar ideias relacionadas ao problema de descarte de resíduos eletrônicos e identificar possíveis funcionalidades para a solução.

Entre as ideias levantadas estão:

- identificação de resíduos por imagem;
- estimativa de valor;
- mapa de pontos de coleta;
- indicação do melhor ponto;
- rotas;
- solicitação de retirada;
- acompanhamento da coleta;
- área para empresas;
- análise de capacidade dos pontos;
- histórico de resíduos.

---

## 02.6 Ciclo de Desenvolvimento

O desenvolvimento do EcoTech considera um processo iterativo, permitindo que a solução seja construída e aprimorada progressivamente.

As etapas envolvem:

1. Identificação do problema;
2. Análise dos usuários;
3. Levantamento de requisitos;
4. Definição de personas e cenários;
5. Modelagem da solução;
6. Desenvolvimento do protótipo;
7. Avaliação;
8. Melhorias e evolução.

---

## 02.7 Requisitos Funcionais e Não Funcionais

Os requisitos detalhados do sistema estão disponíveis na página:

[➡️ Acessar Requisitos do Sistema](05-Requisitos-do-Sistema)

---

[⬅️ Voltar ao Menu](Home)