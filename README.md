
DOCUMENTAÇÃO GLOBAL DE ARQUITETURA, NEGÓCIO E ENGENHARIA DE MLOPS: QUANTAI
================================================================================

Este documento consolida a visão estratégica de negócio, os diferenciais de 
engenharia de software, o plano de transição de carreira e toda a especificação 
técnica da plataforma QuantAI — uma arquitetura poliglota distribuída voltada para 
o ecossistema de Fintechs, Bancos Digitais e Engenharia de Machine Learning.

--------------------------------------------------------------------------------
1. ESTRATÉGIA DE TRANSIÇÃO DE CARREIRA (DEVELOPER -> DATA/MLOPS ENGINNER)
--------------------------------------------------------------------------------

1.1 O Superpoder do Desenvolvedor na Área de Dados
Profissionais de dados puramente analíticos costumam falhar em colocar modelos 
em produção por falta de maturidade em engenharia de software. Como desenvolvedor, 
seu perfil elimina essa lacuna porque você já domina:
- Práticas de código limpo (Clean Code) e padrões de projeto.
- Versionamento rigoroso (Git/GitHub).
- Containerização e infraestrutura isolada (Docker).
- Arquitetura de microsserviços, contratos de API e comunicação HTTP.

1.2 Posicionamento de Perfil (LinkedIn e GitHub)
Evite se posicionar como "Iniciante em Transição". Utilize títulos que reflitam 
a união dos seus dois universos de competência:
- Engenheiro de Software | Data Platform & MLOps
- Engenheiro de Dados focado em Infraestrutura de IA

1.3 O Diferencial de Testabilidade
Enquanto times tradicionais de dados focam apenas em scripts soltos no Jupyter 
Notebook, seu portfólio se destaca ao aplicar "testes unitários para dados", 
garantindo qualidade de schema e integridade antes do treinamento dos modelos 
de inteligência artificial.

--------------------------------------------------------------------------------
2. MAPEAMENTO INICIAL DE PROJETOS ANALÍTICOS (PORTFÓLIO)
--------------------------------------------------------------------------------

Antes da consolidação do escopo final focado em Fintech, foram mapeados 5 
cenários de projetos robustos para demonstrar habilidades poliglotas:

1. Copiloto de Business Intelligence (BI) Multi-Banco: Motor Text-to-SQL 
   orquestrado em Java consultando bancos transacionais (MySQL) e analíticos (Postgres)
   de forma unificada através de chamadas intermediadas por FastAPI.
2. Sistema Avançado de Auditoria de Documentos (RAG Híbrido): Ingestão pesada 
   de arquivos via Python, vetorização e orquestração de busca semântica em Java 
   usando PostgreSQL (pgvector).
3. Marketplace de Agentes de IA com Rate Limiting: Sistema estilo SaaS com 
   validação de tokens em alta performance (FastAPI) e controle de ciclo de 
   vida de agentes de IA estruturados em Java.
4. Triagem Automatizada de E-commerce com Function Calling: Chatbot em Java 
   que usa ferramentas de forma autônoma para acionar microsserviços em Python 
   para fretes e recomendações.
5. Plataforma de Análise de Sentimento e Alertas para Investidores / Crédito: 
   Engine quantitativa orientada a números onde a IA escreve códigos matemáticos 
   dinâmicos para analisar séries temporais de dados e tomar decisões analíticas.
   (Cenário selecionado e expandido abaixo).

--------------------------------------------------------------------------------
3. ESPECIFICAÇÃO DE NEGÓCIO (FINTECH & BANCO DIGITAL DOMAIN)
--------------------------------------------------------------------------------

3.1 Escopo e Objetivos Comerciais
O objetivo comercial do sistema é automatizar a concessão de empréstimos pessoais 
e pedidos de aumento de limite de crédito. O sistema foca em:
- Redução do NPL (Non-Performing Loans / Inadimplência): Evitar cessão de crédito 
  para clientes com alta probabilidade de calote.
- Mitigação de Fraude de Identidade: Detectar tentativas de golpes usando 
  dados sintéticos ou documentos fraudados.
- Garantia de Baixo Frito (SLA): O tempo total de resposta de pontuação e política 
  de risco na tela do usuário não deve ultrapassar 150ms.

3.2 Faixas de Decisão (Políticas de Risco de Crédito)
A esteira de crédito consome as variáveis do cliente e atribui uma pontuação 
(Score de Risco) de 0 a 1000 pontos. O negócio dita as seguintes ações automáticas:
- Score de 0 a 400 (Risco Crítico): RECUSA_AUTOMATICA. Bloqueio imediato do pedido.
- Score de 401 a 700 (Risco Moderado): ANALISE_DE_MARGEM. Ofertas condicionais 
  (redução do valor solicitado em 50% ou acréscimo de taxas de juros).
- Score de 701 a 1000 (Risco Baixo): APROVACAO_AUTOMATICA. Liberação do saldo 
  na conta digital do cliente instantaneamente.

3.3 KPIs de Negócio para Monitoramento
- Taxa de Default (Inadimplência a 90 dias): Volume financeiro em atraso crítico.
- Taxa de Falsos Positivos: Clientes legítimos bloqueados erroneamente.

--------------------------------------------------------------------------------
4. ESPECIFICAÇÃO TÉCNICA E PADRÕES DE IA (MLOPS)
--------------------------------------------------------------------------------

4.1 Integração de Matemática via Code Interpreter (Advanced Data Analysis)
LLMs tradicionais sofrem com alucinações numéricas. Para mitigar isso, o projeto 
adota o padrão de Code Interpreter:
1. O Core Java (LangChain4j) atua como o orquestrador cognitivo.
2. Quando uma computação complexa ou análise de séries temporais é solicitada, 
   a IA não calcula a resposta; ela gera um script estruturado em Python.
3. O Java despacha o código via HTTP para o sandbox do FastAPI.
4. O FastAPI executa o script nativamente usando NumPy, SciPy e Pandas, retornando 
   um dado estritamente determinístico e auditável.

4.2 Arquitetura de Dados Híbrida e Feature Store
- Banco Transacional (MySQL): Armadurece dados de auditoria tradicionais, perfis 
  de usuários cadastrados, senhas em hash e carteiras através do backend Django.
- Banco Analítico e Temporal (PostgreSQL): Atua como o data lake/Feature Store do 
  projeto. Recebe os logs de conversas e tabelas de séries temporais de transações.
- Engenharia de Transformação (dbt): Consolida dados brutos em visões analíticas 
  de variáveis a cada 24 horas (ex: comprometimento de renda, médias de gastos).

4.3 Ciclo de Vida do Modelo (Padrão Champion vs Challenger)
O pipeline gerenciado por Apache Airflow aciona o retreino mensal do modelo:
- Modelo em produção atual = Champion. Modelo novo = Challenger.
- Critério de Promoção: O Challenger só assume a API de produção se a métrica 
  F1-Score for no mínimo 2% superior ao Champion em dados históricos valizados.
- Rastreabilidade (MLflow): Registra e versiona os artefatos de treinamento.

--------------------------------------------------------------------------------
5. ARQUITETURA GLOBAL DO SISTEMA (VISÃO COMPLETA)
--------------------------------------------------------------------------------

5.1 Fluxograma de Comunicação de Dados (Mermaid)

graph TD
    A[Front-end: HTML / Tailwind / TS] -->|1. Auth & Cadastro| B(Django BFF + MySQL)
    A -->|2. Prompt & Chat Inteligente| C(LangChain4j - Java)
    C -->|3. Salva Logs e Contexto| D[(PostgreSQL - Analytics/Time Series)]
    C -->|4. Tool Calling: Envia Script| E(FastAPI Math Sandbox - Python)
    E -->|5. Executa Código Isolado| F[Python Engine: NumPy / SciPy / Pandas]
    F -->|6. Consulta Features| D
    G[Jupyter Notebook] -.->|Auditoria de Data Drift| D

5.2 Divisão de Componentes da Stack
- Front-end SPA (TypeScript/Tailwind): Interface modular pura, fortemente tipada, 
  isolando lógica de API para permitir migração imediata para React no futuro.
- Django Backend (Python/MySQL): Responsável pelo gerenciamento de dados 
  cadastrais, segurança tradicional e regras de notificação.
- LangChain4j Engine (Java/PostgreSQL): Middleware de alta concorrência que 
  gerencia o histórico de sessões do chat e orquestra os agentes de IA.
- FastAPI Engine (Python/PostgreSQL): API assíncrona voltada a rodar inferências 
  de crédito (<150ms) e servir de sandbox para os scripts da IA.
- Jupyter Notebook: Laboratório de dados operando em background para auditar 
  erros sintáticos gerados pela IA e validar Data Drift.

--------------------------------------------------------------------------------
6. MAPA DE DIRETÓRIOS DO MONOREPO
--------------------------------------------------------------------------------

quantai-fintech-platform/
│
├── docker-compose.yml              # Orquestração local dos bancos de dados
├── .gitignore                      # Proteção de dependências e credenciais
│
├── data-infrastructure/            # Infraestrutura de banco de dados inicial
│   └── init-scripts/
│       ├── 01-init-mysql.sql       # Carga inicial do ecossistema transacional
│       └── 02-init-postgres.sql    # Carga inicial do ecossistema analítico
│
├── math-sandbox-fastapi/           # Engine de MLOps e Sandbox Matemática
│   ├── requirements.txt            # Dependências da stack de dados Python
│   └── app/
│       ├── __init__.py
│       └── main.py                 # Core do servidor assíncrono FastAPI
│
├── frontend-ts/                    # Interface do Usuário (Pronta para React)
│   ├── src/
│   │   ├── types/                  # Contratos de tipos estritos do chat
│   │   ├── services/               # Conectores de API corporativos
│   │   └── app.ts                  # Manipulação limpa do DOM
│   └── index.html
│
└── ai-service-java/                # Core de IA com Framework LangChain4j
    ├── pom.xml
    └── src/main/java/com/quantai/

--------------------------------------------------------------------------------
7. COMPONENTES PROGRAMADOS DA INFRAESTRUTURA E CÓDIGO CORE
--------------------------------------------------------------------------------

7.1 Infraestrutura de Containers (`/docker-compose.yml`)

```yaml
version: '3.8'

services:
  mysql-transactional:
    image: mysql:8.0
    container_name: mysql_fintech_tx
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: root_password_123
      MYSQL_DATABASE: fintech_transacional
      MYSQL_USER: fintech_user
      MYSQL_PASSWORD: fintech_pass_123
    ports:
      - "3306:3306"
    volumes:
      - mysql_tx_data:/var/lib/mysql
      - ./data-infrastructure/init-scripts/01-init-mysql.sql:/docker-entrypoint-initdb.d/01-init-mysql.sql
    networks:
      - fintech-network

  postgres-analytical:
    image: postgres:15
    container_name: postgres_fintech_analytics
    restart: always
    environment:
      POSTGRES_DB: fintech_analytics
      POSTGRES_USER: analytics_user
      POSTGRES_PASSWORD: analytics_pass_123
    ports:
      - "5432:5432"
    volumes:
      - postgres_analytics_data:/var/lib/postgresql/data
      - ./data-infrastructure/init-scripts/02-init-postgres.sql:/docker-entrypoint-initdb.d/02-init-postgres.sql
    networks:
      - fintech-network

networks:
  fintech-network:
    driver: bridge

volumes:
  mysql_tx_data:
  postgres_analytics_data:
