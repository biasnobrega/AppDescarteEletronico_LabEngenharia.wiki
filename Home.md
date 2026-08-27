# AppDescarteEletronico_LabEngenharia

# Requisitos do Sistema

Os requisitos do sistema definem as principais funcionalidades e características que a solução deverá apresentar. O projeto será desenvolvido considerando tanto usuários comuns (B2C) quanto empresas e indústrias (B2B), permitindo a identificação, valorização e destinação adequada de resíduos eletrônicos.

A prioridade dos requisitos será classificada em:

- **Alta:** essencial para o funcionamento e para o objetivo principal do sistema.
- **Média:** importante para melhorar a experiência e ampliar as funcionalidades.
- **Baixa:** funcionalidade complementar que pode ser implementada posteriormente.

---

## Requisitos Funcionais

Os requisitos funcionais descrevem **o que o sistema deverá fazer**, ou seja, as funcionalidades que estarão disponíveis para os usuários.

| ID | Requisito | Descrição | Prioridade |
|---|---|---|---|
| **RF01** | Cadastro e autenticação | O sistema deverá permitir que usuários e empresas realizem cadastro, login e gerenciamento de suas informações. Identificando se é Business ou Cliente unitário. | Alta |
| **RF02** | Classificação de resíduos por imagem  | O usuário deverá poder enviar ou tirar uma foto de um resíduo eletrônico. A IA deverá analisar a imagem e identificar o tipo de resíduo e materiais presentes, a pessoa informa o peso/quantidade e o sistema estima a composição provável, consultando valores cadastrados e estimando o valor. Categorias: fio/cabo, monitor, arduino, fonte, secador... | Alta |
| **RF03** | Estimativa de composição | O sistema deverá estimar o valor do resíduo identificado, considerando informações como tipo de material, quantidade, peso e valores cadastrados ou disponíveis no sistema. Caso não haja informações suficientes o sistema pode usar valores médios ou solicitar informações adicionais.  | Alta |
| **RF04** | Mapa de pontos de coleta | O sistema deverá apresentar um mapa com os pontos de coleta disponíveis, permitindo que o usuário visualize sua localização e informações relevantes. | Alta |
| **RF05** | Melhor ponto de coleta | O sistema deverá indicar os pontos de coleta mais adequados para determinado resíduo, considerando distância, tipo de material e capacidade do local. | Alta |
| **RF06** | Rotas e caminhos | O sistema deverá permitir a visualização de rotas até o ponto de coleta selecionado. A Teoria dos Grafos poderá ser utilizada para analisar e encontrar caminhos mais eficientes entre os pontos. | Média |
| **RF07** | Informações dos pontos de coleta | O usuário deverá conseguir consultar informações de cada ponto, como endereço, materiais aceitos, capacidade, horário de funcionamento, disponibilidade, se realiza coleta, realiza a triagem/desmontagem. | Alta |
| **RF08** | Solicitação de retirada | O usuário deverá poder solicitar a retirada de seus resíduos, informando dados como localização, tipo de material e quantidade aproximada. | Alta |
| **RF09** | Cadastro de pontos de coleta | Empresas ou responsáveis deverão poder cadastrar novos pontos de coleta e informar os tipos de resíduos aceitos e sua capacidade. | Média |
| **RF10** | Área B2B | O sistema deverá disponibilizar uma área específica para empresas e indústrias, permitindo o gerenciamento de maiores volumes de resíduos, solicitações de coleta e possibilidade de cadastrar lotes de resíduos. | Alta |
| **RF11** | Análise de capacidade para B2B | Para empresas, o sistema deverá verificar se determinado ponto possui capacidade suficiente e estrutura adequada para receber o volume e o tipo de resíduo informado. | Alta |
| **RF12** | Histórico de resíduos | O sistema deverá manter um histórico dos resíduos identificados, descartados ou coletados pelo usuário ou pela empresa. |  Média |
| **RF13** | Acompanhamento de coletas | O usuário ou empresa deverá conseguir acompanhar o status de uma solicitação de retirada, desde sua criação até a conclusão. |  Média |
| **RF14** | Notificações | O sistema deverá enviar notificações sobre alterações no status das solicitações, coletas e disponibilidade dos pontos de coleta. |  Média |
| **RF15** | Consulta de valores por local | O sistema poderá permitir a comparação dos valores oferecidos por diferentes pontos ou empresas para determinados materiais recicláveis. | Baixa |

### Destaques dos requisitos funcionais

Os requisitos **RF02, RF03, RF04 e RF05** formam o núcleo principal da solução. A partir da imagem enviada pelo usuário, a IA identifica o resíduo, estima seu possível valor e utiliza as informações dos pontos de coleta para indicar a melhor opção de destinação.

No modelo **B2B**, os requisitos **RF10 e RF11** tornam-se especialmente importantes. Uma indústria pode possuir uma quantidade muito maior de resíduos do que um usuário comum, portanto, o sistema não deverá considerar apenas a distância até o ponto de coleta. Também será necessário analisar se o local possui **capacidade, estrutura e compatibilidade com o material**.

---

## Requisitos Não Funcionais

Os requisitos não funcionais descrevem **como o sistema deverá funcionar**, estabelecendo características relacionadas à qualidade, desempenho, segurança, confiabilidade e facilidade de utilização.

| ID | Requisito | Descrição | Prioridade |
|---|---|---|---|
| **RNF01** | Desempenho | O sistema deverá apresentar respostas rápidas para operações como consultas ao mapa, busca de pontos e processamento das informações dos resíduos. | Alta |
| **RNF02** | Disponibilidade | O sistema deverá permanecer disponível para que usuários e empresas possam consultar pontos e realizar solicitações sempre que necessário. | Alta |
| **RNF03** | Segurança | Os dados de usuários e empresas, incluindo credenciais e informações de cadastro, deverão ser protegidos contra acessos não autorizados. | Alta |
| **RNF04** | Privacidade | O sistema deverá tratar os dados pessoais de acordo com a LGPD e utilizar boas práticas de proteção e armazenamento de informações. | Alta |
| **RNF05** | Escalabilidade | A arquitetura deverá permitir o crescimento da quantidade de usuários, empresas, resíduos e pontos de coleta sem comprometer significativamente o desempenho. | Alta |
| **RNF06** | Usabilidade | A interface deverá ser simples, intuitiva e acessível, permitindo que usuários encontrem rapidamente as informações necessárias para realizar o descarte. | Alta |
| **RNF07** | Confiabilidade | As informações apresentadas pelo sistema, principalmente sobre pontos de coleta, materiais aceitos e capacidade, deverão ser consistentes e atualizadas. | Alta |
| **RNF08** | Precisão da IA | O modelo de inteligência artificial deverá apresentar um nível adequado de precisão na identificação dos resíduos, reduzindo classificações incorretas. | Alta |
| **RNF09** | Manutenibilidade | O sistema deverá possuir uma arquitetura organizada, facilitando a correção de erros, manutenção e atualização das funcionalidades e do modelo de IA. |  Média |
| **RNF10** | Compatibilidade | A aplicação deverá funcionar corretamente em diferentes dispositivos, como smartphones, tablets e computadores. |  Média |
| **RNF11** | Integração | O sistema deverá permitir a integração com serviços externos, como mapas, geolocalização e, futuramente, sistemas utilizados por empresas de reciclagem. | Média |
| **RNF12** | Atualização dos dados | Os dados relacionados a valores, pontos de coleta e capacidade deverão poder ser atualizados sem a necessidade de modificar o sistema inteiro. | Média |
| **RNF13** | Escalabilidade da infraestrutura | A infraestrutura deverá permitir o aumento dos recursos computacionais conforme o crescimento da utilização da plataforma, especialmente para o processamento de imagens por IA. | Média |
| **RNF14** | Portabilidade | O sistema deverá permitir que suas funcionalidades sejam utilizadas independentemente do dispositivo utilizado pelo usuário. | Baixa |

---

## Priorização dos Requisitos

A priorização foi definida considerando a importância de cada requisito para que o projeto consiga atingir seu objetivo principal.

###   Alta prioridade

São requisitos **essenciais para o funcionamento do produto** e devem ser priorizados durante o desenvolvimento do protótipo.

- Identificação dos resíduos por IA;
- Estimativa de valor;
- Mapa de pontos de coleta;
- Recomendação do ponto adequado;
- Área B2B;
- Análise de capacidade para empresas;
- Segurança e privacidade;
- Desempenho;
- Usabilidade;
- Confiabilidade;
- Precisão da IA;
- Escalabilidade.

###  Média prioridade

São funcionalidades importantes que complementam a solução, mas não impedem o funcionamento do núcleo principal caso sejam implementadas posteriormente.

- Rotas e caminhos;
- Solicitação de retirada;
- Cadastro de pontos de coleta;
- Histórico de resíduos;
- Acompanhamento de coletas;
- Notificações;
- Integrações externas;
- Manutenção e atualização dos dados.

###  Baixa prioridade

São funcionalidades complementares que podem ser adicionadas em versões futuras, após o funcionamento das funcionalidades principais.

- Comparação de valores entre diferentes pontos;
- Recursos adicionais de personalização;
- Funcionalidades avançadas de análise e relatórios.

---

## Relação com o Problema Proposto

Os requisitos definidos estão diretamente relacionados ao problema de facilitar a destinação de resíduos eletrônicos.

O **B2C** atende principalmente usuários que possuem pequenas quantidades de resíduos e precisam descobrir **o que possuem, quanto pode valer e onde podem descartá-lo**.

Já o **B2B** amplia a solução para empresas e indústrias que trabalham com volumes maiores. Nesse cenário, o sistema deverá considerar não apenas a localização dos pontos de coleta, mas também sua **capacidade, tipos de materiais aceitos e possibilidade de retirada**.

A **Teoria dos Grafos** será utilizada principalmente na organização e análise da rede de pontos de coleta, permitindo representar os locais como vértices e suas conexões como arestas. Dessa forma, poderão ser estudados caminhos e conexões mais eficientes para auxiliar na escolha do ponto de coleta ou da rota de retirada.

Assim, a solução combina **Inteligência Artificial, geolocalização e Teoria dos Grafos** para facilitar a identificação, valorização e destinação adequada dos resíduos eletrônicos, atendendo tanto consumidores quanto empresas.
