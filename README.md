# Daniel Dias Pereira

![Daniel Dias Pereira](/Image/foto.png?raw=true)
<!-- COMPLETAR: adicione sua foto em Image/foto.png (o guia exige foto na introdução) -->

Meu nome é Daniel Dias Pereira e sou estudante de Análise e Desenvolvimento de Sistemas (ADS) na FATEC São José dos Campos – Professor Jessen Vidal, onde ingressei em 2025. Na Fatec, a metodologia de Aprendizagem por Projetos Integradores (API) me permitiu trabalhar com clientes reais desde o primeiro semestre, e foi nela que passei por todos os papéis do Scrum e por quatro stacks diferentes: Python/Flask, Java/JavaFX, Python/React e Node.js/TypeScript com IA local.
<!-- COMPLETAR: idade, formação anterior ao curso (ex.: curso técnico) e o motivo que o trouxe à Fatec — o guia pede explicitamente esse ponto -->

Profissionalmente, atuo no IACIT, no Núcleo de Automação e Inteligência Artificial, onde minha principal atividade é um projeto de longa duração de previsão meteorológica aeronáutica (TAF – *Terminal Aerodrome Forecast*) com redes neurais. Essa experiência com aprendizado de máquina convive com o que desenvolvo na faculdade, principalmente nos projetos de dados e de IA generativa dos 3º e 4º semestres.

## Contatos

* [GIT](https://github.com/DanielDPereira)
* [LinkedIn](https://www.linkedin.com/in/daniel-dias-pereira-40219425b/)
* [E-mail](mailto:dani.pereira8539@gmail.com)
* [Portfólio pessoal](https://danieldpereira.github.io/)

## Meus Principais Conhecimentos

Gosto de trabalhar na fronteira entre back-end, dados e inteligência artificial, e já levei esse perfil de ponta a ponta em projetos com clientes reais, da modelagem do banco e da API até a interface e a infraestrutura em contêineres. Entre todos os meus conhecimentos, se destacam:

* Python (FastAPI, Flask, Pandas)
* TypeScript e Node.js (Express)
* Java e JavaFX
* SQL (PostgreSQL com pgvector, SQLite e MySQL)
* Docker e Docker Compose
* IA generativa: RAG, busca híbrida, *function calling* com LLMs (Groq e Ollama) e n8n
* Aprendizado de máquina com redes neurais
* ETL e análise de dados com dados públicos
* React
* Git, GitHub e GitHub Actions
* Scrum e refinamento de backlog (atuação como Product Owner)

## Meus Projetos

### Primeiro Semestre (2025-1)

O projeto do primeiro semestre, chamado **DevForge**, teve como cliente interno a própria Fatec. Os requisitos foram apresentados pelo professor Antonio Egydio São Thiago Graça, que assumiu o papel de cliente final.

O problema apresentado consistia em digitalizar dois processos feitos manualmente na instituição: o envio, a verificação e o acompanhamento de atestados médicos dos alunos, e o cadastro e a avaliação 360 de equipes Scrum.

Como solução, minha equipe desenvolveu uma aplicação web em Flask em que o aluno envia e consulta atestados, o funcionário aprova ou recusa cada um, e o administrador cadastra equipes Scrum, conduz avaliações 360 e exporta as notas em Excel e PDF. As telas são responsivas e as áreas administrativas ficam atrás de um acesso por senha.

![Tela de seleção do DevForge](https://github.com/user-attachments/assets/7a5aba8d-b1ca-48b9-8fc1-9628fc6dfe87?raw=true)

<details>
<summary>Detalhes</summary>

* O backlog teve 30 itens divididos em três sprints: atestados (sprint 1), gestão e avaliação de equipes Scrum (sprint 2) e responsividade com exportação de notas (sprint 3).
* Cada funcionalidade foi dividida em itens de front-end e de back-end, com estimativa em minutos.
* Os dados são persistidos em arquivos de texto, e os atestados enviados ficam em uma pasta de *uploads*.

</details>

[GIT](https://github.com/DanielDPereira/API-1)

#### Tecnologias Utilizadas

As seguintes tecnologias foram utilizadas nesse projeto:

* Python - Linguagem do back-end, com a lógica de envio, listagem, busca e mudança de status dos atestados;
* Flask - Framework web que serve as rotas e renderiza os templates das telas;
* Jinja2 (templates HTML) - Telas de envio, espera, gestão de atestados e áreas administrativas;
* HTML e CSS - Estrutura e estilo das telas, incluindo o cabeçalho compartilhado;
* JavaScript - Modal de senha da área administrativa e navegação entre telas;
* Figma - Protótipo das telas;
* Trello - Organização do backlog e das sprints;
* Git e GitHub - Versionamento e trabalho colaborativo.

#### Contribuições Pessoais

Nesse projeto atuei como desenvolvedor. Na rota `/enviar` do Flask, implementei a gravação de cada atestado com um nome único no formato `RA_ddmmaaaaHHMMSS.extensão`, evitando que um arquivo sobrescrevesse outro, e corrigi o formato das datas de afastamento usadas no cálculo da validade. Também configurei a pasta de *uploads* e o arquivo `atestados.txt` para funcionarem tanto na execução direta do `app.py` quanto pelo Flask, e adicionei o `.gitignore` para PDFs. Criei as rotas `/adminatestado` e `/adminscrum`, com seus templates, e o modal de senha que protege as áreas administrativas, feito em JavaScript. No front-end, trabalhei o cabeçalho compartilhado das telas de espera, gestão de atestados e avaliação Scrum, padronizei a data da tela de espera para dd/mm/aaaa e iniciei o popup de cadastro de equipes.

#### Hard Skills

Exercitei as seguintes hard skills durante esse projeto:

* Python - Uso com ajuda;
* Flask - Uso com ajuda;
* HTML e CSS - Uso com autonomia;
* JavaScript - Uso com ajuda;
* Git e GitHub - Uso com ajuda.

#### Soft Skills

Durante esse projeto precisei de persistência e responsabilidade para resolver um problema de caminhos que voltou várias vezes. A pasta de *uploads* era resolvida de forma diferente conforme o aplicativo era iniciado (`python app.py` ou pelo Flask), e o erro fazia o sistema criar outra pasta de atestados. Em vez de contornar o problema em cada máquina, voltei à rota em sucessivas correções entre março e abril, até definir um caminho condicional que funcionasse nos dois modos de execução.

Também precisei de atenção a detalhes na reta final do projeto. Ao revisar o cabeçalho compartilhado, corrigi tags HTML quebradas (`<br>` e `<hr>`) e padronizei o formato de data da tela de espera para dd/mm/aaaa.

### Segundo Semestre (2025-2)

O projeto do segundo semestre teve como empresa parceira a **Youtan**, cujo departamento de Recursos Humanos foi o cliente do projeto, com Fátima Marques Machado como contato.

O problema apresentado era que o RH da Youtan gerenciava os Planos de Desenvolvimento Individual (PDI) dos colaboradores em planilhas avulsas, o que dificultava o controle, a manutenção do histórico e o acompanhamento das metas.

Como solução, minha equipe desenvolveu uma aplicação Java Desktop com banco de dados MySQL para centralizar os PDIs. O RH cadastra usuários e cria PDIs anuais com objetivos, avaliações e documentos de evidência. Os gestores acompanham o progresso dos liderados por meio de um painel de atingimento de metas, e as informações podem ser exportadas para planilha.

![Diagrama de classes do sistema de PDI](/Image/api2.png?raw=true)

<details>
<summary>Detalhes</summary>

* O backlog teve 9 histórias de usuário (US-01 a US-09) distribuídas em três sprints, entre setembro e novembro de 2025.
* O acesso é separado por cargos (RH, gestor de área e gestor geral), e cada perfil enxerga um menu diferente.
* A interface foi construída com FXML e estilizada com CSS próprio para cada tela e modal.
* O projeto mantém DoR e DoD documentados e um manual de usuário no repositório.

</details>

[GIT](https://github.com/DanielDPereira/API-2)

#### Tecnologias Utilizadas

As seguintes tecnologias foram utilizadas nesse projeto:

* Java 21 - Linguagem de toda a aplicação, do modelo de domínio às telas;
* JavaFX e FXML - Telas, modais e controladores da interface desktop;
* MySQL - Banco de dados relacional dos usuários, PDIs, objetivos, avaliações e documentos;
* JDBC com padrão DAO - Acesso ao banco nas classes `PdiDAO`, `ObjetivoDAO` e `UsuarioDAO`;
* Maven - Gerenciamento de dependências e execução do projeto;
* AES-256 (`javax.crypto`) - Criptografia das senhas dos usuários;
* CSS - Estilo das telas e modais;
* Trello, Git e GitHub - Gestão das sprints e versionamento.

#### Contribuições Pessoais

Nesse projeto atuei como desenvolvedor. Na sprint 1, implementei as classes de modelo `PDI`, `Objetivo` e `Documento` (US-3.1), removi a classe `Meta`, unificando o conceito em `Objetivo`, e ajustei o `ObjetivoDAO` para gravar na tabela correta. Também construí a tela de cadastro de PDI, com o controlador FXML e a atualização do `PdiDAO`, de modo que o prazo informado passasse a ser gravado na coluna `data_fechamento`. Na sprint 2, criei o modal de cadastro de objetivos dentro do PDI e vinculei as colunas da tabela de objetivos ao modal de edição de PDI. Ainda na sprint 2, criei a classe `CriptografiaUtil`, que aplica AES-256 em modo CBC, e a integrei aos fluxos de login, cadastro de usuário e edição de perfil. Por fim, atualizei o script SQL para que o usuário padrão do RH já fosse criado com a senha criptografada, e escrevi no README as seções de DoR e DoD e o manual de usuário.

#### Hard Skills

Exercitei as seguintes hard skills durante esse projeto:

* Java - Uso com autonomia;
* JavaFX e FXML - Uso com autonomia;
* MySQL e JDBC (DAO) - Uso com autonomia;
* Criptografia AES com `javax.crypto` - Uso com ajuda;
* Maven - Uso com ajuda;
* Git e GitHub - Uso com autonomia.

#### Soft Skills

Durante esse projeto precisei de senso crítico para tratar a segurança das senhas. O login comparava a senha digitada diretamente com a gravada no banco, em texto puro. Implementei a criptografia AES-256 e, como a chave e o vetor de inicialização ficaram dentro do código, deixei essa fragilidade registrada em um comentário na própria classe `CriptografiaUtil`, indicando que em produção os segredos deveriam sair do código-fonte.

Também precisei de organização e comunicação para deixar o projeto avaliável por quem não participou do desenvolvimento. Reuni no README os links dos documentos de DoR e DoD e acrescentei a seção do manual de usuário nas semanas finais da sprint 3, de forma que o cliente e os avaliadores encontrassem tudo em um só lugar.

### Terceiro Semestre (2026-1)

O projeto do terceiro semestre teve como empresa parceira a **DM**, instituição financeira que atua há mais de 20 anos no mercado de cartões de crédito, com foco na democratização do crédito para populações de menor renda.

O problema apresentado foi como identificar, usando exclusivamente dados públicos do Banco Central do Brasil, os territórios com maior potencial de expansão sustentável de crédito para perfis que costumam ter o crédito negado em bancos maiores.

Como solução, minha equipe desenvolveu o **Mapa de Oportunidade para Crédito Inclusivo**, uma plataforma web com login, dashboard de mapa e gráficos com filtros de período e região, simulação de risco por Monte Carlo e um assistente de IA que responde perguntas em linguagem natural consultando os dados. Os dados vêm de um ETL automatizado das séries estaduais do SGS/BCB.

![Dashboard do Mapa de Oportunidades, com heatmap de inadimplência e simulação Monte Carlo](/Image/api3.png?raw=true)

<details>
<summary>Detalhes</summary>

* O backlog foi dividido em oito histórias do cliente e 19 tarefas técnicas, organizadas em três sprints: fundação e prototipação, desenvolvimento e integração, e IA com simulação e entrega.
* A arquitetura é composta por um front-end em React, um microserviço de dados em FastAPI e um banco SQLite, orquestrados com Docker Compose.
* O repositório inclui manual de instalação, manual do usuário, documentação da API e dicionário de dados.

</details>

[GIT](https://github.com/DanielDPereira/API-3)

#### Tecnologias Utilizadas

As seguintes tecnologias foram utilizadas nesse projeto:

* Python e FastAPI - API de dados, rotas de ETL, rotas de consulta e o endpoint do assistente de IA;
* Pandas e Jupyter Notebook - Prova de conceito da extração e da limpeza dos dados do Banco Central;
* API SGS do Banco Central - Fonte dos dados de crédito e inadimplência;
* SQLite - Banco de dados da aplicação;
* Pydantic - Validação das entradas da API;
* Groq API (LLM com *function calling*) - Agente do assistente de IA que consulta o banco;
* Docker e Docker Compose - Isolamento do ambiente e execução dos serviços;
* React, TypeScript e Tailwind CSS - Telas do assistente, da administração do ETL e do dashboard;
* jsPDF e html2canvas - Exportação dos relatórios do dashboard;
* Git e GitHub - Versionamento e Pull Requests.

#### Contribuições Pessoais

Nesse projeto atuei como Product Owner e, além de conduzir o produto, programei boa parte do back-end de dados. Como PO, criei o repositório com licença, `.gitignore` e `.env.example`, atualizei o backlog, subi o mapeamento das séries do SGS usado pelo time e escrevi a documentação do mapeamento de oportunidades de crédito. Na parte técnica, escrevi o ETL em notebook e depois o transformei em rotinas FastAPI que carregam 162 séries estaduais do SGS, com *retry* e *backoff* exponencial para erros 502, 503 e 504, execução assíncrona em `BackgroundTasks` para evitar *timeout* HTTP e janela dos últimos 10 anos. Também criei os scripts do banco SQLite, as rotas GET que alimentam o front-end, o CORS, a validação de entradas com Pydantic, o tratamento global de exceções que oculta o *stack trace*, a gestão de segredos por `.env` e uma suíte de testes de segurança com casos de SQL injection. Dockerizei os serviços com *hot reload* e criei a rota de exclusão do banco. No assistente de IA, implementei o agente Groq com *function calling* sobre três ferramentas (`get_ufs`, `get_series` e `get_history`), um laço para chamadas sequenciais de ferramentas e o rodízio entre até cinco chaves de API. No front-end, fiz a página do assistente, a tela de administração do ETL com log em terminal e a exportação de relatórios do dashboard em PDF.

#### Hard Skills

Exercitei as seguintes hard skills durante esse projeto:

* Python e FastAPI - Uso com autonomia;
* ETL com Pandas - Uso com autonomia;
* SQLite e SQL - Uso com autonomia;
* Docker e Docker Compose - Uso com autonomia;
* LLM com *function calling* (Groq) - Uso com autonomia;
* Segurança de APIs (Pydantic, CORS, segredos em `.env`) - Uso com autonomia;
* React e TypeScript - Uso com ajuda;
* Papel de Product Owner e backlog - Uso com autonomia.

#### Soft Skills

Durante esse projeto precisei de organização como Product Owner. O backlog técnico foi escrito com a área e a dependência explícita de cada tarefa (por exemplo, o ETL só começava depois da modelagem do banco e da criação do banco físico), e eu o mantive atualizado ao longo das sprints, de modo que o time soubesse o que cada entrega destravava.

Também precisei de colaboração para integrar o trabalho de colegas. Na fase de prova de conceito, o notebook de análise de crédito de Minas Gerais, feito por Gustavo Monteiro, precisou ser corrigido e reorganizado (TSK-3). Assumi essa revisão, preservando a análise dele, para que o notebook ficasse consistente com o restante da PoC.

Por fim, precisei de resolução de problemas com o assistente de IA. O plano gratuito do Groq limita as requisições, então implementei um rodízio automático entre até cinco chaves de API, que passa para a próxima quando a atual falha ou atinge o limite, e o endpoint só devolve erro quando todas falham.

### Quarto Semestre (2026-2)

O projeto do quarto semestre teve como empresa parceira a **PRO4TECH – Digital Tech Transformation**, uma fábrica de software que opera em Scrum, com squads e esteira de DevOps.

O problema apresentado era que cada Product Owner documentava as funcionalidades de um jeito, o conhecimento ficava disperso em documentos e conversas, as soluções já construídas eram pouco reaproveitadas e novos integrantes demoravam a se contextualizar em sistemas legados.

Como solução, minha equipe desenvolveu o **Sinapse**, uma plataforma web que estrutura o backlog no padrão da PRO4TECH, valida a qualidade dos requisitos e forma uma base de conhecimento consultável. Um copiloto de IA assistivo sugere melhorias sem gravar nada sozinho, e um chat responde sobre o acervo com citação de fontes. Tudo roda localmente, com modelos do Ollama.

![Fluxo principal do Sinapse: Projeto, Backlog, PBI e qualidade do requisito](/Image/api4.gif?raw=true)

<details>
<summary>Detalhes</summary>

* O backlog entregue tem 6 épicos, 18 features e 66 PBIs, em três sprints concluídas.
* A arquitetura reúne um front-end em React, um back-end em Express com TypeScript, um serviço de IA em FastAPI e PostgreSQL com pgvector, em contêineres Docker.
* A busca é híbrida, combinando similaridade semântica e texto exato em português, e o chat recusa responder quando não há evidência nas fontes.
* A equipe registrou a validação dos requisitos não funcionais e a regressão final em documentos de QA no repositório.

</details>

[GIT](https://github.com/DanielDPereira/API-4)

#### Tecnologias Utilizadas

As seguintes tecnologias foram utilizadas nesse projeto:

* TypeScript e Node.js (Express) - API do back-end, com módulos de projetos, PBIs, qualidade, auditoria, documentos e chat;
* PostgreSQL e pgvector - Banco de dados relacional e busca vetorial dos documentos e relatórios;
* Docker e Docker Compose - Orquestração do banco, back-end, front-end, serviço de IA, n8n e Ollama;
* Nginx - Servidor do front-end em produção;
* GitHub Actions - Validação automática de build e *typecheck* dos três serviços;
* n8n - Pipeline inicial de ingestão de documentos para o RAG, acionado por *webhook*;
* Ollama (bge-m3 e qwen2.5) - Embeddings e geração de texto com modelos locais;
* Multer - Recebimento de documentos em `multipart/form-data`;
* Swagger/OpenAPI - Documentação da API;
* Testes automatizados em TypeScript (`npm test`) - Testes unitários e de integração do back-end, como os de autorização, qualidade e chat;
* React e Vite - Telas do sistema, como o indicador de completude e o fundo animado do login;
* Server-Sent Events (SSE) - Streaming das respostas do chat.

#### Contribuições Pessoais

Nesse projeto atuei como Product Owner e, além de conduzir o produto, programei partes centrais da infraestrutura, do back-end e do chat. Como PO, trouxe para o repositório o Guia de Especificação de Itens de Trabalho fornecido pelo cliente, que serviu de base para estruturar o backlog. Na sprint 1, montei a infraestrutura: o Docker Compose com Postgres, n8n e Ollama, os Dockerfiles do back-end, do front-end e do serviço de IA, o workflow do GitHub Actions e o esquema inicial do banco com migrações para PostgreSQL e pgvector. No back-end, implementei o CRUD de projetos com unicidade do nome entre projetos ativos, o serviço de auditoria transacional, os *middlewares* `requireAuth` e `requireRole` com respostas 401 e 403 padronizadas e testes de integração, a documentação OpenAPI desses endpoints e o motor de validação de qualidade dos PBIs, com indicador de completude no front-end e regra de justificativa com histórico de auditoria. Na sprint 2, construí o pipeline inicial de RAG em n8n, o upload de documentos com Multer e armazenamento compartilhado entre os contêineres, e o *worker* de indexação vetorial dos relatórios de análise de repositório, incluído na busca híbrida (S2-23). Na sprint 3, trabalhei no chat: evento de tempo e `diagnostic_id` no SSE, validação das entradas antes do envio dos *headers*, testes de cancelamento durante a geração e o *endpoint* `getConversation` para retomar o histórico privado com mensagens, fontes e escopo. Por fim, criei o fundo animado em canvas 3D da tela de login e reorganizei a documentação final do repositório, com README completo e índices para a documentação, o QA e os testes E2E.

#### Hard Skills

Exercitei as seguintes hard skills durante esse projeto:

* TypeScript e Node.js (Express) - Uso com autonomia;
* PostgreSQL e pgvector - Uso com autonomia;
* Docker e Docker Compose - Uso com autonomia;
* RAG com Ollama (embeddings e busca híbrida) - Uso com autonomia;
* Server-Sent Events - Uso com autonomia;
* Testes automatizados em TypeScript - Uso com autonomia;
* React e Vite - Uso com autonomia;
* n8n - Uso com ajuda;
* GitHub Actions - Uso com ajuda;
* Papel de Product Owner e especificação de PBIs - Uso com autonomia.

#### Soft Skills

Durante esse projeto precisei de organização e planejamento como Product Owner. Logo no início, incluí no repositório o guia de especificação do cliente e usei a hierarquia dele (épico, feature, PBI e critérios de aceitação) para estruturar o backlog de 66 PBIs. As três sprints foram concluídas, cobrindo os 66 PBIs do backlog.

Também precisei de comunicação técnica na reta final. Em 26/11/2026, escrevi uma versão completa do README e criei índices para a documentação geral, para o QA e para os testes E2E, para que um avaliador, ou um novo integrante, entendesse o sistema e o executasse sem depender de explicação de quem o construiu.

Por fim, precisei de rigor com qualidade no chat. No *endpoint* de streaming, a validação das entradas acontecia depois do envio dos *headers* do SSE, o que impede devolver um erro HTTP adequado. Movi a validação para antes do início do *stream* e escrevi testes para o contrato de autenticação e de tempo e para o cancelamento durante a geração da resposta, de modo que esse comportamento ficasse protegido contra regressões.
