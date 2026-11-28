# SISC Saúde

### Sistema Integrado de Saúde

Uma plataforma web para aproximar pacientes e unidades de saúde, organizar atendimentos e tornar mais fácil acompanhar informações importantes da jornada de cuidado.

<p align="center">
  <a href="https://sisc-saude.vercel.app/">
    <strong>Acessar a demonstração do SISC Saúde</strong>
  </a>
</p>

> **Sobre o projeto:** o SISC Saúde é um projeto pessoal, desenvolvido com a intenção de explorar como a tecnologia pode ajudar a enfrentar um problema importante: o acesso à saúde pública e a fragmentação das informações de atendimento. É um protótipo em evolução, não um sistema oficial do SUS nem um serviço de emergência.

---

## Índice

- [Objetivo e motivação](#objetivo-e-motivação)
- [Visão do sistema](#visão-do-sistema)
- [O que o projeto já apresenta](#o-que-o-projeto-já-apresenta)
- [Imagens de demonstração](#imagens-de-demonstração)
- [Tecnologias](#tecnologias)
- [Arquitetura](#arquitetura)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Modelo de dados](#modelo-de-dados)
- [Executar localmente](#executar-localmente)
- [Rotas da API](#rotas-da-api)
- [Segurança, privacidade e limitações](#segurança-privacidade-e-limitações)
- [Próximos passos](#próximos-passos)

## Objetivo e motivação

O SISC Saúde nasceu como um projeto pessoal com uma ideia central: facilitar o acesso a serviços e informações de saúde em uma experiência digital única.

Na visão do projeto, o paciente pode criar uma conta e acompanhar sua trajetória de saúde — consultas, atendimentos, exames, vacinas, medicamentos, receitas, atestados e internações — sem depender de registros espalhados por diferentes unidades. Ao mesmo tempo, profissionais e instituições podem registrar e consultar as informações necessárias para dar continuidade ao cuidado.

O objetivo é demonstrar como uma plataforma integrada poderia:

- aproximar pacientes, profissionais e unidades de saúde;
- simplificar solicitações, agendamentos e acompanhamento de serviços;
- manter um histórico de saúde mais organizado e acessível ao paciente;
- apoiar a coordenação entre UBS, UPA, hospitais, laboratórios e farmácias;
- facilitar a consulta pública de campanhas e da disponibilidade de medicamentos.

## Visão do sistema

O fluxo imaginado para a plataforma é colaborativo:

1. **Paciente:** cria seu cadastro e acompanha consultas, resultados, vacinas, prescrições e demais registros associados ao seu histórico.
2. **Unidade de saúde:** recebe solicitações de atendimento, organiza a agenda e encaminha os pedidos aos profissionais responsáveis.
3. **Profissional de saúde:** registra a consulta e sua evolução; quando necessário, solicita exames, prescreve medicamentos, emite documentos ou agenda um retorno.
4. **Laboratório:** recebe solicitações, organiza o atendimento e disponibiliza os resultados para consulta.
5. **Farmácia:** consulta prescrições e registra a dispensação de medicamentos.
6. **Hospital ou outra unidade:** recebe encaminhamentos e dá continuidade ao atendimento, registrando as etapas correspondentes.
7. **Paciente:** consulta os registros disponíveis e, conforme os recursos implementados, pode gerar documentos em PDF.

Esse fluxo é a **visão do produto**. Nem toda integração descrita representa uma integração operacional com instituições externas: o sistema não está conectado aos serviços oficiais do SUS, a laboratórios externos ou a redes farmacêuticas.

## O que o projeto já apresenta

O repositório contém uma aplicação web com áreas distintas por perfil. Os recursos abaixo são identificáveis no código e podem variar conforme a configuração local, os dados cadastrados e o ambiente da demonstração.

### Acesso público e pacientes

- Página inicial, cadastro e login de pacientes.
- Consulta pública ao catálogo de medicamentos cadastrados, com pesquisa e indicação de disponibilidade.
- Consulta e inscrição em campanhas de saúde publicadas.
- Área do paciente com consultas, notificações, vacinas, exames, medicamentos, receitas e atestados, histórico médico e hospitalar, além de informações sobre internações.
- Acompanhamento e confirmação de alguns agendamentos e solicitações.
- Geração de documentos em PDF, incluindo receitas, atestados, histórico e registros de vacinação.

### Profissionais e unidades

- Painéis separados para administração, UBS, funcionário/profissional, UPA, hospital, laboratório e farmácia.
- Cadastro e gestão administrativa de unidades e usuários.
- UBS: gestão de pacientes, funcionários, consultas, campanhas, medicamentos e relatórios.
- UPA: triagem, atendimento, registro de medicações e vacinas, solicitação de exames e encaminhamento hospitalar.
- Profissionais: acesso a pacientes e registros clínicos, criação de receitas e atestados, solicitação de exames e internações e agendamento de retornos.
- Hospital: análise de solicitações de internação, registro e acompanhamento de internações, medicações, exames e alta hospitalar.
- Laboratório: consulta e agendamento de solicitações de exame e envio de resultados em PDF.
- Farmácia: consulta de receitas e registro/acompanhamento de dispensações.
- Notificações internas para o paciente e recursos de redefinição de senha por e-mail quando o SMTP está configurado.

### Assinatura de documentos: importante

O projeto possui um fluxo para registrar dados de assinatura em receitas e atestados e gerar documentos PDF com essas informações. Na implementação atual, isso representa um **registro eletrônico dentro da aplicação**. Não é, por si só, uma assinatura digital qualificada, um certificado ICP-Brasil ou uma validação jurídica da receita. A validade legal e a integração com serviços oficiais exigiriam mecanismos, certificações e validações adicionais.

## Imagens de demonstração

As capturas abaixo mostram telas da aplicação e servem para ilustrar a interface. Os dados e indicadores visíveis podem ser demonstrativos; não representam estatísticas oficiais ou dados de produção.

<p align="center">
  <img src="src/imagens/1013.png" alt="Página inicial pública do SISC Saúde" width="800" />
</p>
<p align="center"><em>Página inicial e acesso às áreas públicas.</em></p>

| Cadastro de paciente | Consulta de medicamentos |
|---|---|
| <img src="src/imagens/1010.png" alt="Formulário de cadastro de paciente" width="420" /> | <img src="src/imagens/1011.png" alt="Painel de medicamentos de uma unidade" width="420" /> |

| Painel da farmácia | Solicitações do laboratório |
|---|---|
| <img src="src/imagens/1012.png" alt="Painel de controle da farmácia" width="420" /> | <img src="src/imagens/1014.png" alt="Painel do laboratório com solicitações de exames" width="420" /> |

| Painel da UBS | Gestão de campanhas |
|---|---|
| <img src="src/imagens/1017.png" alt="Visão geral do painel da UBS" width="420" /> | <img src="src/imagens/1018.png" alt="Tela de gerenciamento de campanhas de saúde" width="420" /> |

## Tecnologias

### Frontend

- **React 18** e **TypeScript**
- **Vite** para desenvolvimento e build
- **Tailwind CSS** para estilos
- **React Router** para navegação
- **React Query** e **Axios** para chamadas e estado de dados
- **React Hook Form** para formulários
- **jsPDF** e **html2canvas** para geração de documentos
- **Lucide React**, **Framer Motion** e **React Toastify** para ícones, animações e notificações visuais

### Backend

- **Node.js** com módulos ES e **Express**
- **Prisma ORM** e **PostgreSQL**
- **JWT** e **bcryptjs** para autenticação e armazenamento de senhas com hash
- **Helmet**, **CORS** e **express-rate-limit** para proteções e controle de acesso HTTP
- **Multer** para recebimento de arquivos PDF de exames
- **Nodemailer** para envio de e-mails, como a redefinição de senha

## Arquitetura

O sistema é uma aplicação web desacoplada: uma SPA em React se comunica por HTTP com uma API REST em Express.

### Frontend

- `pages/` organiza páginas públicas e painéis por perfil.
- `components/` contém componentes de interface e módulos específicos de cada painel.
- `contexts/` mantém o contexto de autenticação.
- `hooks/` concentra lógica reutilizável de carregamento e operações dos painéis.
- `services/api.ts` configura o cliente HTTP e os interceptadores de autenticação.
- `lib/queryClient.ts` configura o cliente de cache do React Query.
- `utils/pdf/` reúne geradores de documentos PDF.

### Backend

O backend separa as responsabilidades principalmente em:

1. **Routes:** declara endpoints e aplica autenticação/autorização.
2. **Controllers:** recebe a requisição HTTP e prepara a resposta.
3. **Services:** concentra operações de negócio e acesso aos dados com Prisma.
4. **Middleware:** valida JWT e restringe endpoints por perfil.
5. **Prisma:** define modelos, relações e acesso ao PostgreSQL.

Os módulos de negócio são organizados por áreas, como pacientes, UBS, UPA, hospital, laboratório e farmácia.

## Estrutura do projeto

```text
.
├── src/
│   ├── components/       # Componentes e módulos dos painéis
│   ├── contexts/         # Contexto de autenticação
│   ├── hooks/            # Hooks de dados e operações
│   ├── lib/              # Configuração do React Query
│   ├── pages/            # Páginas públicas e dashboards por perfil
│   ├── services/         # Cliente HTTP da API
│   ├── utils/            # Utilitários e geradores de PDF
│   └── imagens/          # Capturas de tela usadas nesta documentação
├── server/
│   ├── config/           # Configuração do Prisma e do banco
│   ├── controllers/      # Controladores HTTP
│   ├── middleware/       # Autenticação e autorização
│   ├── prisma/           # Schema e migrations
│   ├── routes/           # Rotas REST por domínio
│   ├── scripts/          # Inicialização e dados de demonstração
│   ├── services/         # Regras de negócio e persistência
│   └── index.js          # Inicialização do servidor Express
├── package.json          # Scripts e dependências do frontend
└── README.md
```

## Modelo de dados

O schema Prisma reúne entidades para representar, entre outras:

- **Pessoas e acesso:** `Paciente`, `Funcionario`, `Admin` e perfis de unidades.
- **Unidades:** `UBS`, `Upa`, `Hospital`, `Laboratorio` e `Farmacia`.
- **Atendimentos:** `Consulta`, `Triagem`, `Atendimento`, `RetornoConsulta` e `HistoricoMedico`.
- **Prescrições e dispensação:** `ReceitaMedica`, `ReceitaMedicamento`, `AtestadoMedico` e `DispensacaoReceita`.
- **Exames e cuidado hospitalar:** solicitações, resultados, internações, procedimentos, medicações administradas e altas.
- **Prevenção e estoque:** `Vacina`, `Campanha`, inscrições, agendamentos de campanha e `Medicamento`.
- **Comunicação:** `Notificacao` e tokens de redefinição de senha.

As tabelas e relações completas estão em [`server/prisma/schema.prisma`](server/prisma/schema.prisma); as mudanças versionadas do banco ficam em `server/prisma/migrations/`.

## Executar localmente

### Requisitos

- Node.js 18 ou superior e npm
- PostgreSQL em execução
- Git, para obter o código-fonte

### 1. Obter o projeto e instalar dependências

```powershell
git clone https://github.com/valdeircesario/sisc_saude.git
cd sisc_saude
npm install
cd server
npm install
```

### 2. Configurar o backend

Crie manualmente o arquivo `server/.env` (não há um `.env.example` versionado no repositório) e configure pelo menos:

```dotenv
DATABASE_URL="postgresql://USUARIO:SENHA@localhost:5432/sistema_saude?schema=public"
JWT_SECRET="substitua-por-um-segredo-longo-e-aleatorio"
PORT=3001
```

Crie o banco `sistema_saude` no PostgreSQL ou ajuste a URL para o banco que deseja utilizar. O servidor encerra a inicialização se `JWT_SECRET` não estiver definido.

Para habilitar o envio de e-mail de redefinição de senha, configure também as variáveis SMTP:

```dotenv
SMTP_HOST="servidor-smtp"
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER="usuario-smtp"
SMTP_PASSWORD="senha-smtp"
SMTP_FROM="SISC Saúde <nao-responda@exemplo.com>"
```

Não compartilhe nem versione arquivos `.env`, senhas ou chaves reais.

### 3. Preparar o banco e iniciar a aplicação

Execute os comandos abaixo dentro de `server/`:

```powershell
npm run db:generate
npm run db:push
npm run db:setup
cd ..
npm run dev
```

O comando `db:setup` cria um administrador padrão para desenvolvimento quando ainda não existe um. Consulte o script local para os dados iniciais e altere as credenciais antes de qualquer exposição do ambiente. **Não use a conta de demonstração em produção.**

O comando `npm run dev` na raiz inicia o frontend e a API em paralelo:

- Frontend Vite: `http://localhost:5173`
- API Express: `http://localhost:3001`
- Verificação da API: `http://localhost:3001/health`

O frontend usa `http://localhost:3001/api` como endereço padrão da API. Para apontar para outro backend, defina `VITE_API_URL` no ambiente de build do Vite, por exemplo `https://api.exemplo.com/api`.

### Scripts disponíveis

| Local | Comando | Descrição |
|---|---|---|
| Raiz | `npm run dev` | Inicia frontend e backend em paralelo |
| Raiz | `npm run dev:client` | Inicia somente o frontend |
| Raiz | `npm run dev:server` | Inicia somente o backend |
| Raiz | `npm run build` | Gera o build de produção do frontend |
| Raiz | `npm run preview` | Serve localmente o build do frontend |
| Raiz | `npm run lint` | Executa o ESLint |
| `server/` | `npm run dev` | Inicia a API com Nodemon |
| `server/` | `npm start` | Inicia a API |
| `server/` | `npm run db:generate` | Gera o Prisma Client |
| `server/` | `npm run db:push` | Sincroniza o schema Prisma com o banco |
| `server/` | `npm run db:setup` | Configura o administrador inicial |
| `server/` | `npm run db:seed` | Executa o seed disponível |
| `server/` | `npm run db:studio` | Abre o Prisma Studio |

> `db:push` é utilizado para desenvolvimento local. Antes de usar o projeto em um ambiente real, estabeleça um processo de migrações, backup e revisão do schema adequado ao banco de produção.

## Rotas da API

A API utiliza o prefixo `/api`. Exemplos de grupos disponíveis:

| Prefixo | Área |
|---|---|
| `/api/auth` | Login, cadastro e recuperação de acesso |
| `/api/admin` | Administração de unidades e cadastros |
| `/api/paciente` | Perfil, histórico, consultas, exames e notificações |
| `/api/ubs` | Operações da Unidade Básica de Saúde |
| `/api/funcionario` | Operações do profissional de saúde |
| `/api/upa` | Triagens e atendimentos da UPA |
| `/api/hospital` | Solicitações e registros hospitalares |
| `/api/laboratorio` | Solicitações e resultados de exames |
| `/api/farmacia` | Consulta de receitas e dispensações |
| `/api/campanhas` | Consulta pública e inscrição em campanhas |
| `/api/medicamentos` | Consulta pública e gestão de medicamentos |

Os endpoints protegidos exigem token JWT e, conforme a operação, o perfil autorizado.

## Segurança, privacidade e limitações

Este projeto é uma demonstração de desenvolvimento e **não deve ser utilizado para tomar decisões clínicas, prestar atendimento de urgência ou armazenar dados reais de pacientes**.

- Use apenas dados fictícios ou anonimizados em desenvolvimento e demonstrações.
- Não publique arquivos `.env`, tokens, credenciais ou documentos médicos.
- O acesso a áreas do sistema é controlado por autenticação e perfis; os resultados de exames são enviados por rotas autenticadas.
- A consulta pública de medicamentos e campanhas é intencional; informações públicas não devem expor dados pessoais.
- A configuração local inclui limites de requisições e controles de segurança HTTP, mas isso não substitui uma revisão de segurança, privacidade, infraestrutura e conformidade legal antes de qualquer uso real.
- O sistema não está integrado aos sistemas oficiais de saúde e não substitui prontuário ou serviço clínico regulamentado.
- Assinatura registrada na aplicação não equivale automaticamente a assinatura digital certificada ou juridicamente válida.
- Integrações com notificações externas, farmácias, laboratórios e unidades dependem de implementação, autorização e validação adicionais.

## Próximos passos

Possíveis evoluções da visão do SISC Saúde:

- fortalecer os fluxos de solicitação, agendamento e confirmação de consultas;
- ampliar as notificações ao paciente sobre consultas, exames e campanhas;
- consolidar uma linha do tempo clínica interoperável entre as unidades autorizadas;
- completar o fluxo de receitas e exames com padrões de validação e integração adequados;
- integrar a assinatura a soluções certificadas, caso os requisitos legais e operacionais sejam definidos;
- evoluir a consulta de estoque para refletir disponibilidade atualizada por unidade;
- ampliar testes automatizados, documentação de API e procedimentos de implantação e backup.

Esses itens são direções de evolução, não garantias de funcionamento já disponível.

---

**Demonstração:** [sisc-saude.vercel.app](https://sisc-saude.vercel.app/)
**Projeto pessoal:** SISC Saúde — tecnologia como apoio a um acesso à saúde mais simples, integrado e centrado no paciente.
