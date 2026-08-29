## 03.1 Modelagem do Problema Real como um Grafo

O mapa dos pontos de coleta será representado como um grafo, no qual os diferentes pontos são relacionados por conexões.

Essa representação possibilita analisar as distâncias entre os locais e encontrar caminhos mais eficientes.

---

## 03.2 Vértices e Arestas

### Vértices

Os **vértices (nós)** representam os pontos de coleta de resíduos eletrônicos.

Cada ponto poderá possuir informações como:

- localização;
- materiais aceitos;
- capacidade;
- horário de funcionamento;
- disponibilidade;
- realização de coleta;
- realização de triagem ou desmontagem.

### Arestas

As **arestas (arcos)** representam as conexões entre os pontos de coleta.

Os pesos das arestas poderão representar:

- distância;
- tempo de deslocamento;
- ou outra medida relacionada ao deslocamento entre os pontos.

---

## 03.3 Categoria do Grafo

A categoria escolhida para o projeto é:

> **Grafo não orientado com peso nos vértices e nas arestas.**

Essa categoria corresponde ao **valor 3** definido na proposta do projeto.

---

## 03.4 Tipo do Grafo

O grafo será utilizado para representar a rede de pontos de coleta do EcoTech.

A estrutura será composta por:

- pontos de coleta como vértices;
- conexões entre os pontos como arestas;
- informações associadas aos vértices;
- distância ou tempo associados às conexões.

O objetivo é utilizar essa estrutura para estudar a rede e auxiliar na identificação de caminhos mais eficientes.

### Representação

<img width="494" height="381" alt="image" src="https://github.com/user-attachments/assets/fdafa5e9-cd7c-4d1b-885a-a46f7d212913" />
<img width="488" height="638" alt="image" src="https://github.com/user-attachments/assets/41d3edd7-0ad8-40d8-9396-30fa05c32b82" />

---

## 🔗 Relação com o sistema

A Teoria dos Grafos está diretamente relacionada ao funcionamento do EcoTech.

A rede de pontos de coleta poderá ser analisada para auxiliar na escolha de locais e rotas.

Dessa forma, a solução combina:

**Inteligência Artificial + Geolocalização + Teoria dos Grafos**

para facilitar a identificação e a destinação dos resíduos eletrônicos.

---

[⬅️ Voltar ao Menu](Home)