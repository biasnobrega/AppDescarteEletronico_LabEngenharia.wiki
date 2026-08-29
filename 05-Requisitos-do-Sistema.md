Os requisitos do sistema definem as principais funcionalidades e características que o EcoTech deverá apresentar.

A solução considera tanto **usuários comuns (B2C)** quanto **empresas e indústrias (B2B)**.

## 📊 Prioridade

| Prioridade | Descrição |
|---|---|
| 🔴 **Alta** | Essencial para o funcionamento e para o objetivo principal do sistema. |
| 🟡 **Média** | Importante para melhorar a experiência e ampliar as funcionalidades. |
| 🟢 **Baixa** | Funcionalidade complementar que poderá ser implementada posteriormente. |

---

# Requisitos Funcionais

Os requisitos funcionais descrevem **o que o sistema deverá fazer**.

| ID | Requisito | Descrição | Prioridade |
|---|---|---|---|
| **RF01** | Cadastro e autenticação | Permitir cadastro, login e gerenciamento das informações de usuários e empresas. | Alta |
| **RF02** | Classificação de resíduos por imagem | Permitir o envio ou captura de uma foto e utilizar IA para identificar o resíduo. | Alta |
| **RF03** | Estimativa de composição e valor | Estimar o valor considerando tipo de material, quantidade, peso e valores cadastrados. | Alta |
| **RF04** | Mapa de pontos de coleta | Apresentar um mapa com os pontos de coleta disponíveis. | Alta |
| **RF05** | Melhor ponto de coleta | Indicar pontos adequados considerando distância, material e capacidade. | Alta |
| **RF06** | Rotas e caminhos | Permitir visualizar rotas até o ponto de coleta selecionado. | Média |
| **RF07** | Informações dos pontos de coleta | Consultar endereço, materiais aceitos, capacidade, horário e disponibilidade. | Alta |
| **RF08** | Solicitação de retirada | Permitir solicitar a retirada dos resíduos. | Alta |
| **RF09** | Cadastro de pontos de coleta | Permitir o cadastro de novos pontos de coleta. | Média |
| **RF10** | Área B2B | Disponibilizar uma área específica para empresas e indústrias. | Alta |
| **RF11** | Análise de capacidade para B2B | Verificar capacidade e estrutura dos pontos para receber determinados resíduos. | Alta |
| **RF12** | Histórico de resíduos | Manter histórico dos resíduos identificados, descartados ou coletados. | Média |
| **RF13** | Acompanhamento de coletas | Permitir acompanhar o status de uma solicitação de retirada. | Média |
| **RF14** | Notificações | Enviar notificações sobre solicitações, coletas e pontos de coleta. | Média |
| **RF15** | Consulta de valores por local | Permitir comparar valores oferecidos por diferentes pontos ou empresas. | Baixa |

---

# Requisitos Não Funcionais

Os requisitos não funcionais descrevem **como o sistema deverá funcionar**.

| ID | Requisito | Descrição | Prioridade |
|---|---|---|---|
| **RNF01** | Desempenho | Apresentar respostas rápidas para consultas e processamento das informações. | Alta |
| **RNF02** | Disponibilidade | Permanecer disponível para consultas e solicitações. | Alta |
| **RNF03** | Segurança | Proteger os dados contra acessos não autorizados. | Alta |
| **RNF04** | Privacidade | Tratar dados pessoais de acordo com a LGPD. | Alta |
| **RNF05** | Escalabilidade | Permitir o crescimento da quantidade de usuários, empresas, resíduos e pontos. | Alta |
| **RNF06** | Usabilidade | Possuir interface simples, intuitiva e acessível. | Alta |
| **RNF07** | Confiabilidade | Manter informações consistentes e atualizadas. | Alta |
| **RNF08** | Precisão da IA | Apresentar precisão adequada na identificação dos resíduos. | Alta |
| **RNF09** | Manutenibilidade | Facilitar correções, manutenção e atualizações. | Média |
| **RNF10** | Compatibilidade | Funcionar em smartphones, tablets e computadores. | Média |
| **RNF11** | Integração | Permitir integração com serviços externos, mapas e geolocalização. | Média |
| **RNF12** | Atualização dos dados | Permitir atualização dos dados sem modificar todo o sistema. | Média |
| **RNF13** | Escalabilidade da infraestrutura | Permitir aumento dos recursos computacionais conforme o crescimento. | Média |
| **RNF14** | Portabilidade | Permitir utilização independentemente do dispositivo. | Baixa |

---

# Priorização dos Requisitos

## 🔴 Alta prioridade

- Identificação dos resíduos por IA;
- Estimativa de valor;
- Mapa de pontos de coleta;
- Recomendação do ponto adequado;
- Área B2B;
- Análise de capacidade para empresas;
- Segurança;
- Privacidade;
- Desempenho;
- Usabilidade;
- Confiabilidade;
- Precisão da IA;
- Escalabilidade.

## 🟡 Média prioridade

- Rotas e caminhos;
- Solicitação de retirada;
- Cadastro de pontos de coleta;
- Histórico de resíduos;
- Acompanhamento de coletas;
- Notificações;
- Integrações externas;
- Manutenção e atualização dos dados.

## 🟢 Baixa prioridade

- Comparação de valores entre diferentes pontos;
- Recursos adicionais de personalização;
- Funcionalidades avançadas de análise e relatórios.

---

# Relação com o Problema

Os requisitos definidos estão diretamente relacionados ao problema de facilitar a destinação de resíduos eletrônicos.

No cenário **B2C**, o sistema ajuda o usuário a descobrir **o que possui, quanto pode valer e onde pode descartá-lo**.

No cenário **B2B**, o sistema amplia a solução para empresas e indústrias que trabalham com volumes maiores, considerando **capacidade, tipos de materiais aceitos e possibilidade de retirada**.

A **Teoria dos Grafos** será utilizada na organização e análise da rede de pontos de coleta, permitindo representar os locais como vértices e suas conexões como arestas.

Assim, o EcoTech combina **Inteligência Artificial, geolocalização e Teoria dos Grafos** para facilitar a identificação, valorização e destinação adequada dos resíduos eletrônicos.

---

[⬅️ Voltar ao Menu](Home)