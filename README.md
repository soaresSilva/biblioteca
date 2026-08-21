# Biblioteca

API para gerenciamento de livros e usuários, desenvolvida com Node.js e Express. O projeto utiliza MySQL com Sequelize, autenticação por JWT e documentação OpenAPI/Swagger disponível no ambiente de desenvolvimento.

## Funcionalidades

- Cadastro de usuários com senha armazenada por hash usando `bcryptjs`.
- Autenticação de usuários com token JWT.
- Cadastro, consulta, atualização e remoção de livros.
- Proteção das operações de criação, atualização e remoção por middleware de autenticação.
- Persistência em MySQL por meio do Sequelize.
- Documentação da API em formato OpenAPI/Swagger.

## Tecnologias

| Tecnologia | Uso |
|---|---|
| Node.js | Ambiente de execução |
| Express | Servidor HTTP e roteamento |
| MySQL | Banco de dados relacional |
| Sequelize | ORM e modelos |
| JWT | Autenticação baseada em token |
| bcryptjs | Hash de senhas |
| Swagger UI | Documentação e exploração da API |
| dotenv | Variáveis de ambiente |

## API

| Método | Rota | Autenticação | Finalidade |
|---|---|---|---|
| `POST` | `/auth/register` | Não | Cadastrar usuário |
| `POST` | `/auth/login` | Não | Autenticar usuário |
| `GET` | `/api/books` | Não | Listar livros |
| `POST` | `/api/books` | Bearer token | Criar livro |
| `PUT` | `/api/books/:id` | Bearer token | Atualizar livro |
| `DELETE` | `/api/books/:id` | Bearer token | Remover livro |

Para rotas protegidas, envie o token no cabeçalho:

```http
Authorization: Bearer SEU_TOKEN
```

A especificação OpenAPI é mantida em `src/swagger/v1.json`. Quando `APP_ENV=development`, a interface Swagger é disponibilizada em `/docs`.

## Executar localmente

### Pré-requisitos

- Node.js instalado.
- MySQL em execução.
- Um banco de dados criado para a aplicação.

### Instalação

```bash
git clone https://github.com/soaresSilva/biblioteca.git
cd biblioteca
npm install
```

### Configuração

Crie um arquivo `.env` na raiz do projeto. Não publique esse arquivo no GitHub.

```env
PORT=3000
APP_ENV=development
DB_DATABASE=biblioteca
DB_USERNAME=seu_usuario
DB_PASSWORD=sua_senha
DB_HOST=localhost
SGBD_NAME=mysql
JWT_SECRET=uma_chave_secreta_forte
```

Inicie a aplicação em modo de desenvolvimento:

```bash
npm run dev
```

Ou execute a aplicação normalmente:

```bash
npm start
```

A API estará disponível em [http://localhost:3000](http://localhost:3000). Em desenvolvimento, consulte a documentação em [http://localhost:3000/docs](http://localhost:3000/docs).

## Estrutura do projeto

```text
src/
├── app.js                    # Inicialização do servidor e middlewares
├── config/                   # Configuração do banco de dados
├── controllers/              # Regras das operações de usuários e livros
├── databases/                # Conexão e sincronização do Sequelize
├── models/                   # Modelos User, Book e UserBook
├── routes/                   # Rotas de autenticação e livros
├── swagger/                  # Especificação OpenAPI
└── utils/                    # Autenticação e utilitários
```

## Observações de segurança

Use apenas dados fictícios no ambiente local e mantenha o `.env` fora do controle de versão. Em produção, configure um `JWT_SECRET` forte e exclusivo, não use o valor padrão definido no código e evite habilitar sincronização automática do banco sem avaliar o impacto da alteração do esquema.

## Status

Projeto educacional em evolução, criado para praticar construção de APIs, autenticação, modelagem relacional, documentação e deploy.

## Autor

**Alisson Silva**  
[GitHub](https://github.com/soaresSilva) · [LinkedIn](https://www.linkedin.com/in/alisson-soareswebdev/)
