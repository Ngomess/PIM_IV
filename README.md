# 🎓 TechAcademy

> Plataforma de avaliação e apoio à aprendizagem para estudantes de tecnologia, com simulados, acompanhamento de desempenho e fórum de dúvidas.

Projeto Integrado Multidisciplinar **PIM IV**, desenvolvido no curso superior de **Tecnologia em Análise e Desenvolvimento de Sistemas** da **UNIP (Universidade Paulista)**, campus São José dos Campos – SP (2026).

---

## 📑 Sumário

- [Sobre o projeto](#-sobre-o-projeto)
- [Funcionalidades](#-funcionalidades)
- [Perfis de usuário](#-perfis-de-usuário)
- [Tecnologias](#-tecnologias)
- [Arquitetura](#-arquitetura)
- [Banco de dados](#-banco-de-dados)
- [Endpoints da API](#-endpoints-da-api)
- [Segurança](#-segurança)
- [Acessibilidade (VLibras)](#-acessibilidade-vlibras)
- [Como executar](#-como-executar)
- [Gerenciamento ágil](#-gerenciamento-ágil)
- [Equipe](#-equipe)
- [Referências](#-referências)

---

## 📌 Sobre o projeto

A **TechAcademy** é uma plataforma educacional que reúne, em um único ambiente, os recursos de que o estudante precisa para organizar os estudos e se preparar para avaliações: cursos, simulados organizados por matéria e nível de dificuldade, consulta de resultados, métricas de desempenho e um fórum para esclarecer dúvidas com professores.

O público-alvo são estudantes de tecnologia do ensino superior (18 a 30 anos), incluindo estudantes de baixa renda que buscam preparação para concursos na área de T.I.

O sistema é composto por **três aplicações** (Web, Mobile e Desktop) integradas por uma **API REST** central e um banco de dados **SQL Server**.

### Objetivos

- Permitir que estudantes realizem simulados e acompanhem seus resultados.
- Oferecer um fórum de interação entre estudantes e professores.
- Aplicar engenharia de software, programação orientada a objetos e metodologias ágeis.
- Adotar recursos de acessibilidade (integração com Libras) e segurança da informação.

---

## ✨ Funcionalidades

- 👤 Cadastro e autenticação de usuários (e-mail e senha, com confirmação de código por e-mail)
- 🔑 Recuperação e redefinição de senha por código de confirmação
- 📚 Consulta de cursos e matrícula
- 📝 Simulados por matéria e nível de dificuldade (Básico, Intermediário e Avançado)
- 📊 Histórico de resultados, nota e percentual de acertos
- 📈 Métricas individuais (estudante) e painel de indicadores (coordenador)
- 💬 Fórum de dúvidas com perguntas, respostas e marcação de solução
- 🧑‍🏫 Banco de questões mantido por professores
- 🛠️ Gerenciamento de usuários (cadastro, edição, ativação e desativação) pelo administrador
- 🤟 Tradução de textos para Libras (VLibras) no aplicativo mobile
- 🌗 Tema visual no aplicativo mobile

---

## 👥 Perfis de usuário

| Perfil | Responsabilidades |
|---|---|
| **Administrador** | Cadastra, edita, ativa e desativa usuários (inclusive professores e coordenadores) |
| **Coordenador** | Acompanha métricas acadêmicas e o desempenho dos estudantes |
| **Professor** | Cria e mantém questões e esclarece dúvidas no fórum |
| **Estudante** | Acessa cursos, realiza simulados, consulta resultados e participa do fórum |

---

## 🛠️ Tecnologias

| Camada | Tecnologias |
|---|---|
| **API (back-end)** | C#, .NET 10, ASP.NET Core Web API, Entity Framework Core |
| **Banco de dados** | Microsoft SQL Server |
| **Web** | HTML, CSS e JavaScript |
| **Mobile** | React Native, Expo, Expo Router, JavaScript/TypeScript, Expo SecureStore, React Native WebView |
| **Desktop** | C#, Windows Forms (WinForms) |
| **Autenticação** | JWT (JSON Web Token), esquema Bearer |
| **Documentação da API** | Swagger / OpenAPI |
| **E-mail (desenvolvimento)** | SMTP com Mailpit |
| **Acessibilidade** | VLibras |
| **Versionamento** | Git |

---

## 🏗️ Arquitetura

A solução adota o modelo **cliente-servidor em camadas**. Todas as aplicações consomem uma API REST centralizada, que concentra as regras de negócio, as validações e a persistência.

```
┌──────────┐  ┌──────────┐  ┌──────────────┐
│   Web    │  │  Mobile  │  │   Desktop    │
│ (HTML/JS)│  │ (RN/Expo)│  │ (WinForms)   │
└────┬─────┘  └────┬─────┘  └──────┬───────┘
     └─────────────┼───────────────┘
                   │  HTTP / JSON (JWT Bearer)
          ┌────────▼─────────┐
          │ ASP.NET Core API │──► Serviços de integração (SMTP/Mailpit, VLibras)
          │ Controllers·DTOs │
          │ Models·Auth      │
          └────────┬─────────┘
                   │  Entity Framework Core
          ┌────────▼─────────┐
          │   SQL Server     │
          └──────────────────┘
```

### API

- **Controllers**: recebem e processam as requisições HTTP
- **Models**: representam as entidades
- **DTOs**: definem os dados recebidos e enviados
- **Services**: serviços auxiliares (e-mail e VLibras)
- **TechAcademyContext**: `DbContext` que mapeia as entidades para o SQL Server

### Desktop (administrador)

Aplicação administrativa em WinForms, organizada em camadas:

- `Forms/`: formulários (`Form1`, `FrmPrincipal`, `FrmCadastrarUsuario`, `FrmGerenciarUsuarios`)
- `Services/`: comunicação HTTP e autenticação JWT (`ApiService`)
- `DTOs/`: modelos de transporte (`LoginRespostaDto`, `UsuarioLoginDto`)

> A decisão arquitetural principal foi **não conectar o WinForms diretamente ao SQL Server**: toda a segurança e a persistência passam pela API.

### Mobile

Estrutura de diretórios em `src/`:

- `src/app`: telas e rotas (Expo Router): autenticação, recuperação de acesso, cursos, simulados, fórum, perfil e configurações
- `src/components`: componentes reutilizáveis (ex.: `TextoLibras`)
- `src/contexts`: estados compartilhados (ex.: tema e `LibrasContext`)
- `src/services`: chamadas à API (`authService`, `cursosService`, `matriculasService`, `simuladosService`, `resultadosService`, `forumService`)

O aplicativo localiza a API automaticamente na rede local via **mDNS** (módulo nativo Android), sem depender de IP fixo.

---

## 🗄️ Banco de dados

Modelo relacional em **SQL Server**, com nove entidades:

`Usuario` · `Curso` · `MatriculaCurso` · `Questoes` · `Alternativas` · `Simulado` · `Resultado_Simulado` · `PerguntaForum` · `RespostaForum`

### Principais relacionamentos (1:N)

- Questões → Alternativas
- Usuário → Resultados de simulado
- Simulado → Resultados de simulado
- Usuário → Matrículas
- Curso → Matrículas
- Usuário → Perguntas do fórum
- Curso → Perguntas do fórum
- Pergunta → Respostas
- Usuário → Respostas

### Tipos de dados e restrições

- `INT`, `NVARCHAR`, `CHAR(1)` (letra da alternativa), `BIT` (alternativa correta), `DECIMAL(4,2)` (nota)
- Nota entre **0 e 10**
- Percentual de acerto entre **0 e 100**
- Nível de dificuldade com valores **1, 2 ou 3**

Exemplo de criação de tabela:

```sql
CREATE TABLE questoes (
    ID INT IDENTITY(1,1) PRIMARY KEY,
    Numero_questao INT,
    Enunciado NVARCHAR(MAX),
    Materia NVARCHAR(100),
    Alternativa_certa CHAR(1),
    Nivel INT NOT NULL
);

ALTER TABLE Resultado_Simulado
ADD CONSTRAINT CK_Resultado_Nota
CHECK (Nota BETWEEN 0 AND 10);
```

---

## 🔌 Endpoints da API

Documentação interativa disponível pelo **Swagger** (ambiente de desenvolvimento). Endpoints protegidos exigem o header `Authorization: Bearer <token>`.

| Módulo | Método e rota | Descrição |
|---|---|---|
| **Auth** | `POST /api/Auth/login` | Login e geração do token JWT |
| **Auth** | cadastro, confirmação de código, recuperação e redefinição de senha | Fluxo de conta do estudante |
| **Usuarios** | `GET` / `POST /api/Usuarios` | Listar e cadastrar usuários (perfil Administrador) |
| **Cursos** | `GET /api/Cursos` | Listar cursos |
| **Questoes** | `GET` / `POST /api/Questoes`, `PUT /api/Questoes/{id}` | Banco de questões (Professor) |
| **Simulados** | `GET /api/Simulados`, `GET /api/Simulados/{id}` | Listar e consultar simulados |
| **Simulados** | `POST /api/Simulados/{id}/finalizar` | Finalizar tentativa e registrar resultado |
| **Resultados** | `GET /api/Resultados/meu-historico` | Histórico individual do estudante |
| **Fórum** | `GET` / `POST /api/Forum/perguntas` | Listar e publicar perguntas |
| **Fórum** | `GET` / `POST /api/Forum/perguntas/{idPergunta}/respostas` | Listar e publicar respostas |
| **Fórum** | `PUT /api/Forum/perguntas/{idPergunta}`, `PUT /api/Forum/respostas/{idResposta}` | Editar pergunta ou resposta |
| **Fórum** | `PATCH .../inativar`, `PATCH /api/Forum/respostas/{idResposta}/solucao` | Inativar conteúdo e marcar solução |
| **Métricas** | `GET /api/Metricas/pessoais` | Indicadores individuais do estudante |
| **Métricas (Coordenador)** | `GET /api/Metricas/gerais`, `/por-materia`, `/por-nivel`, `/evolucao`, `/engajamento`, `/estudantes` | Indicadores do coordenador |
| **Libras** | `POST /api/Libras/traduzir` | Tradução de texto para glosa (VLibras) |

---

## 🔐 Segurança

- Autenticação por **JWT** (validação de assinatura, emissor, público e validade)
- **Controle de acesso por perfil** (Estudante, Professor, Coordenador e Administrador)
- Senhas armazenadas com **hash** (`PasswordHasher`)
- DTOs e validações nos controllers para limitar os dados aceitos
- Exclusão lógica (registros ativados/desativados)
- Token do mobile guardado no **Expo SecureStore** e removido a cada nova execução do app
- Em produção: usar **HTTPS** e mecanismos seguros para chaves e credenciais (nunca versionar segredos)

> ⚠️ No ambiente local o redirecionamento HTTPS fica desativado para permitir testes por HTTP.

---

## 🤟 Acessibilidade (VLibras)

O aplicativo mobile integra o **VLibras** para traduzir textos selecionados da interface para a Língua Brasileira de Sinais:

- O componente `TextoLibras` envolve os textos e aciona a tradução com **pressão prolongada**
- O `LibrasContext` controla o estado do intérprete (texto, resultado, processamento e erros)
- O intérprete é exibido em uma `WebView`, aberto por um botão flutuante
- A tradução depende da disponibilidade do serviço externo VLibras

---

## 🚀 Como executar

### Pré-requisitos

- [.NET SDK 10](https://dotnet.microsoft.com/download)
- Microsoft SQL Server (ex.: SQL Server Express)
- Node.js e npm (para o aplicativo mobile)
- Visual Studio ou VS Code
- [Mailpit](https://github.com/axllent/mailpit) (opcional, para testar o envio de e-mails)
- Dispositivo ou emulador Android com o app **Expo** / build de desenvolvimento

### 1. Clonar o repositório

```bash
git clone <URL-DO-REPOSITORIO>
cd <NOME-DA-PASTA>
```

### 2. Banco de dados

1. Crie o banco no SQL Server.
2. Execute os scripts SQL de criação das tabelas e restrições.
3. Configure a connection string `DefaultConnection` no `appsettings.Development.json` da API.

### 3. API

Configure em `appsettings.Development.json` a connection string, as opções de JWT (chave, emissor e público), o SMTP e o VLibras (`VlibrasOptions`). Não suba chaves ou credenciais reais para o repositório.

```bash
cd TechAcademy.API
dotnet restore
dotnet run
```

A API fica disponível na porta **5108** (`http://localhost:5108`), com o Swagger para consulta e testes.

### 4. Desktop (administrador)

Abra a solução `TechAcademy.Desktop` no Visual Studio e execute o projeto. O `ApiService` aponta para `http://localhost:5108/api`.

### 5. Mobile

```bash
cd TA
npm install
npx expo start
```

O aplicativo localiza a API via mDNS (serviço *TechAcademy API*, porta 5108). Para isso, o **celular e o computador servidor devem estar na mesma rede** e a descoberta de serviços deve estar disponível.

### 6. Web

Abra o front-end web (HTML/CSS/JS) apontando para a URL da API.

> 📝 Ajuste os nomes de pastas e comandos conforme a estrutura real do seu repositório.

---

## 📅 Gerenciamento ágil

O desenvolvimento foi organizado com **Product Backlog**, **Sprint Backlog** e quadro **Kanban** (To Do, In Progress, Done), em quatro sprints.
[(https://trello.com/b/Yentb5kl/pim-iii)]

### Requisitos funcionais

| Código | Requisito |
|---|---|
| RF01 | Cadastro de usuários |
| RF02 | Matrícula do estudante nas matérias |
| RF03 | Acesso às matérias matriculadas |
| RF04 | Consulta de notas dos simulados |
| RF05 | Fórum de dúvidas |
| RF06 | Métricas de desempenho |
| RF07 | Checklist de simulados realizados |
| RF08 | Gerenciamento de usuários |
| RF09 | Criação de questões no simulado |

### Requisitos não funcionais

| Código | Requisito |
|---|---|
| RNF01 | Segurança |
| RNF02 | Usabilidade |
| RNF03 | Compatibilidade |
| RNF04 | Responsividade |

### Sprints

| Sprint | Foco | Entrega |
|---|---|---|
| 1 | Cadastro, perfis e matrícula | Base e acesso |
| 2 | Simulados, notas e checklist | Módulo de estudo |
| 3 | Fórum e dashboard | Interação e métricas |
| 4 | Gerenciamento de usuários, criação de questões, testes e correções | Sistema final |

---

## 👨‍💻 Equipe

| Nome | Turma |
|---|---|
| Camille Vitória dos Reis Silva | DS4P48 |
| Fernanda Leticia do Prado Andrade | DS4Q48 |
| Maria Eduarda de Lima | DS4Q48 |
| Nicole Aparecida Gomes | DS4P48 |
| Nickolas Roberto Pereira Goulart Barreto | DS4P48 |

---

## 📚 Referências

- DATE, C. J. *Introdução a sistemas de bancos de dados*. 8. ed. Rio de Janeiro: Elsevier, 2004.
- PRESSMAN, Roger S.; MAXIM, Bruce R. *Engenharia de software: uma abordagem profissional*. 9. ed. Porto Alegre: AMGH, 2021.
- SMITH, Steve. *Architect Modern Web Applications with ASP.NET Core and Azure*. Redmond: Microsoft Corporation, 2023. Disponível em: https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/

---

<p align="center">Projeto acadêmico desenvolvido para fins educacionais · UNIP · São José dos Campos – SP · 2026</p>
