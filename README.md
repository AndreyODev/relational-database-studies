# Relational Database Studies

Repositório de estudos de bancos de dados relacionais com PostgreSQL: scripts SQL de aulas e exercícios (modelagem, relacionamentos, normalização, views, triggers e controle de acesso) e pequenas aplicações em Python (Flask e Tkinter) que se conectam ao banco via `psycopg2`.

## Conteúdo

### Scripts SQL de aulas e exercícios (raiz)

| Arquivo | Conteúdo |
|---|---|
| `escola.sql` | Criação do banco `escola` e tabelas como `alunos` |
| `aula.sql`, `Aula6_NovasTabelas.sql`, `Aula6_NovosDados.sql`, `Aula7.sql`, `Aula9.sql` | Scripts das aulas (criação de tabelas e dados de exemplo) |
| `AtividadeRelacionamentos.sql` | Atividade de relacionamentos (dump do PostgreSQL) |
| `Exer.sql` | Lista de exercícios |
| `Revisão.sql`, `revisão.txt` | Revisão sobre normalização (formas normais) |

### Aplicações Python

| Arquivo | Descrição |
|---|---|
| `app.py` | API Flask com as rotas `POST /aluno`, `GET /alunos`, `POST /professor` e `GET /professores` |
| `sql_tkinter.py`, `sql_tkinter.ipynb` | Interface Tkinter para inserir e consultar alunos e professores |

### Pastas

- `p1/`: `Prova.sql`, resolução de uma prova sobre normalização e SQL.
- `bd-p2/`: segunda prova. `prova.sql` define tabelas de departamentos, funcionários e projetos, um log com função e trigger, uma view e permissões de usuários. `main.py` é uma interface Tkinter para cadastros; as imagens documentam a interface, os usuários, a view e o funcionamento da trigger.
- `biblioteca/`: sistema de biblioteca. `biblioteca.sql` cria os tipos, tabelas `usuarios`, `livros` e `emprestimos`, um log com trigger e uma view; `app_biblioteca.py` é uma interface Tkinter para gerenciar empréstimos (banco `biblioteca_db`); `img/` traz capturas de tela.

## Como usar

Não há arquivo de dependências nem instruções de ambiente no repositório. Pelos imports, as aplicações Python usam:

- `psycopg2` (todas)
- `flask` (`app.py`)
- `tkinter` (biblioteca padrão do Python, nas interfaces gráficas)

É necessário um servidor PostgreSQL com os bancos correspondentes criados a partir dos scripts SQL, e os parâmetros de conexão de cada script Python devem ser conferidos no próprio arquivo antes de executar. Exemplos:

```bash
psql -U <usuario> -f escola.sql       # cria o banco escola e suas tabelas
python app.py                         # API Flask (modo debug)
python sql_tkinter.py                 # interface Tkinter
python biblioteca/app_biblioteca.py   # interface da biblioteca
```

Os scripts foram escritos como material de estudo e não foram preparados para uso em produção.
