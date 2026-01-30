# DIO – Calculadora EcoTrip: Simulador de Impacto Ambiental para Viagens

[Calculadora EcoTrip - Simulador de Impacto Ambiental para Viagens]
(https://web.dio.me/lab/calculadora-ecotrip-simulador-de-impacto-ambiental-para-viagens/learning/0c97038d-5595-4102-924a-eae2d11fc090)

## Objetivo do Projeto

Desenvolver uma aplicação web capaz de simular o impacto ambiental de viagens, calculando emissões de CO₂ a partir de:

- origem e destino informados pelo usuário;
- distância calculada automaticamente via serviço de rotas;
- meio de transporte selecionado;
- fatores de emissão parametrizados.

## Tecnologias Utilizadas

### Frontend

- HTML5
- CSS3
- JavaScript (Vanilla)

### Backend

- Node.js
- Express
- OpenRouteService API
- PDFKit

## ESTRUTURA DO PROJETO

dio_calculadora_ecologica/
│
├── backend/
│   ├── package.json
│   ├── server.js
│   ├── pdf.js
│
├── frontend/
│   ├── index.html
│   ├── assets/
│   │   ├── css/
│   │   │   └── style.css
│   │   ├── img/
│   │   │   ├── site.webmanifest
│   │   │   └── favicon.ico
│   │   └── js/
│   │       └── index.js
│
└── README.md

## DOCUMENTAÇÃO DOS ARQUIVOS

package.json
    Define dependências do backend: Express, dotenv, cors, node-fetch, pdfkit.
    Usa Node.js >= 18.
    Script principal: start executa server.js.
server.js
    API REST com Express.
    Endpoints:
    /api/suggest: Autocomplete de locais via OpenRouteService.
    /api/distance: Calcula distância entre origem/destino.
    /api/calc: Calcula emissões, registra cálculo, retorna ID e URL do PDF.
    /api/receipt/:id.pdf: Gera recibo em PDF sob demanda.
    Requer variáveis de ambiente: ORS_API_KEY (obrigatório), ALLOWED_ORIGINS (opcional).
    Serve frontend estático se necessário.
pdf.js
    Função buildReceiptPdf gera recibo em PDF usando PDFKit.
    Recebe dados do cálculo (ID, data, inputs, resultados, fatores, versão, provider).
    Formata dados, imprime seções, listas e valores, garantindo layout limpo.
index.html
    Estrutura principal da interface web.
    Carrega CSS, JS, favicon e manifest.
    Exibe formulário para entrada de dados (origem, destino, transporte).
    Mostra resultados: distância, emissões, créditos de compensação, recibo.
index.js
    Lógica do frontend: manipulação DOM, integração com backend.
    Define fatores de emissão por km para cada transporte.
    Realiza chamadas à API para autocomplete, cálculo de distância e emissões.
    Atualiza interface conforme entrada do usuário e resposta do backend.
style.css
    Define tema visual: cores, tipografia, espaçamentos, responsividade.
    Utiliza variáveis CSS para fácil manutenção.
    Estiliza componentes: header, painel de entrada, resultados, botões.
site.webmanifest
    Manifesto PWA: define ícones, cores, modo de exibição.
    Permite instalação como app web.
favicon.ico
    Ícone do site (formato .ico).