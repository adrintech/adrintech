# Adrielly Araújo

Residente em Inteligência Artificial no **Instituto Eldorado** e bolsista da trilha de IA e Análise de Dados do **Geração Caldeira 2026**, em Porto Alegre (RS). Vim do Jornalismo (UFPA) e estudo Sistemas de Informação na Unisinos.

Em 2026 passei a maior parte do tempo com dados reais e incompletos, APIs em Python e projetos em equipe que precisavam funcionar de verdade, com usuário, teste e prazo. Me interessa tecnologia aplicada a problemas ambientais e sociais, feita com dados abertos e software livre.

## Projetos de 2026

### Reevo · Environmental Regeneration Platform
*Projeto em equipe (6 pessoas) · repositório privado*

Depois de uma queimada, a vegetação volta sozinha? O usuário escolhe um município e um período, vê as cicatrizes de fogo no mapa e recebe um relatório para cada área queimada: clima antes do incêndio, fauna e flora (com espécies ameaçadas), severidade do fogo, uma estimativa de machine learning sobre a volta da cobertura verde em até seis meses e uma recomendação de restauração.

O piloto cobre São Francisco de Paula (RS), com as queimadas de 2022 e 2023: 2.333 áreas queimadas e cerca de 156 mil pixels de 30 m. Os dados de clima e biodiversidade abrangem cinco municípios dos Campos de Cima da Serra. O modelo, um gradient boosting sobre variáveis de satélite, foi validado deixando um ano inteiro de fora e por blocos espaciais, nunca com divisão aleatória. Nos anos não vistos ele chegou a ROC AUC de 0,717, acima da regra simples de severidade × uso do solo nos quatro anos testados.

Três princípios guiaram o projeto: o relatório sempre sai, nem que seja parcial; todo valor informa a fonte; e ausência de dado nunca vira zero.

**Minha parte:** dados (base climática ERA5 e INMET), integração do modelo, montagem do relatório e o app para Mac, que funciona offline com o modelo em Core ML.

`Python` `Pandas` `scikit-learn` `Google Earth Engine` `PostgreSQL/PostGIS` `FastAPI` `Docker` `Core ML` `GitHub Actions`

### PorAI: seu rolê por aí, montado por IA
*Desafio final do Geração Caldeira · Equipe WANG's · [repositório](https://github.com/Gbrunoo7/Desafio_Final_GC26) · [app web](https://gbrunoo7.github.io/Desafio_Final_GC26/)*

Aplicativo que monta roteiros de lazer em Porto Alegre a partir de um pedido por voz ou texto, como "quero conhecer um museu e depois tomar um café". A API aplica filtros rígidos de acessibilidade, orçamento, clima, horário e lugares rejeitados *antes* de a IA (Google Gemini) escolher e ordenar até cinco paradas, justificando cada uma. Se a IA falhar, o roteiro é montado por regras. A base tem cerca de 1.900 lugares do OpenStreetMap e do Mapa da Cultura, atualizada todos os dias por um pipeline no GitHub Actions.

`Python` `FastAPI` `Pydantic` `Pandas` `Supabase` `Google Gemini` `Flutter` `GitHub Actions` `Render`

### Fruki Engine: recomendações e notificações
*[api-notificacoes-sistema](https://github.com/adrintech/api-notificacoes-sistema)*

Backend que sugere o mix de produtos para estabelecimentos parceiros da Fruki, para envio pelo WhatsApp (Pede Fruki) e pelo app do vendedor. Um motor de pontuação baseado em regras cruza o segmento do cliente (supermercado, posto, atacado, restaurante) com fatores externos em tempo real: a temperatura em Porto Alegre, pela Open-Meteo, e os feriados nacionais, pela Nager.Date. Acima de 24 °C, por exemplo, águas e refrigerantes ganham peso. Tem um painel web para auditar os estabelecimentos sorteados e os scores calculados.

`Python` `Django REST Framework` `Supabase (PostgreSQL)` `APIs REST`

### Contrato Justo
*Residência em Python e Django · IFRS Campus Porto Alegre*

Plataforma que analisa documentos bancários (contratos, cartão, cheque especial, INSS) e ajuda a pessoa a preparar uma reclamação ao banco. Atuo no sistema como residente desde abril.

### Análise de churn em telecomunicações
*Projeto em grupo · [eda_telco_customer](https://github.com/weszxl/eda_telco_customer)*

Análise exploratória de uma base de 7.043 clientes de uma operadora para entender o que leva ao cancelamento. O trabalho começou pelo entendimento do negócio: problema, stakeholders, perguntas e critérios de sucesso. Depois veio a análise dos perfis, serviços e formas de pagamento associados ao churn.

`Python` `Pandas` `Jupyter`

### Exercícios do Geração Caldeira
*[GC_IA_Dados_2026](https://github.com/adrintech/GC_IA_Dados_2026)*

Atividades da trilha de IA e Dados, como APIs com FastAPI e o Zombie API Lab, um laboratório de 16 missões de requisições HTTP e Swagger.

## O que aprendi este ano

- **Dado faltando é informação.** Marcar uma ausência como "não informado" ou "indisponível" é mais honesto, e mais útil, do que preencher com zero ou com um valor inventado.
- **Validar modelo com dados geoespaciais e temporais.** Uma divisão aleatória pode vazar informação entre treino e teste. Por isso deixamos anos inteiros e blocos espaciais de fora.
- **A IA não deve decidir o que regra resolve.** No PorAI, os filtros rodam antes do modelo e a resposta dele é validada. Se ele falhar, existe um plano B.
- **Contratos de dados e de API.** Combinar o formato antes é o que deixa várias pessoas trabalharem em paralelo sem quebrar o trabalho umas das outras.
- **Testes e automação.** Fiz CI com GitHub Actions, testes com pytest e pipelines que rodam sozinhos.
- **Trabalhar em equipe com Git.** Usei branches, pull requests, forks e divisão de responsabilidades em projetos de cinco e seis pessoas.

## Tecnologias que usei em 2026

**Linguagens:** Python, SQL
**Dados e ML:** Pandas, Jupyter, scikit-learn, Google Earth Engine, ERA5, MapBiomas, GBIF
**Backend:** FastAPI, Django REST Framework, Pydantic
**Bancos:** PostgreSQL/PostGIS, Supabase
**Infra e ferramentas:** Git e GitHub, GitHub Actions, Docker, uv, Render

## Antes da tecnologia

Fui repórter no Jornal do Comércio e na UFPA, produtora na TV Cultura do Pará, bolsista PIBIC e bolsista no Instituto Intercidadania, onde trabalhei em plataformas do Programa Cultura Viva, do Ministério da Cultura. Por quase dois anos fui diretora de comunicação dos Engenheiros Sem Fronteiras, Núcleo Porto Alegre, e ajudei a mobilizar a resposta às enchentes de 2024 no RS. Pesquisa, escrita e organização de informação continuam sendo a base de como eu trabalho com dados.

## Contato

[LinkedIn](https://www.linkedin.com/in/adrielly-ara%C3%BAjo-444106207) · adriellyaraujoxs@gmail.com

Português (nativo) · Inglês (avançado) · Espanhol (intermediário)
