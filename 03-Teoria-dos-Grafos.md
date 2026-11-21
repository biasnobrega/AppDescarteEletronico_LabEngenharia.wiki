<head></head><h2 style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">03.1 Modelagem do Problema Real como um Grafo</h2><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">O mapa dos pontos de coleta será representado como um grafo, no qual os diferentes pontos são relacionados por conexões.</p><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Essa representação possibilita analisar as distâncias entre os locais e encontrar caminhos mais eficientes.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">03.2 Vértices e Arestas</h2><h3 style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Vértices</h3><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Os<span class="Apple-converted-space"> </span><strong>vértices (nós)</strong><span class="Apple-converted-space"> </span>representam os pontos de coleta de resíduos eletrônicos.</p><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Cada ponto poderá possuir informações como:</p><ul style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li>localização;</li><li>materiais aceitos;</li><li>capacidade;</li><li>horário de funcionamento;</li><li>disponibilidade;</li><li>realização de coleta;</li><li>realização de triagem ou desmontagem.</li></ul><blockquote style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><p><strong>Na implementação atual (Parte 3)</strong>, cada vértice é um Ecoponto da Prefeitura de São Paulo e guarda<span class="Apple-converted-space"> </span><strong>id</strong><span class="Apple-converted-space"> </span>(P1, P2, …),<span class="Apple-converted-space"> </span><strong>rótulo</strong><span class="Apple-converted-space"> </span>(nome do Ecoponto e bairro) e<span class="Apple-converted-space"> </span><strong>peso = capacidade de recebimento (150 m³)</strong>. Os demais atributos acima ficam para etapas futuras.</p></blockquote><h3 style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Arestas</h3><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">As<span class="Apple-converted-space"> </span><strong>arestas (arcos)</strong><span class="Apple-converted-space"> </span>representam as conexões entre os pontos de coleta.</p><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Os pesos das arestas poderão representar:</p><ul style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li>distância;</li><li>tempo de deslocamento;</li><li>ou outra medida relacionada ao deslocamento entre os pontos.</li></ul><blockquote style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><p><strong>Na implementação atual</strong>, o peso da aresta é a<span class="Apple-converted-space"> </span><strong>distância aproximada em km</strong>, e cada Ecoponto é ligado aos<span class="Apple-converted-space"> </span><strong>quatro vizinhos mais próximos</strong>.</p></blockquote><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">03.3 Categoria do Grafo</h2><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">A categoria escolhida para o projeto é:</p><blockquote style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><p><strong>Grafo não orientado com peso nos vértices e nas arestas.</strong></p></blockquote><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Essa categoria corresponde ao<span class="Apple-converted-space"> </span><strong>valor 3</strong><span class="Apple-converted-space"> </span>definido na proposta do projeto.</p><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>Por que não orientado:</strong><span class="Apple-converted-space"> </span>a distância entre dois pontos é a mesma nos dois sentidos (ruas de mão única não foram modeladas).<span class="Apple-converted-space"> </span><strong>Por que peso nas arestas:</strong><span class="Apple-converted-space"> </span>a pergunta central do problema é de distância.<span class="Apple-converted-space"> </span><strong>Por que peso nos vértices:</strong><span class="Apple-converted-space"> </span>cada Ecoponto tem uma capacidade de recebimento, que poderá restringir as indicações no futuro.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">03.4 Tipo do Grafo</h2><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">O grafo será utilizado para representar a rede de pontos de coleta do EcoTech.</p><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">A estrutura será composta por:</p><ul style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li>pontos de coleta como vértices;</li><li>conexões entre os pontos como arestas;</li><li>informações associadas aos vértices;</li><li>distância ou tempo associados às conexões.</li></ul><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">O objetivo é utilizar essa estrutura para estudar a rede e auxiliar na identificação de caminhos mais eficientes.</p><h3 style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Representação</h3><span style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-family: -webkit-standard; font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; display: inline !important; float: none;">&lt;img width="494" height="381" alt="image" src="https://github.com/user-attachments/assets/fdafa5e9-cd7c-4d1b-885a-a46f7d212913" /&gt; &lt;img width="488" height="638" alt="image" src="https://github.com/user-attachments/assets/41d3edd7-0ad8-40d8-9396-30fa05c32b82" /&gt;</span><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">03.5 Dados e Implementação</h2><ul style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li><strong>Fonte dos dados:</strong><span class="Apple-converted-space"> </span>lista oficial de Ecopontos da<span class="Apple-converted-space"> </span><a href="https://prefeitura.sp.gov.br/w/conhe%C3%A7a-os-ecopontos-da-cidade-de-s%C3%A3o-paulo">Prefeitura de São Paulo</a><span class="Apple-converted-space"> </span>(nome, bairro e subprefeitura).</li><li><strong>Tamanho do grafo:</strong><span class="Apple-converted-space"> </span><strong>125 vértices e 308 arestas</strong>.</li><li><strong>Distâncias:</strong><span class="Apple-converted-space"> </span>a fonte não traz coordenadas; as distâncias foram<span class="Apple-converted-space"> </span><strong>estimadas</strong><span class="Apple-converted-space"> </span>a partir da localização aproximada de cada subprefeitura.</li><li><strong>Linguagem e estrutura:</strong><span class="Apple-converted-space"> </span>Python, classe<span class="Apple-converted-space"> </span><code>Grafo</code><span class="Apple-converted-space"> </span>com<span class="Apple-converted-space"> </span><strong>lista de adjacência</strong><span class="Apple-converted-space"> </span>(adequada a grafos esparsos).</li><li><strong>Arquivo<span class="Apple-converted-space"> </span><code>grafo.txt</code>:</strong><span class="Apple-converted-space"> </span>1ª linha = categoria (3); 2ª = número de vértices; uma linha por vértice (<code>id "rótulo" peso</code>); número de arestas; uma linha por aresta (<code>v1 v2 peso</code>).</li></ul><pre style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code>3
125
P1 "Viaduto Eng. Alberto Badra - Aricanduva" 150
...
308
P1 P2 1.1
P1 P3 1.6
</code></pre><h3 style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Visualização do grafo completo</h3><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><a href="https://claude.ai/chat/images/grafo_ecotech.png">Grafo completo do EcoTech</a></p><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><em>Layout por forças (não geográfico): pontos ligados ficam próximos. Pode ser gerado com<span class="Apple-converted-space"> </span><code>desenhar_grafo.py</code>.</em></p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">03.6 Análise Quantitativa dos Dados</h2>
Atributo | Valor
-- | --
Vértices | 125
Arestas | 308
Peso dos vértices | 150 m³ em todos
Peso das arestas (km) | mín. 0,0 · máx. 8,6 · média 1,96 · mediana 1,5 · soma 604,5
Grau dos vértices | mín. 4 · máx. 8 · média 4,93
Densidade | 0,040 (grafo esparso)
Distribuição de graus | grau 4: 57 · grau 5: 31 · grau 6: 29 · grau 7: 5 · grau 8: 3

<hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">03.10 Testes e Validação</h2><ul style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li>Cada opção foi testada com<span class="Apple-converted-space"> </span><strong>caso de sucesso e caso de erro</strong><span class="Apple-converted-space"> </span>(vértice inexistente, grafo vazio, grafo desconexo) e com grafos pequenos de resposta conhecida.</li><li>Os resultados foram conferidos com a biblioteca<span class="Apple-converted-space"> </span><strong>NetworkX</strong>: Dijkstra em 200 pares de vértices sorteados, peso da AGM, articulações, pontes e blocos.</li><li>As saídas completas dos testes estão no relatório da Parte 3.</li></ul><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">03.11 Limitações e Próximos Passos</h2><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>Limitações</strong></p><ul style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li>As distâncias são<span class="Apple-converted-space"> </span><strong>estimadas</strong>; os resultados em km não são distâncias viárias reais.</li><li>As 19 articulações e 7 pontes vêm da regra dos quatro vizinhos mais próximos, que não cria ligações entre regiões; na malha real da cidade a rede é mais conectada. O resultado descreve o<span class="Apple-converted-space"> </span><strong>modelo</strong>, não a cidade.</li><li>O grafo é não orientado e usa só distância (sem trânsito, tempo ou sentido das ruas).</li></ul><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>Próximos passos</strong></p><ol style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li>Geocodificar os endereços dos Ecopontos para obter distâncias reais e conectar regiões vizinhas.</li><li>Receber a localização do usuário, ligá-la ao vértice mais próximo e usar a opção 11 como "Ecoponto mais próximo".</li><li>Usar o peso dos vértices (capacidade) como restrição nas indicações, e a IA para identificar o resíduo e estimar seu valor.</li></ol><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">🔗 Relação com o sistema</h2><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">A Teoria dos Grafos está diretamente relacionada ao funcionamento do EcoTech.</p><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">A rede de pontos de coleta poderá ser analisada para auxiliar na escolha de locais e rotas.</p><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Dessa forma, a solução combina:</p><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>Inteligência Artificial + Geolocalização + Teoria dos Grafos</strong></p><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">para facilitar a identificação e a destinação dos resíduos eletrônicos.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><a href="https://claude.ai/chat/Home">⬅️ Voltar ao Menu</a></p>## 03.1 Modelagem do Problema Real como um Grafo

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

> **Na implementação atual (Parte 3)**, cada vértice é um Ecoponto da Prefeitura de São Paulo e guarda **id** (P1, P2, …), **rótulo** (nome do Ecoponto e bairro) e **peso = capacidade de recebimento (150 m³)**. Os demais atributos acima ficam para etapas futuras.

### Arestas

As **arestas (arcos)** representam as conexões entre os pontos de coleta.

Os pesos das arestas poderão representar:

- distância;
- tempo de deslocamento;
- ou outra medida relacionada ao deslocamento entre os pontos.

> **Na implementação atual**, o peso da aresta é a **distância aproximada em km**, e cada Ecoponto é ligado aos **quatro vizinhos mais próximos**.

---

## 03.3 Categoria do Grafo

A categoria escolhida para o projeto é:

> **Grafo não orientado com peso nos vértices e nas arestas.**

Essa categoria corresponde ao **valor 3** definido na proposta do projeto.

**Por que não orientado:** a distância entre dois pontos é a mesma nos dois sentidos (ruas de mão única não foram modeladas). **Por que peso nas arestas:** a pergunta central do problema é de distância. **Por que peso nos vértices:** cada Ecoponto tem uma capacidade de recebimento, que poderá restringir as indicações no futuro.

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

## 03.5 Dados e Implementação

- **Fonte dos dados:** lista oficial de Ecopontos da [[Prefeitura de São Paulo](https://prefeitura.sp.gov.br/w/conhe%C3%A7a-os-ecopontos-da-cidade-de-s%C3%A3o-paulo)](https://prefeitura.sp.gov.br/w/conhe%C3%A7a-os-ecopontos-da-cidade-de-s%C3%A3o-paulo) (nome, bairro e subprefeitura).
- **Tamanho do grafo:** **125 vértices e 308 arestas**.
- **Distâncias:** a fonte não traz coordenadas; as distâncias foram **estimadas** a partir da localização aproximada de cada subprefeitura.
- **Linguagem e estrutura:** Python, classe `Grafo` com **lista de adjacência** (adequada a grafos esparsos).
- **Arquivo `grafo.txt`:** 1ª linha = categoria (3); 2ª = número de vértices; uma linha por vértice (`id "rótulo" peso`); número de arestas; uma linha por aresta (`v1 v2 peso`).

```
3
125
P1 "Viaduto Eng. Alberto Badra - Aricanduva" 150
...
308
P1 P2 1.1
P1 P3 1.6
```

### Visualização do grafo completo

![[Grafo completo do EcoTech](https://claude.ai/chat/images/grafo_ecotech.png)](images/grafo_ecotech.png)

*Layout por forças (não geográfico): pontos ligados ficam próximos. Pode ser gerado com `desenhar_grafo.py`.*

---

## 03.6 Análise Quantitativa dos Dados

| Atributo | Valor |
|---|---|
| Vértices | 125 |
| Arestas | 308 |
| Peso dos vértices | 150 m³ em todos |
| Peso das arestas (km) | mín. 0,0 · máx. 8,6 · média 1,96 · mediana 1,5 · soma 604,5 |
| Grau dos vértices | mín. 4 · máx. 8 · média 4,93 |
| Densidade | 0,040 (grafo esparso) |
| Distribuição de graus | grau 4: 57 · grau 5: 31 · grau 6: 29 · grau 7: 5 · grau 8: 3 |

![[Distribuição de graus e de distâncias](https://claude.ai/chat/images/fig_stats.png)](images/fig_stats.png)

---

## 03.7 Solução do Problema (Item 1)

### Menor caminho entre dois pontos — Dijkstra

Responde "qual o trajeto mais curto entre dois Ecopontos?". Exemplo: **P1 → P80 = 31,8 km em 12 trechos**.

![[Menor caminho P1 a P80](https://claude.ai/chat/images/fig_caminho.png)](images/fig_caminho.png)

*Complexidade: O((V + A) log V), com fila de prioridade (heap).*

### Pontos mais próximos de um ponto

O mesmo algoritmo, ordenando as distâncias. Para o P1, os 5 mais próximos são P4 (0,7 km), P2 (1,1 km), P3 (1,6 km), P69 (2,6 km) e P108 (2,8 km). É a base para a futura consulta "Ecoponto mais próximo de mim".

### Árvore Geradora Mínima — Kruskal

Rede de menor distância total que mantém todos os pontos conectados: **124 arestas, 176,7 km**, ou seja, 29,2% dos 604,5 km do grafo completo.

![[Árvore Geradora Mínima](https://claude.ai/chat/images/fig_agm.png)](images/fig_agm.png)

---

## 03.8 Características do Grafo (Item 2)

| Característica | Resultado | Interpretação |
|---|---|---|
| Conexidade | Conexo | Há caminho entre qualquer par de Ecopontos |
| Graus | mín. 4, máx. 8, média 4,93; 36 vértices de grau ímpar | Rede esparsa; nenhum ponto isolado |
| Coloração (Welsh-Powell) | **5 cores** (número cromático exato = 5) | 5 grupos de pontos sem vizinhos diretos entre si |
| Euleriano | **Não** (36 vértices de grau ímpar) | Seriam necessárias ao menos 18 arestas duplicadas |
| Hamiltoniano | **Não** admite ciclo nem caminho | 19 pontos de articulação e 6 blocos-folha |
| Articulações e pontes (Tarjan) | **19** pontos de articulação e **7** pontes | A rede se divide se esses pontos ou ligações forem removidos |

- **Coloração:** existe uma clique de 5 pontos mutuamente vizinhos (P9, P10, P11, P12, P13), então são necessárias ao menos 5 cores; o algoritmo usou exatamente 5.
- **Hamiltoniano:** decidir isso é NP-completo. O programa usa condições necessárias (2-conexidade e blocos-folha), a condição suficiente de Dirac e a heurística de rotações de Pósa. Aqui a inexistência é **provada**, não estimada.
- **Pontes:** P55–P54, P88–P16, P119–P113, P92–P9, P46–P30, P48–P94 e P3–P45.

![[Coloração, articulações e pontes](https://claude.ai/chat/images/fig_coloracao.png)](images/fig_coloracao.png)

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

- Cada opção foi testada com **caso de sucesso e caso de erro** (vértice inexistente, grafo vazio, grafo desconexo) e com grafos pequenos de resposta conhecida.
- Os resultados foram conferidos com a biblioteca **NetworkX**: Dijkstra em 200 pares de vértices sorteados, peso da AGM, articulações, pontes e blocos.
- As saídas completas dos testes estão no relatório da Parte 3.

---

## 03.11 Limitações e Próximos Passos

**Limitações**

- As distâncias são **estimadas**; os resultados em km não são distâncias viárias reais.
- As 19 articulações e 7 pontes vêm da regra dos quatro vizinhos mais próximos, que não cria ligações entre regiões; na malha real da cidade a rede é mais conectada. O resultado descreve o **modelo**, não a cidade.
- O grafo é não orientado e usa só distância (sem trânsito, tempo ou sentido das ruas).

**Próximos passos**

1. Geocodificar os endereços dos Ecopontos para obter distâncias reais e conectar regiões vizinhas.
2. Receber a localização do usuário, ligá-la ao vértice mais próximo e usar a opção 11 como "Ecoponto mais próximo".
3. Usar o peso dos vértices (capacidade) como restrição nas indicações, e a IA para identificar o resíduo e estimar seu valor.

---

## 🔗 Relação com o sistema

A Teoria dos Grafos está diretamente relacionada ao funcionamento do EcoTech.

A rede de pontos de coleta poderá ser analisada para auxiliar na escolha de locais e rotas.

Dessa forma, a solução combina:

**Inteligência Artificial + Geolocalização + Teoria dos Grafos**

para facilitar a identificação e a destinação dos resíduos eletrônicos.

---

[[⬅️ Voltar ao Menu](https://claude.ai/chat/Home)](Home)