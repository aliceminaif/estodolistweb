# EsToDoList

> Sistema web para gerenciamento e organização de tarefas, com categorias, prazos, níveis de prioridade e acompanhamento de status.

**Autor(a):** Alice Oliveira Minaif Santos  
**Turma:** Técnico em Desenvolvimento de Sistemas, 2026/2  
**Unidades curriculares:** Projetos de Software I - Programação Back-end - Banco de Dados  
**Professores:** João Paulo Lepinsk de Macedo | Rafael Ribas de Lima  
**Escola:** SENAI/SESI Itapeva

---

## Sobre o projeto

O EsToDoList é uma aplicação web desenvolvida para facilitar a organização, o gerenciamento e o acompanhamento de tarefas do dia a dia.

O sistema permite cadastrar atividades, adicionar descrições, organizar tarefas por categorias, estabelecer prazos e definir níveis de prioridade. Também oferece funcionalidades para visualizar, editar, concluir, reabrir e excluir tarefas.

A aplicação utiliza Python e Flask no desenvolvimento do back-end, HTML e Tailwind CSS na interface e MySQL para o armazenamento e gerenciamento dos dados.

O projeto foi desenvolvido com o objetivo de colocar em prática os conhecimentos adquiridos durante o curso Técnico em Desenvolvimento de Sistemas, envolvendo programação back-end, integração com banco de dados e desenvolvimento de aplicações web.

## Funcionalidades

- [x] Entrar no sistema por meio de login e encerrar a sessão (logout).
- [x] Verificar o login na página inicial e redirecionar usuários não autenticados para a tela de entrada.
- [x] Cadastrar tarefas com nome, descrição, categoria, prazo e prioridade.
- [x] Listar tarefas cadastradas, exibindo suas respectivas prioridades e status.
- [x] Validar formulários, verificando campos obrigatórios, quantidade de caracteres, prioridade e validade do prazo.
- [x] Impedir o cadastro de tarefas com prazo anterior à data atual.
- [x] Concluir tarefas.
- [x] Editar informações das tarefas cadastradas.
- [x] Excluir tarefas com tela de confirmação.
- [x] Reabrir tarefas concluídas (desafio da Aula 19).
- [ ] Proteger todas as rotas do sistema por meio de autenticação.
- [ ] Publicar o sistema na internet (deploy).

## Telas

|Login|Lista de tarefas|
|-|-|
|![Tela de login](docs/prints/login.png)|![Lista de tarefas](docs/prints/tarefas.png)|

|Nova tarefa|Tarefa concluída e botão Reabrir|
|-|-|
|![Formulário de nova tarefa](docs/prints/formulario.png)|![Tarefa concluída com o botão Reabrir](docs/prints/tarefas.png)|

## Tecnologias usadas

|Parte|Tecnologia|
|-|-|
|Linguagem de programação|Python 3|
|Framework web|Flask|
|Páginas (templates)|HTML com Jinja2|
|Estilização|Tailwind CSS (CDN) e CSS próprio (`style.css`)|
|Banco de dados|MySQL|
|Conexão com o banco|mysql-connector-python|
|Controle de versão|Git e GitHub|

## Como rodar no seu computador

### O que você precisa ter instalado

- Python 3 (confira com `python --version`).
- MySQL Server e MySQL Workbench.
- Git.

### Passo a passo

**1. Baixe o projeto**

```bash
git clone https://github.com/aliceminaif/estodolistweb.git
cd estodolistweb
```

**2. Instale as bibliotecas**

```bash
pip install flask mysql-connector-python
```

**3. Crie o banco de dados**

Abra o arquivo `scriptbd.sql` no MySQL Workbench e execute o script clicando no ícone de raio.

**Atenção:** esse script apaga o banco de dados `estodolist` e todas as tarefas cadastradas sempre que é executado. Utilize-o com cuidado para não perder informações.

**4. Configure a conexão com o banco**

No arquivo `database.py`, localize a função `conectar` e confira se as informações de conexão estão de acordo com as configurações do seu MySQL:

- `host`: endereço do servidor MySQL.
- `user`: usuário do banco de dados.
- `password`: senha do MySQL.
- `database`: nome do banco de dados.

**5. Execute o sistema**

```bash
python app.py
```

**6. Acesse pelo navegador**

Abra o navegador e acesse:

```text
http://localhost:5000
```

O login administrativo de teste está definido no início do arquivo `app.py`, nas variáveis `ADM_EMAIL` e `ADM_SENHA`.

## Estrutura do projeto

```text
estodolistweb/
├── app.py                 # Rotas, validações e controle de sessões
├── database.py            # Funções de comunicação com o banco de dados
├── scriptbd.sql           # Criação do banco e da tabela
├── tarefas.sql            # Inserção de tarefas para testes
├── teste_banco.py         # Testes relacionados ao banco de dados
├── static/
│   ├── style.css          # Estilos personalizados da aplicação
│   └── img/
│       └── erro404.png    # Imagem da página de erro
├── templates/
│   ├── base.html          # Estrutura base das páginas
│   ├── _mensagens.html    # Mensagens de aviso e confirmação
│   ├── index.html         # Listagem de tarefas
│   ├── formulario.html    # Cadastro e edição de tarefas
│   ├── confirmar_exclusao.html
│   ├── login.html         # Tela de login
│   └── erro404.html       # Página personalizada de erro 404
└── README.md
```

## Rotas do sistema

|Rota|Método|O que faz|
|-|-|-|
|`/`|GET|Exibe a lista de tarefas após verificar o login.|
|`/login`|GET e POST|Exibe o formulário de login e valida e-mail e senha.|
|`/logout`|GET|Encerra a sessão do usuário e redireciona para o login.|
|`/adicionar`|GET e POST|Exibe o formulário e realiza o cadastro de uma nova tarefa.|
|`/editar/<id>`|GET e POST|Exibe os dados da tarefa selecionada e salva as alterações.|
|`/concluir/<id>`|POST|Atualiza o status da tarefa para Concluída.|
|`/reabrir/<id>`|POST|Atualiza o status da tarefa para Reabrir.|
|`/excluir/<id>`|GET e POST|Solicita a confirmação e realiza a exclusão da tarefa.|

## Banco de dados

Tabela `tarefa`:

|Coluna|Tipo|Observação|
|-|-|-|
|`idTarefa`|INT|Chave primária, com numeração automática pelo MySQL.|
|`nomeTarefa`|VARCHAR(30)|Campo obrigatório.|
|`descricao`|VARCHAR(100)|Campo opcional.|
|`categoria`|VARCHAR(30)|Campo obrigatório.|
|`dataPrazo`|DATE|Campo obrigatório.|
|`prioridade`|ENUM|Valores permitidos: `ALTA`, `MEDIA` ou `BAIXA`.|
|`status`|ENUM|Valores: `Pendente`, `Concluída`, `Não realizada` ou `Reabrir`. Padrão: `Pendente`.|

## Desafio da Aula 19: reabrir tarefa

**O problema:**

Antes da implementação dessa funcionalidade, uma tarefa concluída não possuía uma opção específica para retornar ao estado de atividade. Isso dificultava a correção de situações em que uma tarefa havia sido concluída por engano ou precisava ser realizada novamente.

**Como resolvi:**

- Em `database.py`: foi desenvolvida a função `reabrir_tarefa(idtarefa)`, responsável por atualizar o status da tarefa diretamente no banco de dados, utilizando o comando SQL `UPDATE`.
- Em `app.py`: foi criada a rota `/reabrir/<id>`, responsável por identificar a tarefa, verificar sua existência e chamar a função de atualização. A rota utiliza o método POST, pois realiza uma alteração no banco de dados.
- Em `index.html`: foi implementada uma condição utilizando Jinja2 para exibir o botão Reabrir de acordo com o status da tarefa, permitindo que a funcionalidade seja apresentada nas tarefas concluídas.

**O que aprendi / maior dificuldade:**

Com esse desafio, aprendi a integrar as rotas do Flask com as funções responsáveis pelo acesso ao banco de dados, além de utilizar comandos SQL para atualizar registros. Também desenvolvi meus conhecimentos sobre condições no Jinja2, manipulação de status e comunicação entre front-end e back-end.

## Limitações conhecidas

- A chave secreta da sessão, a senha do MySQL e as credenciais do usuário administrativo de teste ainda estão definidas diretamente no código. Essa abordagem não é recomendada para ambientes de produção. O ideal é utilizar variáveis de ambiente para armazenar essas informações.
- O sistema possui apenas um usuário administrativo de teste e ainda não conta com funcionalidade de cadastro de novos usuários.
- A verificação de autenticação está implementada na página inicial, mas ainda precisa ser aplicada às demais rotas que manipulam tarefas.
- A aplicação ainda não está publicada na internet (deploy).

## Próximos passos

- [ ] Publicar o sistema na internet (deploy).
- [ ] Armazenar informações sensíveis em variáveis de ambiente.
- [ ] Implementar proteção de autenticação em todas as rotas.
- [ ] Desenvolver um sistema de cadastro de usuários.
- [ ] Implementar filtros por categoria, prioridade e status.
- [ ] Adicionar funcionalidade de pesquisa de tarefas.

## Autor(a)

**Alice Oliveira Minaif Santos**

- GitHub: [aliceminaif](https://github.com/aliceminaif)
- Repositório: [EsToDoList](https://github.com/aliceminaif/estodolistweb)

<!-- Projeto desenvolvido para fins de estudo na disciplina de Projetos de Software I. --> 
