# EsToDoList

> Sistema web para organizar tarefas com categorias, prazos, prioridades e acompanhamento de status.

**Autor(a):** Alice Oliveira Minaif Santos  
**Turma:** Técnico em Desenvolvimento de Sistemas, 2026/2  
**Unidades curriculares:** Projetos de Software I - Programação Back-end - Banco de Dados  
**Professores:** João Paulo Lepinsk de Macedo | Rafael Ribas de Lima  
**Escola:** SENAI/SESI Itapeva

---

## Sobre o projeto

O EsToDoList é um sistema web desenvolvido para auxiliar na organização e no gerenciamento de tarefas. A aplicação permite cadastrar atividades, adicionar descrições, definir categorias, estabelecer prazos e selecionar níveis de prioridade. Também é possível acompanhar o andamento das atividades, concluir tarefas, reabri-las, editar informações e excluir registros. Os dados são armazenados em um banco de dados MySQL.

## Funcionalidades

- [x] Entrar no sistema com login e sair (logout).
- [x] Verificar o login na página inicial e redirecionar usuários não autenticados para a tela de entrada.
- [x] Cadastrar tarefa com nome, descrição, categoria, prazo e prioridade.
- [x] Listar as tarefas, com prioridade e status de cada uma.
- [x] Validar o formulário (campos obrigatórios, quantidade de caracteres, prioridade e prazo válido).
- [x] Impedir o cadastro de tarefas com prazo anterior à data atual.
- [x] Concluir tarefa.
- [x] Editar tarefa.
- [x] Excluir tarefa, com tela de confirmação.
- [x] Reabrir tarefa concluída (desafio da Aula 19).
- [ ] Proteger todas as rotas do sistema com autenticação.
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
|Linguagem|Python 3|
|Framework web|Flask|
|Páginas (templates)|HTML com Jinja|
|Estilo|Tailwind CSS (pela CDN) e um `style.css`|
|Banco de dados|MySQL|
|Conexão com o banco|mysql-connector-python|
|Controle de versão|Git e GitHub|

## Como rodar no seu computador

### O que você precisa ter instalado

- Python 3 (confira com `python --version`)
- MySQL Server e MySQL Workbench
- Git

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

Abra o arquivo `scriptbd.sql` no MySQL Workbench e clique no raio para executar.

**Atenção:** esse script apaga o banco `estodolist` e todas as tarefas cadastradas toda vez que é executado.

**4. Confira a conexão com o banco**

No arquivo `database.py`, na função `conectar`, confira se `host`, `user`, `password` e `database` correspondem às configurações do seu MySQL.

**5. Ligue o sistema**

```bash
python app.py
```

**6. Abra no navegador**

Acesse `http://localhost:5000`. O login administrativo de teste está definido no início do arquivo `app.py`, nas variáveis `ADM_EMAIL` e `ADM_SENHA`.

## Estrutura do projeto

```text
estodolistweb/
├── app.py                 # Rotas do site, validações e controle de sessões
├── database.py            # Funções que conversam com o banco de dados
├── scriptbd.sql           # Cria o banco e a tabela
├── tarefas.sql            # Insere tarefas para teste
├── teste_banco.py         # Testes relacionados ao banco de dados
├── static/
│   ├── style.css          # Estilos próprios
│   └── img/
│       └── erro404.png    # Imagem da página de erro
├── templates/
│   ├── base.html          # Molde das páginas
│   ├── _mensagens.html    # Mensagens de aviso e confirmação
│   ├── index.html         # Lista de tarefas
│   ├── formulario.html    # Cadastrar e editar tarefa
│   ├── confirmar_exclusao.html
│   ├── login.html
│   └── erro404.html       # Página personalizada de erro 404
└── README.md
```

## Rotas do sistema

|Rota|Método|O que faz|
|-|-|-|
|`/`|GET|Mostra a lista de tarefas, após verificar o login.|
|`/login`|GET e POST|Mostra o formulário e confere e-mail e senha.|
|`/logout`|GET|Encerra o acesso e volta para o login.|
|`/adicionar`|GET e POST|Mostra o formulário e cadastra a tarefa.|
|`/editar/<id>`|GET e POST|Mostra o formulário preenchido e salva a alteração.|
|`/concluir/<id>`|POST|Muda o status da tarefa para Concluída.|
|`/reabrir/<id>`|POST|Altera o status da tarefa para Reabrir.|
|`/excluir/<id>`|GET e POST|Pede a confirmação e apaga a tarefa.|

## Banco de dados

Tabela `tarefa`:

|Coluna|Tipo|Observação|
|-|-|-|
|`idTarefa`|INT|Chave primária, numerada automaticamente pelo MySQL.|
|`nomeTarefa`|VARCHAR(30)|Obrigatório.|
|`descricao`|VARCHAR(100)|Opcional.|
|`categoria`|VARCHAR(30)|Obrigatório.|
|`dataPrazo`|DATE|Obrigatório.|
|`prioridade`|ENUM|`ALTA`, `MEDIA` ou `BAIXA`.|
|`status`|ENUM|`Pendente`, `Concluída`, `Não realizada` ou `Reabrir` (padrão: Pendente).|

## Desafio da Aula 19: reabrir tarefa

**O problema:** Antes da implementação dessa funcionalidade, uma tarefa concluída não possuía uma opção específica para voltar ao estado de atividade. Isso dificultava a correção de situações em que uma tarefa havia sido concluída por engano ou precisava ser realizada novamente.

**Como resolvi:**

- Em `database.py`: foi criada a função `reabrir_tarefa(idtarefa)`, responsável por atualizar o status da tarefa no banco de dados. Ela utiliza o comando SQL `UPDATE` para alterar o status para `Reabrir`.
- Em `app.py`: foi criada a rota `/reabrir/<id>`, que busca a tarefa pelo identificador, verifica se ela existe e chama a função responsável pela atualização. A rota aceita somente POST porque realiza uma alteração no banco de dados.
- Em `index.html`: o botão Reabrir é exibido por meio de uma condição do Jinja2, de acordo com o status da tarefa, permitindo que a ação apareça somente nas tarefas concluídas.

**O que aprendi / maior dificuldade:** Com esse desafio, aprendi a integrar as rotas do Flask com as funções de acesso ao banco de dados e a utilizar comandos SQL para atualizar registros. Também pratiquei o uso de condições no Jinja2 para exibir funcionalidades de acordo com o status de cada tarefa.

## Limitações conhecidas

- A chave secreta da sessão, a senha do MySQL e o login de teste ainda estão escritos **dentro do código**. Isso não é adequado para um ambiente de produção. Antes de publicar o sistema na internet, esses segredos devem ser armazenados em variáveis de ambiente.
- Existe um único usuário administrativo de teste; não há cadastro de usuários.
- A verificação de login está implementada na página inicial, mas ainda precisa ser aplicada às demais rotas que manipulam tarefas.
- O sistema ainda não possui publicação na internet (deploy).

## Próximos passos

- [ ] Publicar o sistema na internet (deploy).
- [ ] Mover os segredos do código para variáveis de ambiente.
- [ ] Implementar proteção de login em todas as rotas.
- [ ] Criar cadastro de usuários.
- [ ] Implementar filtros por categoria, prioridade e status.
- [ ] Adicionar pesquisa de tarefas.

## Autor(a)

**Alice Oliveira Minaif Santos**

- GitHub: [https://github.com/aliceminaif](https://github.com/aliceminaif)
- Repositório: [EsToDoList](https://github.com/aliceminaif/estodolistweb)

<!-- Projeto desenvolvido para fins de estudo na disciplina de Projetos de Software I. -->