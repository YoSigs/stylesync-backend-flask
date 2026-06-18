# Painel de Vendas - StyleSync (Back-end & API)

Este repositório contém o código-fonte de uma API RESTful desenvolvida em Flask para o gerenciamento de produtos e vendas. O projeto foi construído de forma incremental como parte dos meus estudos práticos de desenvolvimento de APIs e aplicações Web.

---

## 📚 Créditos e Contexto do Projeto

A base conceitual e a estrutura deste projeto foram desenvolvidas durante o curso da plataforma **Alura**. O objetivo foi aprender a integrar o ecossistema Python utilizando o microframework Flask com o banco de dados NoSQL MongoDB. 

> ⚠️ **Nota de Escopo:** O projeto original do curso previa uma interface web completa utilizando Jinja2 e Bootstrap. No entanto, o foco do meu estudo foi estritamente o desenvolvimento e a arquitetura do **Back-end e da API**. Portanto, as páginas HTML e a estilização visual não foram implementadas por mim neste repositório.

---

## ✨ Funcionalidades Desenvolvidas

* **API RESTful Completa:** Criação de endpoints estruturados para todas as operações CRUD (Criar, Ler, Atualizar, Deletar) de produtos.
* **Autenticação via JWT:** Implementação de sistema de login que gera um JSON Web Token para proteção de rotas administrativas.
* **Upload de Dados em Massa:** Endpoint preparado para receber e processar a importação de registros de vendas através de arquivos `.csv`.
* **Validação de Dados:** Uso da biblioteca Pydantic para garantir a estrutura correta e segurança dos dados recebidos nas requisições.
* **Introdução a Testes:** Escrita de testes unitários iniciais utilizando a ferramenta Pytest para garantir o comportamento correto das rotas.
* **Modularidade:** Organização do código utilizando o padrão Application Factory e Blueprints para melhor separação de responsabilidades.

---

## 🛠️ Tecnologias Utilizadas

* **Python 3** (Linguagem principal)
* **Flask** (Microframework para construção da API)
* **MongoDB** (Banco de dados NoSQL para persistência dos dados)
* **PyMongo** (Driver oficial de conexão com o MongoDB)
* **Pydantic** (Validação e modelagem de dados)
* **PyJWT** (Geração e validação de tokens de segurança)
* **Pytest** (Framework para testes unitários)

---

## 🚀 Como Executar o Projeto Localmente

### Pré-requisitos
* Python 3.8+
* Git
* Uma instância do MongoDB (local ou na nuvem através do MongoDB Atlas).

### Passos para Instalação

### Passos para Instalação

1.  **Clone o repositório:**
    ```bash
    git clone [https://github.com/seu-usuario/stylesync_project.git](https://github.com/seu-usuario/stylesync_project.git)
    cd stylesync_project
    ```

2.  **Crie e ative um ambiente virtual:**
    ```bash
    # Para Unix/macOS
    python3 -m venv venv
    source venv/bin/activate

    # Para Windows
    python -m venv venv
    .\venv\Scripts\activate
    ```

3.  **Crie o arquivo `requirements.txt`** com o seguinte conteúdo:
    ```txt
    Flask
    pymongo
    python-dotenv
    pydantic
    PyJWT
    pytest
    ```

4.  **Instale as dependências:**
    ```bash
    pip install -r requirements.txt
    ```

5.  **Configure as variáveis de ambiente:**
    * Crie um arquivo chamado `.env` na raiz do projeto.
    * Copie o conteúdo do exemplo abaixo para o seu `.env` e substitua pelos seus valores.

    ```ini
    # .env.example
    # Chave secreta para o Flask e JWT. Use um valor longo e aleatório.
    SECRET_KEY="uma-chave-secreta-muito-forte-e-aleatoria"

    # String de conexão do seu banco de dados MongoDB.
    MONGO_URI="mongodb+srv://<seu_usuario>:<sua_senha>@<seu_cluster>.mongodb.net/<nome_do_banco>?retryWrites=true&w=majority"
    ```

6.  **Execute a aplicação:**
    ```bash
    python run.py
    ```
    A aplicação estará rodando em `http://127.0.0.1:5000`.

##API Endpoints

A API segue os princípios REST. Para acessar os endpoints protegidos, inclua o token JWT no cabeçalho da requisição: `Authorization: Bearer <seu_token>`.

| Método | Endpoint                    | Protegido? | Descrição                                        |
| :----- | :-------------------------- | :--------: | :------------------------------------------------- |
| `POST` | `/login`                    |     Não    | Autentica um usuário e retorna um `access_token`.  |
| `GET`  | `/produtos`                 |     Não    | Lista todos os produtos cadastrados.               |
| `GET`  | `/produto/<id>`             |     Não    | Retorna os detalhes de um produto específico.      |
| `POST` | `/produtos`                 |     Sim    | Cria um novo produto.                              |
| `PUT`  | `/produto/<id>`             |     Sim    | Atualiza um produto existente.                     |
| `DELETE`| `/produto/<id>`             |     Sim    | Deleta um produto existente.                       |
| `POST` | `/vendas/upload`            |     Sim    | Faz o upload de um arquivo `.csv` de vendas.       |

## 🌐 Interface Web

O projeto também serve uma interface web simples, construída com Flask Templates e Bootstrap, que permite interagir com a API. As páginas incluem:
* Página de Login (`/login`)
* Dashboard principal (`/dashboard`)
* Lista de Produtos (`/produtos`)
* Formulário para adicionar produtos (`/produtos/novo`)
* Formulário para upload de vendas (`/vendas/upload`)

## ✅ Testes

O projeto contém uma introdução a testes unitários com Pytest para garantir a qualidade do código. Para executar os testes, rode o seguinte comando na raiz do projeto:

```bash
pytest
```