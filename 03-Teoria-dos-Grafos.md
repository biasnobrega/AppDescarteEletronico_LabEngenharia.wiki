# 03 Teoria dos Grafos

## 03.1 Modelagem do Problema Real como um Grafo

O mapa dos pontos de coleta de resíduos eletrônicos é representado como um grafo, no qual os pontos são conectados por arestas. Essa representação permite analisar distâncias entre locais e encontrar caminhos eficientes para o descarte.

## 03.2 Vértices e Arestas

### Vértices

Os vértices (nós) representam os pontos de coleta de resíduos eletrônicos. Cada ponto pode guardar informações como:

- localização;
- materiais aceitos;
- capacidade;
- horário de funcionamento;
- disponibilidade;
- realização de coleta;
- realização de triagem ou desmontagem.

**Na implementação:** cada vértice é um Ecoponto da Prefeitura de São Paulo e guarda `id` (P1, P2, …), rótulo (nome do Ecoponto e bairro) e peso = capacidade de recebimento varia conforme o Ecoponto). Os demais atributos acima ficam para etapas futuras.

### Arestas

As arestas (arcos) representam as conexões entre os pontos de coleta. Os pesos podem representar:

- distância;
- tempo de deslocamento;
- outra medida relacionada ao deslocamento entre os pontos.

**Na implementação:** o peso da aresta é a distância aproximada em km e cada Ecoponto é ligado aos quatro vizinhos mais próximos.

## 03.3 Categoria do Grafo

**Grafo não orientado com peso nos vértices e nas arestas** — categoria **3** da proposta do projeto.

- **Não orientado:** a distância entre dois pontos é a mesma nos dois sentidos (ruas de mão única não foram modeladas).
- **Peso nas arestas:** a pergunta central do problema é de distância.
- **Peso nos vértices:** cada Ecoponto tem uma capacidade de recebimento, que poderá restringir as indicações no futuro.

## 03.4 Tipo do Grafo

O grafo representa a rede de pontos de coleta do EcoTech e é composto por:

- pontos de coleta como vértices;
- conexões entre os pontos como arestas;
- informações associadas aos vértices;
- distância associada às conexões.

O objetivo é usar essa estrutura para estudar a rede e identificar caminhos eficientes.

## 03.5 Dados e Implementação

- **Fonte dos dados:** lista oficial de Ecopontos da [Prefeitura de São Paulo](https://prefeitura.sp.gov.br/w/conhe%C3%A7a-os-ecopontos-da-cidade-de-s%C3%A3o-paulo).
- **Distâncias:** a fonte não traz coordenadas; as distâncias foram estimadas a partir da localização aproximada de cada subprefeitura.
- **Linguagem e estrutura:** Python, classe `Grafo` com lista de adjacência (adequada a grafos esparsos).
- **Arquivo `grafo.txt`:** 1ª linha = categoria (3); 2ª = número de vértices; uma linha por vértice (`id "rótulo" peso`); número de arestas; uma linha por aresta (`v1 v2 peso`).

```text
3
125
P1 "Viaduto Eng. Alberto Badra - Aricanduva" 150
...
308
P1 P2 1.1
P1 P3 1.6
```

### Visualização do grafo completo
<img width="600" height="382" alt="Captura de Tela 2026-11-20 às 23 30 40" src="https://github.com/user-attachments/assets/feaafb5d-62f8-47b0-a0db-8a14a6cda71b" />


---
## 03.6 Análise Quantitativa dos Dados

| Atributo | Valor |
|---|---|
| Vértices | 125 |
| Arestas | 308 |
| Peso dos vértices | capacidade em m³ (varia por Ecoponto) |
| Peso das arestas (km) | mín. 0,0 · máx. 8,6 · média 1,96 · mediana 1,5 · soma 604,5 |
| Grau dos vértices | mín. 4 · máx. 8 · média 4,93 |
| Densidade | 0,040 (grafo esparso) |
| Distribuição de graus | grau 4: 57 · grau 5: 31 · grau 6: 29 · grau 7: 5 · grau 8: 3 |


![[Distribuição de graus e de distâncias](https://claude.ai/chat/images/fig_stats.png)](images/fig_stats.png)

---
## 03.7 Solução do Problema (Item 1)

### Menor caminho entre dois pontos — Dijkstra

Responde "qual o trajeto mais curto entre dois Ecopontos?". Exemplo: **P1 → P80 = 31,8 km em 12 trechos**.

- **Complexidade:** O((V + A) log V), com fila de prioridade (heap).

### Pontos mais próximos de um ponto

O mesmo algoritmo, ordenando as distâncias. Para o P1, os 5 mais próximos são:

| Posição | Ecoponto | Distância |
|---|---|---|
| 1 | P4 | 0,7 km |
| 2 | P2 | 1,1 km |
| 3 | P3 | 1,6 km |
| 4 | P69 | 2,6 km |
| 5 | P108 | 2,8 km |

É a base para a consulta "Ecoponto mais próximo de mim" no app.

### Árvore Geradora Mínima — Kruskal

Rede de menor distância total que mantém todos os pontos conectados: **124 arestas, 176,7 km** — ou seja, **29,2 % dos 604,5 km** do grafo completo.

<img width="474" height="391" alt="Captura de Tela 2026-11-20 às 23 29 03" src="https://github.com/user-attachments/assets/901a5af5-d7bc-4490-ac0d-4d973ea636f3" />

---
## 03.8 Características do Grafo (Item 2)

| Característica | Resultado | Interpretação |
|---|---|---|
| Conexidade | Conexo | Há caminho entre qualquer par de Ecopontos |
| Graus | mín. 4, máx. 8, média 4,93; 36 vértices de grau ímpar | Rede esparsa; nenhum ponto isolado |
| Coloração (Welsh-Powell) | 5 cores (número cromático exato = 5) | 5 grupos de pontos sem vizinhos diretos entre si |
| Euleriano | Não (36 vértices de grau ímpar) | Seriam necessárias ao menos 18 arestas duplicadas |
| Hamiltoniano | Não admite ciclo nem caminho | 19 pontos de articulação e 6 blocos-folha |
| Articulações e pontes (Tarjan) | 19 pontos de articulação e 7 pontes | A rede se divide se esses pontos ou ligações forem removidos |

**Notas:**

- **Coloração:** existe uma clique de 5 pontos mutuamente vizinhos (P9, P10, P11, P12, P13), então são necessárias ao menos 5 cores; o algoritmo usou exatamente 5.
- **Hamiltoniano:** decidir isso é NP-completo. O programa usa condições necessárias (2-conexidade e blocos-folha), a condição suficiente de Dirac e a heurística de rotações de Pósa. Aqui a inexistência é provada, não estimada.
- **Pontes:** P55–P54, P88–P16, P119–P113, P92–P9, P46–P30, P48–P94 e P3–P45.

<img width="530" height="291" alt="Captura de Tela 2026-11-20 às 23 31 38" src="https://github.com/user-attachments/assets/dd470619-8325-4a37-a490-6a4eb078c4fa" />


*Cores = coloração; contorno preto = ponto de articulação; arestas vermelhas = pontes.*

---

## 03.9 Aplicação (menu de opções)

Para executar: `python3 ecotech.py` (na pasta do `grafo.txt`) e usar a opção 1 para carregar o grafo.

| Opção | Função | Técnica |
|---|---|---|
| 1–9 | Ler/gravar arquivo, inserir/remover vértice e aresta, mostrar arquivo e grafo, conexidade | DFS |
| 10 | Menor caminho entre dois pontos | Dijkstra |
| 11 | Pontos mais próximos de um ponto | Dijkstra |
| 12 | Rede mínima entre os pontos | Kruskal (AGM) |
| 13 | Graus dos vértices | Grau / aperto de mãos |
| 14 | Coloração | Welsh-Powell + clique |
| 15 | Grafo euleriano? | Teorema de Euler |
| 16 | Grafo hamiltoniano? | Dirac, Pósa, blocos |
| 17 | Pontos de articulação e pontes | Tarjan (DFS) |
| 18 | Encerrar | — |

---
## 03.10 Testes e Validação

- Cada opção foi testada com caso de sucesso e caso de erro (vértice inexistente, grafo vazio, grafo desconexo) e com grafos pequenos de resposta conhecida.
- Os resultados foram conferidos com a biblioteca **NetworkX**: Dijkstra em 200 pares de vértices sorteados, peso da AGM, articulações, pontes e blocos.
- As saídas completas dos testes estão no relatório da Parte 3.

## 03.11 Integração no backend EcoTech

O mesmo grafo entregue nesta parte foi incorporado ao backend da API (FastAPI em AWS Lambda). O módulo `backend/app/graph.py` reaproveita a lista de adjacência e expõe três endpoints usados pelo app:

| Endpoint | Função | Técnica |
|---|---|---|
| `GET /collection-points/graph` | Devolve a lista de vértices e arestas para desenhar a rede no mapa | Lista de adjacência |
| `GET /collection-points/nearest?lat=&lng=` | Ecoponto mais próximo da localização do usuário | Haversine sobre a coordenada aproximada do vértice |
| `GET /collection-points/{origem}/route-to/{destino}` | Trajeto mais curto entre dois Ecopontos | Dijkstra com heap |

Exemplo validado em produção: `GET /collection-points/P1/route-to/P120` devolve **12 saltos / 21,1 km**.

## 03.12 Limitações e Próximos Passos

**Limitações**

- As distâncias são estimadas; os resultados em km não são distâncias viárias reais.
- As 19 articulações e 7 pontes vêm da regra dos quatro vizinhos mais próximos, que não cria ligações entre regiões; na malha real da cidade a rede é mais conectada. O resultado descreve o modelo, não a cidade.
- O grafo é não orientado e usa só distância (sem trânsito, tempo ou sentido das ruas).

**Próximos passos**

- Geocodificar os endereços dos Ecopontos para obter distâncias reais e conectar regiões vizinhas.
- Receber a localização do usuário, ligá-la ao vértice mais próximo e usar a opção **11** como "Ecoponto mais próximo".
- Usar o peso dos vértices (capacidade) como restrição nas indicações, e a IA para identificar o resíduo e estimar seu valor.

---

## 🔗 Relação com o sistema

A Teoria dos Grafos está diretamente relacionada ao funcionamento do EcoTech: a rede de pontos de coleta é analisada para auxiliar na escolha de locais e rotas. A solução combina:

**Inteligência Artificial + Geolocalização + Teoria dos Grafos**

para facilitar a identificação e a destinação dos resíduos eletrônicos.

[⬅️ Voltar ao Menu](Home)