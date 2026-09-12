## 02.1 Análise de Usuários

A análise de usuários busca compreender quem utilizará o EcoTech, suas necessidades, objetivos e dificuldades.

### Usuários B2C

Usuários comuns que possuem resíduos eletrônicos e precisam identificar, valorizar e encontrar um local adequado para descarte.

### Usuários B2B

Empresas e indústrias que possuem maiores quantidades de resíduos e precisam de recursos adicionais para gerenciamento, coleta e destinação.

---

## 02.2 Análise de Tarefas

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

## 02.3 Modelo Conceitual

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

## 02.4 Brainstorm

O brainstorm foi utilizado para levantar ideias relacionadas ao problema de descarte de resíduos eletrônicos e identificar possíveis funcionalidades para a solução.

Entre as ideias levantadas estão:

- Identificação de resíduos por imagem;
- Estimativa de valor;
- Mapa de pontos de coleta;
- Indicação do melhor ponto;
- Rotas;
- Solicitação de retirada;
- Acompanhamento da coleta;
- Área para empresas;
- Análise de capacidade dos pontos;
- Histórico de resíduos.

---

## 02.5 Ciclo de Desenvolvimento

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

## 2.6 Modelo conceitual

# 1º Cenário – Identificação e Valorização de Resíduos
<img width="384" height="493" alt="image" src="https://github.com/user-attachments/assets/ff1272ce-3080-4d71-ba87-ce7de0dde946" />

## Persona: Mariana Oliveira

Neste cenário, **Mariana Oliveira** encontra diferentes resíduos eletrônicos antigos em sua casa e deseja compreender melhor quais materiais possui.

Como não possui conhecimentos técnicos sobre resíduos eletrônicos, Mariana utiliza o **EcoTech** para identificar os equipamentos e materiais por meio de **Inteligência Artificial**, consultar informações sobre os resíduos encontrados e visualizar uma possível **estimativa de valor**.

Após compreender melhor os materiais identificados, Mariana poderá encontrar uma forma adequada para realizar o descarte dos resíduos.

## P1 – Mariana encontra resíduos eletrônicos antigos em sua casa

- O que Mariana considera um resíduo eletrônico?
- Que tipos de resíduos ela deseja identificar?
- É possível analisar vários resíduos ao mesmo tempo?

---

## P2 – Mariana não sabe exatamente quais materiais possui

- Como o EcoTech ajudará Mariana a descobrir quais materiais estão presentes?
- Quais informações sobre o material devem ser apresentadas para que ela consiga compreendê-lo?
- E se Mariana já souber qual é o equipamento ou material?

---

## P3 – Mariana não sabe se os resíduos possuem algum valor

- Como o sistema apresentará a estimativa de valor?
- Quais informações serão utilizadas para calcular essa estimativa?
- E se o resíduo não possuir valor estimado?
- Como deixar claro para Mariana que se trata apenas de uma estimativa?

---

## P4 – Mariana utiliza o EcoTech para identificar os resíduos

- Como Mariana encontra a função de identificação no EcoTech?
- O que ela precisa fazer para iniciar uma nova identificação?
- Quais informações o sistema precisa solicitar antes da análise?

---

## P5 – Mariana tira uma foto dos resíduos

- Como Mariana adicionará a foto ao sistema?
- Ela poderá tirar uma nova foto ou utilizar uma imagem já existente?
- E se a foto estiver escura, desfocada ou não mostrar o resíduo adequadamente?
- E se existirem vários objetos na mesma foto?
- Como o sistema informa que é necessário tirar outra foto?

---

## P6 – Mariana informa a quantidade ou o peso aproximado

- Como Mariana deverá informar a quantidade ou o peso?
- O que acontece se ela não souber o peso do material?
- A quantidade e o peso são obrigatórios ou opcionais?
- Quais unidades de medida deverão ser utilizadas?

---

## P7 – O EcoTech utiliza IA para identificar os materiais

- Como o sistema informa ao usuário que a imagem está sendo analisada?
- E se a IA não conseguir identificar o material?
- E se a IA identificar o material incorretamente?
- Mariana poderá corrigir a identificação feita pelo sistema?

---

## P8 – O EcoTech apresenta os materiais identificados

- Quais informações serão apresentadas sobre o material identificado?
- Como Mariana saberá que a identificação está correta?
- O sistema deve mostrar o nível de confiança da identificação?
- Mariana poderá confirmar ou alterar o resultado?

---

## P9 – O EcoTech apresenta uma estimativa de valor

- Como a estimativa será apresentada?
- O valor será calculado por unidade, quantidade ou peso?
- Por que aquele material possui determinado valor?
- O sistema explicará como chegou à estimativa apresentada?

---

## P10 – Mariana compreende melhor quais resíduos possui

- Quais informações Mariana precisa receber para compreender o resultado?
- Como essas informações podem ser apresentadas de maneira simples para uma usuária com pouco conhecimento técnico?
- O que Mariana pode fazer depois de visualizar o resultado?

---

## P11 – Mariana encontra uma forma adequada de realizar o descarte

- Como Mariana poderá prosseguir para o descarte após a identificação?
- Quais opções de descarte o EcoTech deverá apresentar?
- Como o sistema indicará quais opções aceitam aquele tipo de resíduo?
- E se não existir uma opção de descarte disponível próxima à usuária?

# 2º Cenário – Descarte de Equipamentos de Familiares

<img width="365" height="601" alt="image" src="https://github.com/user-attachments/assets/a8150624-6d46-49a7-bdaf-d6495bba7050" />


## Persona: Camila Fernandes

Neste cenário, Camila auxilia seus pais na organização e no descarte de equipamentos eletrônicos antigos.

O processo envolve a identificação dos equipamentos, consulta de informações, estimativa de valor, localização de pontos de coleta e, quando necessário, solicitação de retirada.

## P1 – Camila ajuda seus pais a organizar equipamentos eletrônicos antigos

- Quais tipos de equipamentos os pais de Camila possuem?
- Como Camila pode organizar diferentes equipamentos dentro do EcoTech?
- É possível cadastrar vários equipamentos em uma mesma utilização?
- Como o sistema diferencia os diferentes resíduos?

---

## P2 – Os equipamentos precisam ser identificados

- Como Camila saberá quais equipamentos podem ser descartados?
- Quais informações são necessárias para identificar corretamente o equipamento?
- E se Camila já souber qual é o equipamento?
- E se o equipamento não estiver disponível na base do sistema?

---

## P3 – Camila utiliza o EcoTech

- Como Camila encontra a funcionalidade de identificação?
- Quais opções devem estar disponíveis na tela inicial?
- Como o sistema pode tornar esse processo simples para uma usuária com pouco conhecimento sobre resíduos eletrônicos?

---

## P4 – Camila tira fotos dos equipamentos

- Camila poderá usar a câmera e também selecionar imagens da galeria?
- É possível fotografar vários equipamentos ao mesmo tempo?
- E se a imagem estiver desfocada ou escura?
- E se o sistema não conseguir reconhecer o equipamento?
- O sistema deve orientar sobre como tirar uma foto adequada?

---

## P5 – O EcoTech identifica os equipamentos e apresenta informações

- Quais informações serão apresentadas após a identificação?
- Como Camila saberá se a identificação está correta?
- Ela poderá corrigir uma identificação incorreta?
- Como o sistema apresentará informações sobre o descarte daquele equipamento?
- Quais materiais presentes no equipamento podem ser reciclados?

---

## P6 – O EcoTech apresenta uma possível estimativa de valor

- Como o valor será calculado?
- Quais características do equipamento interferem na estimativa?
- O estado de conservação influencia no valor?
- Como deixar claro que o valor apresentado é apenas uma estimativa?
- E se o equipamento não possuir valor?

---

## P7 – Camila consulta o mapa de pontos de coleta

- Como Camila acessa o mapa?
- O sistema utilizará a localização atual da usuária?
- Camila poderá pesquisar outro endereço?
- Como os pontos de coleta serão apresentados no mapa?
- É possível ordenar os pontos pela distância?

---

## P8 – O sistema apresenta pontos que aceitam os materiais identificados

- Como Camila saberá quais equipamentos cada ponto aceita?
- O sistema apresentará distância e endereço?
- O horário de funcionamento será informado?
- É possível filtrar pontos de acordo com o tipo de resíduo?
- E se não existir nenhum ponto compatível próximo?

---

## P9 – O monitor é grande e difícil de transportar

- Como o sistema identifica que um equipamento pode necessitar de coleta?
- Camila informa o tamanho ou peso do monitor?
- O sistema pode recomendar automaticamente a retirada para equipamentos grandes?
- O usuário ainda poderá optar por entregar pessoalmente?

---

## P10 – Camila verifica a possibilidade de solicitar uma coleta

- Como Camila encontra a opção de retirada?
- Quais informações precisam ser fornecidas?
- Será necessário informar endereço, quantidade, tamanho ou peso?
- A coleta possui algum custo?
- Como o sistema informa se a retirada está disponível na região?

---

## P11 – O EcoTech apresenta opções de coleta disponíveis

- Quais informações devem aparecer sobre cada opção?
- Será possível comparar as alternativas?
- O sistema mostrará preço, prazo ou data disponível?
- Como Camila saberá se a empresa responsável é confiável?

---

## P12 – Camila solicita a coleta

- Quais etapas são necessárias para confirmar a solicitação?
- Camila poderá escolher uma data ou horário?
- O sistema solicitará confirmação antes de concluir?
- Como evitar que uma coleta seja solicitada por engano?
- A solicitação poderá ser cancelada?

---

## P13 – Camila acompanha a solicitação

- Quais status da coleta serão apresentados?
- Camila receberá notificações quando houver mudança de status?
- Onde ela poderá consultar suas solicitações?
- O que acontece se a coleta atrasar ou for cancelada?
- Será possível entrar em contato com o responsável pela retirada?

---

## P14 – Camila consegue realizar o descarte de maneira mais simples, segura e sustentável

- Como o sistema confirma que o descarte foi concluído?
- Camila receberá algum comprovante após a coleta?
- O histórico do descarte ficará salvo?
- O sistema mostrará informações sobre a destinação dada aos resíduos??

# 3º Cenário – Solicitação de Retirada
<img width="448" height="462" alt="image" src="https://github.com/user-attachments/assets/1858bd81-7fa6-4af6-b980-3cac56ac493e" />

## Persona: Carlos Mendes

Neste cenário, Carlos representa uma empresa que possui um grande lote de resíduos eletrônicos e necessita encontrar uma solução adequada para a retirada e destinação dos materiais.

O sistema EcoTech deve auxiliar no cadastro do lote, identificação dos materiais, análise da quantidade, peso, localização e busca por empresas compatíveis.

## P1 – A empresa possui um grande lote de resíduos eletrônicos

- Quais tipos de resíduos podem compor um lote?
- Existe limite para a quantidade de resíduos cadastrados?
- É possível cadastrar diferentes tipos de materiais em um mesmo lote?
- Como Carlos pode diferenciar diferentes lotes?

---

## P2 – A empresa não consegue transportar todo o material

- Como Carlos informa que precisa de retirada?
- O sistema pode recomendar coleta de acordo com o volume ou peso?
- Existe um volume mínimo para solicitar retirada?
- E se parte do lote puder ser transportada pela própria empresa?

---

## P3 – Carlos utiliza o EcoTech

- Como Carlos acessa as funcionalidades destinadas a empresas?
- O acesso B2B será diferente do acesso de usuários comuns?
- Quais informações da empresa precisam estar cadastradas?

---

## P4 – Carlos cadastra o lote

- Como um novo lote é cadastrado?
- Quais informações são obrigatórias?
- Carlos pode salvar um cadastro incompleto e continuar depois?
- É possível editar ou excluir um lote já cadastrado?

---

## P5 – Carlos informa o tipo de material

- Como o tipo de material será selecionado?
- O sistema permitirá utilizar IA para auxiliar na identificação?
- E se o material não estiver listado?
- Um lote poderá conter mais de um tipo de material?

---

## P6 – Carlos informa quantidade e peso

- Como quantidade e peso serão informados?
- Quais unidades de medida poderão ser utilizadas?
- O peso precisa ser exato ou pode ser aproximado?
- E se Carlos não souber o peso total do lote?
- O sistema pode calcular uma estimativa a partir da quantidade informada?

---

## P7 – Carlos informa a localização da empresa

- A localização poderá ser preenchida automaticamente?
- Carlos poderá cadastrar vários endereços?
- É possível alterar o local de retirada para um lote específico?
- Como o sistema confirma que o endereço está correto?

---

## P8 – O EcoTech busca pontos e empresas compatíveis

- Quais critérios determinam se uma empresa é compatível?
- Como os resultados serão ordenados?
- O usuário poderá aplicar filtros?
- O sistema deverá buscar automaticamente após o cadastro do lote?

---

## P9 – O sistema considera a capacidade disponível

- Como a capacidade de cada ponto será informada ao EcoTech?
- A capacidade será atualizada em tempo real?
- O que acontece se a capacidade mudar depois da solicitação?
- Como Carlos saberá se o ponto comporta todo o lote?

---

## P10 – O sistema considera os materiais aceitos

- Como Carlos saberá quais materiais cada empresa aceita?
- E se uma empresa aceitar apenas parte do lote?
- O sistema pode separar automaticamente as opções por tipo de material?
- É possível filtrar somente empresas que aceitem todo o lote?

---

## P11 – O sistema considera distância e possibilidade de retirada

- Como a distância será calculada?
- A distância influencia na ordem das opções apresentadas?
- Quais empresas oferecem retirada no endereço de Carlos?
- Existe custo diferente dependendo da distância?
- Como o usuário saberá se a coleta está disponível para sua região?

---

## P12 – O sistema apresenta opções compatíveis

- Quais informações devem aparecer para cada opção?
- Carlos poderá comparar diferentes empresas?
- O sistema mostrará distância, capacidade, prazo e preço?
- Como identificar qual opção é mais adequada?

---

## P13 – Carlos solicita a coleta

- Quais etapas são necessárias para concluir a solicitação?
- Carlos poderá escolher data e horário?
- Será necessário confirmar os dados do lote antes da solicitação?
- É possível cancelar ou alterar uma coleta?
- Como o sistema confirma que a solicitação foi recebida?

---

## P14 – Carlos acompanha o status da coleta

- Quais status existirão no processo?
- Carlos receberá notificações quando o status mudar?
- Como ele poderá consultar coletas anteriores?
- O que acontece se uma coleta atrasar ou for cancelada?
- Será possível visualizar quem realizará a retirada?

---

## P15 – A empresa consegue encaminhar os resíduos para destinação adequada

- Como o sistema confirma que a coleta foi concluída?
- Será gerado algum comprovante?
- O histórico da destinação ficará salvo?
- Carlos conseguirá consultar posteriormente os dados daquele lote??

# 4º Cenário – Destinação de Grandes Volumes
<img width="364" height="595" alt="image" src="https://github.com/user-attachments/assets/1bfb70e0-8667-4543-ac67-0523634aa690" />


## Persona: James Nóbrega

Neste cenário, James representa uma fábrica que possui uma grande quantidade de resíduos eletrônicos, especialmente monitores descartados.

O EcoTech deve auxiliar no cadastro dos lotes, busca por empresas compatíveis, comparação de serviços, solicitação de coleta e acompanhamento do processo de destinação.

## P1 – A fábrica possui grande quantidade de monitores descartados

- Como o sistema lida com grandes quantidades de equipamentos?
- Existe limite para a quantidade de monitores cadastrados em um lote?
- É possível cadastrar monitores com diferentes condições em um mesmo lote?
- Como James pode organizar diferentes lotes?

---

## P2 – James precisa garantir uma destinação adequada

- Como o EcoTech informa que uma empresa realiza a destinação correta?
- Quais informações sobre a empresa de reciclagem serão apresentadas?
- Como James pode verificar se uma empresa é confiável?
- O sistema informará se a empresa está regularizada?

---

## P3 – James utiliza o EcoTech

- Como James acessa as funcionalidades destinadas a empresas e indústrias?
- Quais informações da fábrica precisam estar cadastradas?
- O sistema deverá possuir um perfil específico para usuários B2B?
- Como tornar as principais funcionalidades fáceis de localizar?

---

## P4 – James cadastra os monitores

- Como o cadastro de um novo lote é iniciado?
- Quais informações são obrigatórias?
- É possível cadastrar vários monitores de uma só vez?
- James poderá editar ou excluir um lote cadastrado?
- Será possível salvar um cadastro incompleto?

---

## P5 – James informa quantidade e características do lote

- Quais características dos monitores devem ser informadas?
- É necessário informar peso ou tamanho?
- Como James diferencia monitores quebrados, defeituosos ou apenas descartados?
- O sistema poderá utilizar fotos para complementar o cadastro?
- O que acontece se James não souber alguma informação do lote?

---

## P6 – O EcoTech busca empresas e serviços compatíveis

- Quais critérios serão usados para determinar compatibilidade?
- O sistema considera o volume do lote?
- Serão consideradas localização, capacidade e tipo de resíduo?
- Como os resultados serão ordenados?
- James poderá aplicar filtros na busca?

---

## P7 – O sistema apresenta opções de coleta

- Quais informações serão exibidas sobre cada serviço?
- O sistema apresentará datas disponíveis para coleta?
- Será informado o prazo estimado?
- Como James saberá se a empresa consegue retirar todo o lote?
- Existem restrições de quantidade ou localização?

---

## P8 – O sistema apresenta preços e condições

- Como os preços serão apresentados?
- O preço será calculado por quantidade, peso, distância ou serviço?
- Quais condições precisam ficar visíveis para James?
- Existirão custos adicionais?
- Como o sistema permitirá comparar os custos entre empresas?

---

## P9 – James compara as opções disponíveis

- Quais informações são mais importantes para a comparação?
- O sistema permitirá comparar empresas lado a lado?
- James poderá ordenar por preço, distância ou prazo?
- Como destacar empresas confiáveis ou regularizadas?
- Como evitar que a quantidade de informações torne a comparação confusa?

---

## P10 – James escolhe uma empresa

- Como James seleciona a opção desejada?
- O sistema deve mostrar um resumo antes da confirmação?
- James poderá visualizar detalhes da empresa antes de escolher?
- É possível alterar a escolha antes de concluir a solicitação?

---

## P11 – James solicita a coleta

- Quais informações precisam ser confirmadas antes de solicitar?
- James poderá escolher data e horário?
- O sistema apresentará um resumo da coleta?
- Como será confirmada a solicitação?
- A coleta poderá ser cancelada ou reagendada?

---

## P12 – James acompanha o processo de destinação

- Quais status serão apresentados?
- James receberá notificações quando houver alterações?
- Como ele poderá visualizar o andamento da coleta?
- O que acontece se houver atraso ou problema na destinação?
- Será possível consultar quem está responsável pelo processo?

---

## P13 – O sistema permite registrar um comprovante da destinação

- Quem adicionará o comprovante ao sistema?
- Quais formatos de arquivo serão aceitos?
- Como James saberá que o documento é válido?
- O comprovante ficará disponível no histórico?
- James poderá baixar ou compartilhar o comprovante posteriormente?

---

## P14 – James obtém maior segurança e controle sobre o descarte

- Como o sistema demonstrará que a destinação foi concluída?
- O histórico ficará armazenado para consultas futuras?
- James poderá consultar todos os lotes já descartados?
- O sistema permitirá gerar relatórios sobre as destinações realizadas?

---

## 02.7 Modelo GOMS
# Modelo GOMS

## 2º Cenário – Descarte de Equipamentos de Familiares

### Persona: Camila Fernandes

### Tarefa

**Realizar o descarte de um equipamento eletrônico utilizando o EcoTech.**

---

# Modelo GOMS

| **Elemento GOMS** | **Código** | **Descrição** |
|---|---|---|
| **Goal – Objetivo principal** | **G0** | Realizar o descarte adequado de um equipamento eletrônico utilizando o EcoTech. |
| **Goal – Subobjetivo** | **G1** | Identificar o equipamento eletrônico. |
| **Goal – Subobjetivo** | **G2** | Consultar informações sobre o resíduo identificado. |
| **Goal – Subobjetivo** | **G3** | Encontrar uma forma adequada de descarte. |
| **Goal – Subobjetivo** | **G4** | Escolher uma opção de destinação. |
| **Goal – Subobjetivo** | **G5** | Concluir o processo de descarte. |
| **Operator** | **O1** | Abrir o aplicativo EcoTech. |
| **Operator** | **O2** | Selecionar a opção de identificação de resíduo. |
| **Operator** | **O3** | Tirar uma foto do equipamento. |
| **Operator** | **O4** | Confirmar a foto. |
| **Operator** | **O5** | Visualizar o equipamento identificado pelo sistema. |
| **Operator** | **O6** | Consultar informações sobre o resíduo. |
| **Operator** | **O7** | Visualizar a estimativa de valor. |
| **Operator** | **O8** | Acessar as opções de descarte. |
| **Operator** | **O9** | Consultar pontos de coleta no mapa. |
| **Operator** | **O10** | Selecionar um ponto de coleta compatível. |
| **Operator** | **O11** | Consultar a opção de retirada. |
| **Operator** | **O12** | Visualizar opções de coleta disponíveis. |
| **Operator** | **O13** | Selecionar uma opção de coleta. |
| **Operator** | **O14** | Confirmar o endereço de retirada. |
| **Operator** | **O15** | Confirmar a solicitação de coleta. |
| **Operator** | **O16** | Acompanhar o status da solicitação. |

---

# Métodos

## M1 – Descarte em ponto de coleta

Utilizado quando a usuária consegue transportar o equipamento.


## 02.8 Requisitos Funcionais e Não Funcionais

Os requisitos detalhados do sistema estão disponíveis na página:

[➡️ Acessar Requisitos do Sistema](05-Requisitos-do-Sistema)

---

[⬅️ Voltar ao Menu](Home)