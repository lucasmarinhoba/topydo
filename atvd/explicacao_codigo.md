# Explicação Técnica do Código e das Implementações — `topydo stats`

**Projeto de Software:** [topydo](https://github.com/topydo/topydo)  
**Repositório do Fork:** [lucasmarinhoba/topydo](https://github.com/lucasmarinhoba/topydo)  
**Branch:** `master`  
**Grupo:** Guilherme Peixoto Gurgel, João Pedro Figueiredo Chaves, Lucas Marinho Basilio de Sousa, Yuri Silva Bezerra de Lima  
**Disciplina:** Tópicos Avançados em Ciência da Computação — Prof. Andrei Formiga  

---

## 1. Visão Geral das Alterações no Código

A implementação da melhoria planejada (`topydo stats`) seguiu rigorosamente a arquitetura modular do `topydo` (baseada no padrão *Command* e no registro desacoplado de subcomandos), exigindo a criação de apenas **2 arquivos novos** e pequenas edições pontuais em **2 arquivos existentes**:

| Arquivo | Tipo | Papel na Implementação |
| :--- | :--- | :--- |
| [`topydo/commands/StatsCommand.py`](file:///c:/Users/lucas/OneDrive/Documentos/GitHub/topydo/topydo/commands/StatsCommand.py) | Novo | Núcleo da funcionalidade: funções puras de cálculo (`calculate_stats`), formatação (`format_stats`) e classe do comando (`StatsCommand`). |
| [`topydo/Commands.py`](file:///c:/Users/lucas/OneDrive/Documentos/GitHub/topydo/topydo/Commands.py) | Modificado | Registra `'stats': 'StatsCommand'` no mapa `SUBCOMMAND_MAP`, permitindo roteamento na CLI, no prompt e no modo colunas. |
| [`topydo/ui/CLIApplicationBase.py`](file:///c:/Users/lucas/OneDrive/Documentos/GitHub/topydo/topydo/ui/CLIApplicationBase.py) | Modificado | Inclui `'stats'` em `READ_ONLY_COMMANDS` (evita backups desnecessários) e em `GENERIC_HELP` (menu de ajuda). |
| [`test/test_stats_command.py`](file:///c:/Users/lucas/OneDrive/Documentos/GitHub/topydo/test/test_stats_command.py) | Novo | Suíte com 8 testes unitários isolados, sem modificar nenhum teste original do repositório. |

### Fluxo de Execução Ponta a Ponta

```mermaid
flowchart LR
    A["CLI / Prompt / Modo Colunas"] --> B["Commands.get_subcommand"]
    B --> C["StatsCommand.execute"]
    C --> D["calculate_stats"]
    D --> E["format_stats"]
    E --> F["self.out (linha a linha)"]
```

Quando o usuário digita `stats` (no terminal, no prompt interativo ou no rodapé `topydo> ` do modo colunas), o roteador em [`Commands.py`](file:///c:/Users/lucas/OneDrive/Documentos/GitHub/topydo/topydo/Commands.py) localiza `StatsCommand`, instancia a classe passando a `TodoList` em memória, executa o cálculo puro e imprime as linhas formatadas.

---

## 2. Como Foi Feita a Contagem de Atividades Concluídas (Reuso vs. Criação de Tag)

> [!IMPORTANT]
> **Resposta direta:** **NÃO foi necessário criar nenhuma tag nova**, nem modificar a sintaxe de arquivos *todo.txt* e tampouco criar uma flag nova na linha de comando. Toda a detecção de tarefas concluídas e o controle de arquivamento **reutilizaram integralmente mecanismos que já existiam no `topydo`**.

### 2.1. A Cadeia Nativa Reutilizada

1. **Padrão oficial *todo.txt* (Prefixo `x `):**
   Na especificação *todo.txt*, uma tarefa concluída não usa uma tag do tipo `chave:valor` — ela é marcada diretamente no início da linha com o caractere **`x`** seguido de espaço e da data de conclusão (por exemplo: `x 2026-11-18 2026-11-01 Configurar ambiente Linux...`).

2. **Parser nativo ([`topydo/lib/TodoParser.py`](file:///c:/Users/lucas/OneDrive/Documentos/GitHub/topydo/topydo/lib/TodoParser.py#L28-L84)):**
   Ao carregar cada linha do arquivo, o `topydo` já possui a expressão regular `_COMPLETED_HEAD_MATCH` e a função `parse_line()`, que verificam automaticamente se a linha começa com `x `:
   ```python
   _COMPLETED_HEAD_MATCH = re.compile(
       r'x ((?P<completionDate>' + _DATE_MATCH + ') )?' + '((?P<creationDate>' +
       _DATE_MATCH + ') )?(?P<rest>.*)')
   ```
   Quando a regex casa, o parser define `result['completed'] = True`.

3. **API nativa do objeto `Todo` ([`topydo/lib/TodoBase.py`](file:///c:/Users/lucas/OneDrive/Documentos/GitHub/topydo/topydo/lib/TodoBase.py#L190-L215)):**
   Cada tarefa em memória expõe os métodos prontos:
   * `todo.is_completed()`: retorna `self.fields['completed']` (`True` ou `False`).
   * `todo.set_completed(...)`: usado pelo comando nativo `do` (`DoCommand`) para remover a prioridade e inserir `x YYYY-MM-DD ` no início da linha.

4. **Contagem no `StatsCommand.py` ([`topydo/commands/StatsCommand.py`](file:///c:/Users/lucas/OneDrive/Documentos/GitHub/topydo/topydo/commands/StatsCommand.py#L54-L93)):**
   Bastou reutilizar `todo.is_completed()` diretamente em três pontos:
   * Contagem de concluídas: `completed = sum(1 for todo in todos if todo.is_completed())`
   * Contagem de pendentes: `pending = total - completed`
   * Exclusão das concluídas no cálculo de atrasadas (`_is_overdue`): `if p_todo.is_completed(): return False`

5. **Por que a flag `-a` também já existia no `topydo` ([`topydo/ui/CLIApplicationBase.py`](file:///c:/Users/lucas/OneDrive/Documentos/GitHub/topydo/topydo/ui/CLIApplicationBase.py#L200-L290)):**
   Durante os testes práticos, percebemos que após rodar `do <ID>`, o `Completed` continuava em `0` quando não se passava `-a`. Isso ocorre porque o `CLIApplicationBase` tem **auto-arquivamento ativo por padrão**:
   * No método `_post_execute()` (linhas 289-290), se `self.do_archive` for verdadeiro e houver arquivo de histórico (`done.txt`), ele chama `self._archive()` (`ArchiveCommand`), **movendo as tarefas concluídas de `todo.txt` para `done.txt`**.
   * Passando a flag nativa **`-a`** (`MAIN_OPTS`, tratada em `_process_flags()` na linha 200: `self.do_archive = False`), o `topydo` mantém as tarefas marcadas com `x ` dentro do próprio `todo.txt`, permitindo que `p_todolist.todos()` e `stats` contabilizem essas concluídas na hora.

### 2.2. Resumo Comparativo: O que Já Existia vs. O que Foi Implementado

| Recurso | Origem | Como Funciona |
| :--- | :--- | :--- |
| Marcação `x YYYY-MM-DD`, `parse_line()` e `todo.is_completed()` | **Já existia no `topydo`** | Identifica tarefas concluídas no arquivo e expõe via método booleano. |
| `todo.due_date()` e `todo.projects()` | **Já existia no `topydo`** | Extrai a data `due:` (tratando erros) e o conjunto de projetos `+proj`. |
| Flag `-a` (`do_archive = False`) e `ArchiveCommand` | **Já existia no `topydo`** | Impede que tarefas concluídas sejam movidas para `done.txt`. |
| `calculate_stats()`, `_is_overdue()`, `_count_projects()` | **Criado por nós** | Consolida totais, pendentes, atrasadas (com data de referência) e contagem por projeto. |
| `format_stats()`, `LABELS` e classe `StatsCommand` | **Criado por nós** | Formata a saída (`en`/`pt`) e integra o subcomando `stats` ao `topydo`. |
| Entrada em `SUBCOMMAND_MAP`, `READ_ONLY_COMMANDS` e `GENERIC_HELP` | **Modificado por nós** | Conecta `stats` ao roteador de comandos, ao sistema de backup e à ajuda global. |
| Suíte `test/test_stats_command.py` (8 testes) | **Criado por nós** | Valida cálculo, formatação, casos inválidos, lista vazia, ajuda e registro. |

---

## 3. Explicação Detalhada Arquivo por Arquivo

### 3.1. [`topydo/commands/StatsCommand.py`](file:///c:/Users/lucas/OneDrive/Documentos/GitHub/topydo/topydo/commands/StatsCommand.py)

O módulo foi projetado seguindo o guia [`CONTRIBUTING.md`](file:///c:/Users/lucas/OneDrive/Documentos/GitHub/topydo/CONTRIBUTING.md) do repositório: funções curtas, de responsabilidade única e separação nítida entre cálculo de negócio e formatação de texto.

#### A. Dicionário de Rótulos (`DEFAULT_LANG` e `LABELS` — linhas 26-51)
Define `DEFAULT_LANG = 'en'` (mantendo consistência com o restante do `topydo`, todo em inglês) e mapeia os textos de saída e ajuda no dicionário `LABELS` para `'en'` e `'pt'`. Isso evita strings soltas espalhadas pelo código e torna trivial adicionar novos idiomas no futuro.

#### B. Funções Auxiliares Puras (`_is_overdue` e `_count_projects` — linhas 54-70)
```python
def _is_overdue(p_todo, p_reference_date):
    """ Returns True when a pending task has a valid due date in the past. """
    if p_todo.is_completed():
        return False

    due = p_todo.due_date()
    return bool(due and due < p_reference_date)
```
* **Por que criamos `_is_overdue` em vez de chamar `p_todo.is_overdue()`?**  
  Em [`topydo/lib/Todo.py`](file:///c:/Users/lucas/OneDrive/Documentos/GitHub/topydo/topydo/lib/Todo.py#L66-L83), o método nativo `Todo.is_overdue()` usa `date.today()` fixo dentro de `days_till_due()`, o que acopla o resultado ao relógio do sistema. Ao receber `p_reference_date`, nossa função `_is_overdue` permite testes 100% determinísticos. Além disso, `p_todo.due_date()` (em `Todo.get_date()`) já captura `ValueError` e retorna `None` caso a data seja inválida (como `due:2026-99-99` ou `due:not-a-date`), garantindo que o cálculo nunca quebre.

```python
def _count_projects(p_todos):
    """ Returns a case-insensitively sorted dictionary of project counts. """
    counts = Counter()
    for todo in p_todos:
        for project in todo.projects():
            counts[project] += 1

    return dict(sorted(counts.items(), key=lambda item: item[0].lower()))
```
* Usa `collections.Counter` sobre `todo.projects()` (que retorna um `set`, evitando contar o mesmo `+projeto` duas vezes na mesma tarefa caso ele apareça repetido na linha) e ordena de forma alfabética *case-insensitive*, seguindo o mesmo padrão usado em `ListProjectCommand`.

#### C. Cálculo Principal (`calculate_stats` — linhas 73-93)
```python
def calculate_stats(p_todolist, p_reference_date=None):
    reference_date = p_reference_date or date.today()
    todos = p_todolist.todos()

    total = len(todos)
    completed = sum(1 for todo in todos if todo.is_completed())
    overdue = sum(1 for todo in todos if _is_overdue(todo, reference_date))

    return {
        'total': total,
        'completed': completed,
        'pending': total - completed,
        'overdue': overdue,
        'projects': _count_projects(todos),
    }
```
Recebe qualquer `TodoList` (e opcionalmente `p_reference_date` para testes), não realiza I/O nem imprime nada na tela, e devolve um dicionário estruturado com as 5 métricas exigidas.

#### D. Formatação da Saída (`format_stats` — linhas 96-117)
```python
def format_stats(p_stats, p_lang=DEFAULT_LANG):
    labels = LABELS.get(p_lang, LABELS['en'])
    ...
    projects = p_stats.get('projects', {})
    if projects:
        lines.append("")
        lines.append(labels['projects_header'])
        for project, count in projects.items():
            lines.append(labels['project_item'].format(project, count))

    return lines
```
* Se um código de idioma desconhecido for passado, `LABELS.get(p_lang, LABELS['en'])` aplica *fallback* seguro para inglês.
* Se não houver nenhum projeto cadastrado (`projects` vazio), a seção `"Tasks by project:"` é omitida automaticamente em vez de imprimir um cabeçalho vazio.

#### E. Classe do Subcomando (`StatsCommand(Command)` — linhas 120-147)
```python
    def execute(self):
        if not super().execute():
            return False

        stats = calculate_stats(self.todolist)
        for line in format_stats(stats, DEFAULT_LANG):
            self.out(line)
        return True
```
* **`super().execute()`:** Reaproveita o comportamento padrão da classe base [`Command`](file:///c:/Users/lucas/OneDrive/Documentos/GitHub/topydo/topydo/lib/Command.py#L59-L68), que intercepta automaticamente o argumento `"help"` (`stats help` ou `help stats`), imprime `usage()` + `help()` via `self.error()` e retorna `False`.
* **Por que o `for line in ...: self.out(line)`?** Na CLI real do `topydo` (`CLIApplicationBase.output()`), quando `output()` recebe uma lista (`list`), ele assume que os itens são objetos `TopydoString` com atributo `.data`, causando `AttributeError: 'str' object has no attribute 'data'` se passarmos uma lista de `str`. Iterar e chamar `self.out(line)` para cada string individual resolve o problema tanto na CLI quanto no Modo Colunas e nos testes unitários.
* **`usage()` e `help()`:** Retornam os textos do dicionário `LABELS` para integração com o comando `help stats`.

---

### 3.2. [`topydo/Commands.py`](file:///c:/Users/lucas/OneDrive/Documentos/GitHub/topydo/topydo/Commands.py#L26-L75)

Na linha 47, dentro do dicionário `SUBCOMMAND_MAP`, adicionamos:
```python
    'sort': 'SortCommand',
    'stats': 'StatsCommand',
    'tag': 'TagCommand',
```
A função `get_subcommand()` / `import_subcommand()` usa esse mapa para montar dinamicamente o caminho `topydo.commands.<Classe>` (`topydo.commands.StatsCommand`) e importar a classe `StatsCommand`. Por esse único registro centralizado, o comando passa a funcionar tanto na linha de comando normal quanto no modo prompt e no rodapé `topydo> ` do Modo Colunas.

---

### 3.3. [`topydo/ui/CLIApplicationBase.py`](file:///c:/Users/lucas/OneDrive/Documentos/GitHub/topydo/topydo/ui/CLIApplicationBase.py#L30-L53)

Foram feitas duas adições pontuais:
1. **Linha 30 — `READ_ONLY_COMMANDS`:**
   ```python
   READ_ONLY_COMMANDS = ('list', 'listcontext', 'listproject', 'stats')
   ```
   A classe base `Command.name()` (em [`topydo/lib/Command.py`](file:///c:/Users/lucas/OneDrive/Documentos/GitHub/topydo/topydo/lib/Command.py#L88-L91)) remove o sufixo `'Command'` e converte para minúsculas (`StatsCommand` -> `'stats'`). Ao constar em `READ_ONLY_COMMANDS`, `CLIApplicationBase.is_read_only(StatsCommand)` retorna `True` e o método `_backup()` (linhas 250-257) **não grava arquivos de backup de desfazer (`ChangeSet`)** ao apenas consultar estatísticas.
2. **Linha 49 — `GENERIC_HELP`:**
   Inclusão de `* stats` na listagem alfabética exibida ao executar `topydo help`.

---

### 3.4. [`test/test_stats_command.py`](file:///c:/Users/lucas/OneDrive/Documentos/GitHub/topydo/test/test_stats_command.py)

Herda de `CommandTest` (`test/command_testcase.py`), que fornece `self.out` e `self.error` com captura automática em `self.output` e `self.errors`, isolando os testes do terminal e do sistema de arquivos. Foram implementados **8 testes unitários** sem alterar nenhum teste existente do projeto:

| Teste | Linha(s) | O que Valida |
| :--- | :--- | :--- |
| `test_stats_empty_list` | 38-49 | Lista vazia (`TodoList([])`): retorna `True`, zera todas as métricas e omite `"Tasks by project:"`. |
| `test_calculate_stats_metrics` | 51-69 | Cálculo com `ref_date = date(2026, 11, 5)`: garante que concluída com `due:` no passado **não** entra em `overdue`, tarefa com `due:` igual a hoje **não** entra em `overdue` (`due < reference_date`), e soma múltiplos projetos corretamente. |
| `test_stats_invalid_due_dates` | 71-87 | Datas inválidas (`due:not-a-date`, `due:2026-99-99`, `due:` vazio): garante tolerância a falhas sem exceção e `overdue == 0`. |
| `test_stats_execution_with_tasks` | 89-109 | Execução ponta a ponta do comando `StatsCommand([], ...)` verificando saída formatada e ausência de erros em `self.errors`. |
| `test_stats_help` | 111-118 | Passagem do argumento `["help"]`: retorna `False` e imprime `"Synopsis: stats"` e a descrição em `self.errors`. |
| `test_format_stats_portuguese` | 120-138 | Chamada direta de `format_stats(..., p_lang='pt')` validando todos os rótulos traduzidos. |
| `test_format_stats_invalid_language_fallback` | 140-153 | Passagem de `p_lang='invalid_lang'`: valida o retorno automático para os rótulos em inglês. |
| `test_stats_subcommand_registration` | 155-160 | Verifica que `get_subcommand(["stats"])` retorna `StatsCommand` e que `CLIApplicationBase.is_read_only(StatsCommand)` é `True`. |

---

## 4. Guia Rápido de Respostas para Perguntas da Apresentação

1. **Vocês criaram alguma tag nova para marcar ou contar as atividades concluídas?**  
   **Não.** Reutilizamos o próprio padrão *todo.txt* (prefixo `x ` no início da linha), já interpretado pelo `TodoParser.parse_line()` e exposto por `todo.is_completed()` no `topydo`.

2. **Por que precisaram usar a flag `-a` na demonstração?**  
   Porque o `topydo` arquiva automaticamente tarefas concluídas para `done.txt` via `ArchiveCommand` após um `do`. A flag `-a` também já existia no `topydo` (`CLIApplicationBase`) e apenas desativa esse arquivamento automático para que as tarefas concluídas continuem visíveis no `todo.txt` e sejam somadas pelo `stats`.

3. **Por que a soma das tarefas por projeto pode ser diferente do `Total tasks`?**  
   Porque no padrão *todo.txt* a tag `+projeto` é opcional. Tarefas sem `+projeto` entram em `Total tasks` e `Pending`/`Completed`, mas não pertencem a nenhum projeto (e tarefas com dois projetos entram na contagem de ambos).

4. **Por que implementaram `_is_overdue()` em `StatsCommand.py` se `Todo` já tem `is_overdue()`?**  
   Para desacoplar o cálculo de `date.today()` através do parâmetro opcional `p_reference_date`, tornando os testes unitários reproduzíveis em qualquer data sem depender do relógio da máquina.

5. **Por que o comando `stats` precisou ser adicionado em `READ_ONLY_COMMANDS`?**  
   Para impedir que o `CLIApplicationBase` crie snapshots de backup (`ChangeSet`) no disco toda vez que o usuário apenas consulta as estatísticas.
