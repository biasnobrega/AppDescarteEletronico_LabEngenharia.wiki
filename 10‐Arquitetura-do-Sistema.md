## 10.1 Arquitetura

O EcoTech poderá ser organizado em diferentes componentes:

```text
                    ECO TECH
                       │
        ┌──────────────┼──────────────┐
        ↓              ↓              ↓
    Interface       Backend           IA
        │              │              │
        │              ↓              │
        │        Banco de Dados       │
        │              │              │
        └──────────────┼──────────────┘
                       ↓
                 Mapas e Grafos
Cada componente terá uma função específica dentro da plataforma.
10.2 Tecnologias
A proposta inicial considera Python como tecnologia para o desenvolvimento.
O projeto também poderá utilizar tecnologias relacionadas a:
Inteligência Artificial;
Banco de dados;
Geolocalização;
Mapas;
Desenvolvimento de interfaces;
Algoritmos de grafos.
10.3 Banco de Dados
O sistema deverá armazenar informações relacionadas a:
Usuários;
Empresas;
Resíduos;
Pontos de coleta;
Materiais;
Capacidade;
Solicitações;
Histórico.
Esses dados serão utilizados pelas diferentes funcionalidades do sistema.
10.4 Fluxo do Sistema
O fluxo principal poderá ser representado da seguinte forma:
Usuário
   ↓
Cadastro/Login
   ↓
Identificação do resíduo
   ↓
Foto
   ↓
IA
   ↓
Tipo do resíduo
   ↓
Peso/Quantidade
   ↓
Estimativa
   ↓
Busca de pontos
   ↓
Análise de distância e capacidade
   ↓
Melhor ponto
   ↓
Rota ou solicitação de retirada