# EcoTech

## 1 Objetivo

- [1.1 Objetivo](1.1-Objetivo)
- [1.2 Objetivos Específicos](1.2-Objetivos-Especificos)

## 2 Contextualização

- [2.1 Problema](2.1-Problema)
- [2.2 Motivação](2.2-Motivacao)
- [2.3 Justificativa](2.3-Justificativa)

## 3 Proposta do Sistema

- [3.1 Visão Geral](3.1-Visao-Geral)
- [3.2 Público-Alvo](3.2-Publico-Alvo)
- [3.3 Aplicação B2C](3.3-Aplicacao-B2C)
- [3.4 Aplicação B2B](3.4-Aplicacao-B2B)

## 4 Requisitos do Sistema

- [4.1 Requisitos Funcionais](4.1-Requisitos-Funcionais)
- [4.2 Requisitos Não Funcionais](4.2-Requisitos-Nao-Funcionais)
- [4.3 Priorização dos Requisitos](4.3-Priorizacao-dos-Requisitos)

## 5 Inteligência Artificial

- [5.1 Identificação dos Resíduos](5.1-Identificacao-dos-Residuos)
- [5.2 Classificação por Imagem](5.2-Classificacao-por-Imagem)
- [5.3 Estimativa de Composição e Valor](5.3-Estimativa-de-Composicao-e-Valor)

## 6 Teoria dos Grafos

- [6.1 Aplicação da Teoria dos Grafos](6.1-Aplicacao-da-Teoria-dos-Grafos)
- [6.2 Vértices](6.2-Vertices)
- [6.3 Arestas](6.3-Arestas)
- [6.4 Pesos](6.4-Pesos)
- [6.5 Modelagem do Grafo](6.5-Modelagem-do-Grafo)
- [6.6 Rotas e Caminhos](6.6-Rotas-e-Caminhos)

## 7 Pontos de Coleta

- [7.1 Cadastro dos Pontos](7.1-Cadastro-dos-Pontos)
- [7.2 Informações dos Pontos](7.2-Informacoes-dos-Pontos)
- [7.3 Capacidade](7.3-Capacidade)
- [7.4 Melhor Ponto de Coleta](7.4-Melhor-Ponto-de-Coleta)

## 8 Funcionalidades

- [8.1 Cadastro e Login](8.1-Cadastro-e-Login)
- [8.2 Identificação de Resíduos](8.2-Identificacao-de-Residuos)
- [8.3 Mapa](8.3-Mapa)
- [8.4 Rotas](8.4-Rotas)
- [8.5 Solicitação de Retirada](8.5-Solicitacao-de-Retirada)
- [8.6 Histórico](8.6-Historico)
- [8.7 Notificações](8.7-Notificacoes)

## 9 Arquitetura do Sistema

- [9.1 Arquitetura](9.1-Arquitetura)
- [9.2 Tecnologias](9.2-Tecnologias)
- [9.3 Banco de Dados](9.3-Banco-de-Dados)
- [9.4 Fluxo do Sistema](9.4-Fluxo-do-Sistema)

## 10 Sustentabilidade e ODS

- [10.1 ODS 1 – Erradicação da Pobreza](10.1-ODS-1)
- [10.2 ODS 8 – Trabalho Decente e Crescimento Econômico](10.2-ODS-8)
- [10.3 ODS 9 – Indústria, Inovação e Infraestrutura](10.3-ODS-9)
- [10.4 ODS 11 – Cidades e Comunidades Sustentáveis](10.4-ODS-11)
- [10.5 ODS 12 – Consumo e Produção Responsáveis](10.5-ODS-12)
- [10.6 ODS 13 – Ação Contra a Mudança Global do Clima](10.6-ODS-13)

## 11 Desenvolvimento

- [11.1 Roadmap](11.1-Roadmap)
- [11.2 Testes](11.2-Testes)
- [11.3 Manutenção](11.3-Manutencao)

## 12 Equipe

- [12.1 Integrantes](12.1-Integrantes)
- [12.2 Disciplinas Relacionadas](12.2-Disciplinas-Relacionadas)
- [12.3 Declaração de Uso de IA](12.3-Declaracao-de-Uso-de-IA)

---

> ♻️ **EcoTech — Identificando, valorizando e destinando resíduos eletrônicos de forma inteligente.**


teste
## 1 Objetivo

---

# 📍 PÁGINA 8 — `7-Pontos-de-Coleta`

```markdown
# 7 Pontos de Coleta

## 7.1 Cadastro

Empresas ou responsáveis poderão cadastrar novos pontos de coleta.

Durante o cadastro poderão ser informadas características como:

- Nome;
- Endereço;
- Localização;
- Materiais aceitos;
- Capacidade;
- Horário de funcionamento;
- Disponibilidade;
- Realização de coleta;
- Realização de triagem;
- Realização de desmontagem.

## 7.2 Informações

O usuário poderá consultar as informações de cada ponto de coleta.

Essas informações serão importantes para determinar se o local é adequado para determinado resíduo.

## 7.3 Capacidade

Cada ponto poderá possuir uma capacidade máxima para recebimento de resíduos.

Esse fator será especialmente importante no cenário B2B, no qual empresas podem trabalhar com grandes quantidades de materiais.

O sistema deverá verificar se o ponto possui capacidade suficiente para receber determinado volume.

## 7.4 Melhor Ponto

O EcoTech não deverá considerar apenas a distância na escolha do ponto.

A recomendação poderá considerar:

```text
Tipo do resíduo
       +
Material aceito
       +
Quantidade
       +
Peso
       +
Capacidade
       +
Distância
       +
Disponibilidade
       ↓
Melhor ponto de coleta