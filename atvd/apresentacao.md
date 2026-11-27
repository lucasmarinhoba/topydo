---
marp: true
theme: default
paginate: true
header: "Topydo — Filosofia, Arquitetura e Subcomando `stats` | Atividade 04"
footer: "Tópicos Avançados em Ciência da Computação — Prof. Andrei Formiga"
---

# 📊 Topydo & Novo Subcomando `stats`
## Manutenção em Software Livre e Engenharia de Software com IA

**Projeto:** [topydo](https://github.com/topydo/topydo) (Python / padrão *todo.txt*)  
**Fork do Trabalho:** [lucasmarinhoba/topydo](https://github.com/lucasmarinhoba/topydo)  
**Grupo:** Guilherme Peixoto Gurgel, João Pedro Figueiredo Chaves, Lucas Marinho Basilio de Sousa, Yuri Silva Bezerra de Lima  
**Disciplina:** Tópicos Avançados em Ciência da Computação — Prof. Andrei Formiga  

---

## 🧩 1. O que é o `topydo` e a Filosofia *todo.txt*

* **Software Livre em Python (GPLv3):** Gerenciador de tarefas leve, extensível e focado em produtividade via terminal.
* **Padrão `todo.txt` (Texto Puro):**
  * Sem banco de dados binário ou proprietário — toda a base cabe em um arquivo `.txt`.
  * **Legível por humanos** em qualquer editor de texto e **versionável** com Git.
  * Portável entre sistemas e ferramentas.
* **Três Modos de Operação:**
  1. **CLI Tradicional:** Comandos pontuais no shell (`topydo ls`, `topydo add`, `topydo stats`).
  2. **Prompt Interativo:** Shell contínuo (`topydo prompt`) com histórico e autocompletar.
  3. **Modo Colunas (TUI):** Painel visual estilo Kanban no terminal com `urwid` e atualização em tempo real via `watchdog` (ao editar o arquivo em outro terminal, as colunas atualizam sozinhas).

> 🗣️ **O que falar:** *"Antes de mostrar o que criamos, vale entender o topydo: ele segue a filosofia todo.txt, onde todo o banco de dados é texto puro. Mesmo sendo texto simples, ele entrega uma interface avançada em colunas com atualização automática em tempo real."*

---

## 🔬 2. Anatomia de uma Tarefa no `topydo`

Cada linha do arquivo `todo.txt` carrega metadados estruturados de forma legível:

```text
x 2026-11-18 (A) 2026-11-01 Entregar relatório +Faculdade @computador due:2026-11-10 id:1
```

* **`x YYYY-MM-DD`:** Marca a tarefa como concluída e registra a data de conclusão.
* **`(A)`, `(B)`, `(C)`:** Níveis de prioridade (de A até Z).
* **`+Projeto`:** Agrupamento temático / projeto (ex.: `+Faculdade`, `+Trabalho`, `+Pessoal`).
* **`@Contexto`:** Local, ferramenta ou situação de execução (ex.: `@computador`, `@financas`).
* **Tags estendidas (`chave:valor`) nativas do `topydo`:**
  * `due:YYYY-MM-DD`: Data de vencimento (aceita datas relativas como `tod`, `tom`, `1w`).
  * `t:YYYY-MM-DD`: Data de início (*threshold*) — oculta a tarefa até chegar a data.
  * `rec:1w` / `rec:1m`: Recorrência automática ao concluir.
  * `id:N` e `p:N`: Grafo de dependências entre tarefas pai e subtarefas.
  * `h:1`: Marcação de **tarefa oculta** (*hidden*) para rascunhos internos.

---

## ⚙️ 3. Mecanismos Internos Importantes do `topydo`

Para compreender como o sistema se comporta ao vivo, dois conceitos internos são essenciais:

### A. Auto-Arquivamento (`done.txt`) vs. Flag `-a`
* Por padrão, ao concluir uma tarefa (`do`), o `topydo` marca com `x` e a **remove do `todo.txt`**, arquivando-a em `done.txt` para manter a lista limpa.
* Ao iniciar com a flag **`-a`** (*do not archive*), as tarefas concluídas permanecem no `todo.txt`, permitindo contabilizá-las continuamente no `stats`.

### B. Filtros Automáticos do Modo Colunas
Por padrão, cada coluna aplica 3 filtros internos sobre a lista bruta:
1. **`RelevanceFilter`:** Oculta tarefas já concluídas (`x`) e tarefas futuras (`t:` maior que hoje).
2. **`DependencyFilter`:** Oculta tarefas pai (`id:N`) enquanto existirem subtarefas (`p:N`) pendentes.
3. **`HiddenTagFilter`:** Oculta tarefas com a tag **`h:1`** da visualização padrão (só visíveis via `ls -x`).

---

## 🔍 4. O Problema e a Motivação do `topydo stats`

* O `topydo` possuía filtros e exportadores (`ls -f json`, `ical`, `dot`), mas **nenhum resumo quantitativo**.
* **Limitações identificadas na Atividade 03:**
  * O comando nativo `lsprj` exibe apenas os *nomes* dos projetos (sem quantidade de tarefas).
  * Não havia comando para responder rapidamente: *"Quantas tarefas estão concluídas?"*, *"Quantas estão atrasadas?"*, *"Qual o peso de cada projeto?"*.
* **Solução Planejada e Implementada:** Criar o subcomando **`topydo stats`** seguindo rigorosamente a arquitetura original de comandos do projeto.

---

## 🚀 5. A Nova Funcionalidade (`topydo stats`) e Visão Geral do Código

### Saída Padronizada do Comando
```text
Todo List Statistics:
  Total tasks: 6
  Completed:   1
  Pending:     5
  Overdue:     2

Tasks by project:
  +Faculdade: 3
  +Pessoal: 1
  +Trabalho: 1
```

### Arquivos Criados e Modificados (Apenas 4 arquivos)
| Arquivo | O que foi feito |
| :--- | :--- |
| [`StatsCommand.py`](file:///c:/Users/lucas/OneDrive/Documentos/GitHub/topydo/topydo/commands/StatsCommand.py) | **(Novo)** Lógica de cálculo, formatação de texto e classe do comando `stats`. |
| [`Commands.py`](file:///c:/Users/lucas/OneDrive/Documentos/GitHub/topydo/topydo/Commands.py#L47) | **(Editado)** Registra `'stats': 'StatsCommand'` no roteador `SUBCOMMAND_MAP`. |
| [`CLIApplicationBase.py`](file:///c:/Users/lucas/OneDrive/Documentos/GitHub/topydo/topydo/ui/CLIApplicationBase.py#L30-L49) | **(Editado)** Marca `stats` como somente leitura e adiciona no `help`. |
| [`test_stats_command.py`](file:///c:/Users/lucas/OneDrive/Documentos/GitHub/topydo/test/test_stats_command.py) | **(Novo)** 8 testes unitários (sem alterar nenhum teste original). |

> 💡 **Destaque:** **Não criamos nenhuma tag nova** — reutilizamos as APIs e marcações nativas que o `topydo` já possui.

---

## 🧠 6. Código: [`StatsCommand.py`](file:///c:/Users/lucas/OneDrive/Documentos/GitHub/topydo/topydo/commands/StatsCommand.py) (Parte 1 — Constantes e Cálculo)

Seguindo o `CONTRIBUTING.md`, separamos o código em **funções curtas e puras** (uma responsabilidade cada):

1. **`DEFAULT_LANG` e `LABELS` (linhas 26–51):**
   * **O que faz:** Centraliza os textos da saída e da ajuda em um dicionário (`'en'` padrão e `'pt'`), facilitando tradução sem mexer na lógica.
2. **`_is_overdue(p_todo, p_reference_date)` (linhas 54–60):**
   * **O que faz:** Verifica se uma tarefa **pendente** está atrasada (`due < p_reference_date`).
   * **O que usa:** `p_todo.is_completed()` (ignora concluídas) e `p_todo.due_date()` (que já trata datas inválidas retornando `None` sem dar erro). Recebe `p_reference_date` para os testes não dependerem do relógio do sistema.
3. **`_count_projects(p_todos)` (linhas 63–70):**
   * **O que faz:** Conta quantas tarefas cada projeto (`+projeto`) possui e ordena de A–Z ignorando maiúsculas/minúsculas.
   * **O que usa:** `collections.Counter` e `todo.projects()` (retorna um `set`, evitando contar o mesmo projeto duas vezes na mesma tarefa).
4. **`calculate_stats(p_todolist, p_reference_date=None)` (linhas 73–93):**
   * **O que faz:** Função central de cálculo. Percorre as tarefas e devolve um dicionário com `total`, `completed`, `pending`, `overdue` e `projects`.
   * **O que usa:** `p_todolist.todos()`, `todo.is_completed()`, `_is_overdue()` e `_count_projects()`.

> 🗣️ **O que falar:** *"Separamos o cálculo da impressão na tela. Cada função faz uma coisa só: `_is_overdue` vê prazo vencido sem quebrar com datas erradas, `_count_projects` agrupa os projetos, e `calculate_stats` junta tudo num dicionário."*

---

## 🧩 7. Código: [`StatsCommand.py`](file:///c:/Users/lucas/OneDrive/Documentos/GitHub/topydo/topydo/commands/StatsCommand.py) (Parte 2 — Formatação e Classe `StatsCommand`)

5. **`format_stats(p_stats, p_lang=DEFAULT_LANG)` (linhas 96–117):**
   * **O que faz:** Transforma o dicionário numérico em uma lista de linhas prontas para exibir no terminal.
   * **O que usa:** `LABELS.get(p_lang, LABELS['en'])` (se vier um idioma desconhecido, faz *fallback* seguro para inglês) e só monta a seção `Tasks by project:` se houver projetos.

6. **Classe `StatsCommand(Command)` (linhas 120–147):**
   * **O que usa:** Herda da classe base [`Command`](file:///c:/Users/lucas/OneDrive/Documentos/GitHub/topydo/topydo/lib/Command.py#L26) do `topydo` (que já traz `self.todolist`, `self.args`, `self.out` e `self.error`).
   * **`__init__(...)`:** Recebe argumentos, a `TodoList` em memória e as funções de saída (`p_out`, `p_err`, `p_prompt`) e repassa para `super().__init__(...)`.
   * **`execute()`:** Chama `super().execute()` (que já intercepta `stats help` automaticamente), chama `calculate_stats(self.todolist)` e envia cada linha de `format_stats(...)` usando **`self.out(line)` um por um** *(necessário porque a CLI espera objetos `TopydoString` se receber uma lista inteira)*.
   * **`usage()` e `help()`:** Retornam a sinopse e a descrição do comando a partir de `LABELS`.

> 🗣️ **O que falar:** *"A classe `StatsCommand` só faz a ponte com o usuário: chama o cálculo, pega o texto formatado e manda linha por linha para a saída, funcionando igual na CLI e nas colunas."*

---

## 🔌 8. Código: Integração no `topydo` e Contagem de Concluídas

### Como o comando é encontrado e protegido
* **[`topydo/Commands.py`](file:///c:/Users/lucas/OneDrive/Documentos/GitHub/topydo/topydo/Commands.py#L47) (`SUBCOMMAND_MAP`):** Adicionamos `'stats': 'StatsCommand'`. A função `get_subcommand()` importa o módulo dinamicamente — com essa única linha, `stats` funciona na **CLI**, no **Prompt** e no **Modo Colunas**.
* **[`topydo/ui/CLIApplicationBase.py`](file:///c:/Users/lucas/OneDrive/Documentos/GitHub/topydo/topydo/ui/CLIApplicationBase.py#L30-L49):**
  * Adicionado `'stats'` em **`READ_ONLY_COMMANDS`**: como `Command.name()` retorna `'stats'`, o `_backup()` entende que é só leitura e **não cria arquivos de backup** desnecessários.
  * Adicionado `* stats` em **`GENERIC_HELP`**: lista o comando no `topydo help`.

### Como contamos as tarefas concluídas (sem criar nenhuma tag nova)
```text
Prefixo "x " no todo.txt  ──▶  TodoParser.parse_line()  ──▶  todo.is_completed() == True  ──▶  calculate_stats()
```
* **Reuso 100% nativo:** No padrão *todo.txt*, concluídas começam com `x `. O parser e `todo.is_completed()` já existem no `topydo` — apenas somamos em `calculate_stats` (`pending = total - completed`).
* **E a flag `-a`?** Já existe no `topydo`: evita que o `ArchiveCommand` mova as concluídas para `done.txt`, mantendo-as no `todo.txt` para o `stats` contar.

> 🗣️ **O que falar:** *"Não inventamos nenhuma tag nova. O próprio topydo já lê o prefixo `x ` pelo `TodoParser` e expõe `is_completed()`. Nós só conectamos isso ao `calculate_stats` e plugamos o comando no roteador."*

---

## 🧪 9. Qualidade e Testes Automatizados (`pytest`)

* **Zero Regressão na Linha de Base:** Todos os **825 testes originais** do repositório permanecem passando no ambiente Linux/WSL.
* **Nova Suíte em [`test/test_stats_command.py`](file:///c:/Users/lucas/OneDrive/Documentos/GitHub/topydo/test/test_stats_command.py) (8/8 aprovados):**
  1. `test_stats_empty_list` — lista vazia (`Total tasks: 0`, `Projects: none`);
  2. `test_calculate_stats_metrics` — total, concluídas, pendentes, atrasadas e projetos (com data fixa);
  3. `test_stats_invalid_due_dates` — tolerância a datas malformadas sem lançar exceções;
  4. `test_stats_execution_with_tasks` — execução ponta a ponta e ordenação case-insensitive;
  5. `test_stats_help` — saída de ajuda `stats help`;
  6. `test_format_stats_portuguese` — formatação com `lang='pt'`;
  7. `test_format_stats_invalid_language_fallback` — fallback seguro para inglês;
  8. `test_stats_subcommand_registration` — validação do roteador `get_subcommand` e `is_read_only`.

---

## 🖥️ 10. Preparação da Demo ao Vivo (Modo Colunas no WSL)

O modo colunas usa `urwid` (POSIX/ANSI), executado via **WSL 2 (Ubuntu)**:

### Passo 0 — Abrir o terminal Ubuntu correto no PowerShell:
> ⚠️ Digite sempre `wsl -d Ubuntu` (se digitar só `wsl`, pode cair na distro padrão `docker-desktop` em `/mnt/host/c/` onde o `.venv` não existe).
```powershell
wsl -d Ubuntu
```

### Passo 1 — Entrar no projeto e iniciar o Modo Colunas com `-a`:
```bash
cd "/mnt/c/Users/lucas/OneDrive/Documentos/GitHub/topydo"
source .venv/bin/activate
python -m topydo.ui.UILoader -a -t meus_teste_topydo/todo.txt columns
```

### Como operar os comandos dentro do Modo Colunas:
* **Navegação:** Setas ou `j`/`k` (vertical) e `h`/`l` (entre colunas) | **`x`**: conclui tarefa | **`q`**: sai.
* **Rodapé de comandos:** Pressione **`:`** para abrir `topydo> ` e digite o comando **sem repetir o `:`**.
* **Popups de saída (`stats`, `ls -x`):** Pressione **`Esc`** ou **`Enter`** para fechar o console e voltar às colunas.

---

## 🎬 11. Demo — Ato 1: Visão Inicial e Primeiro `stats`

O arquivo limpo [`meus_teste_topydo/todo.txt`](file:///c:/Users/lucas/OneDrive/Documentos/GitHub/topydo/meus_teste_topydo/todo.txt) começa com **6 tarefas**:
* Coluna **"All tasks"**: exibe **4 tarefas visíveis**.
* Coluna **"Overdue tasks"**: exibe **2 tarefas atrasadas** (`due:2026-11-10` e `due:2026-11-05`).

### No rodapé das colunas, pressione `:` e execute:
```text
topydo> stats
```

### Saída exibida no popup:
```text
Todo List Statistics:
  Total tasks: 6
  Completed:   1
  Pending:     5
  Overdue:     2

Tasks by project:
  +Faculdade: 3
  +Pessoal: 1
  +Trabalho: 1
```

> 🗣️ **O que destacar:** *"Reparem em duas curiosidades: (1) A soma dos projetos dá 5 porque uma tarefa não tem `+projeto` (no todo.txt é opcional); (2) O `stats` acusa **5 pendentes**, mas na coluna só vemos **4**. Guardem esse detalhe para o final!"*

*(Pressione `Esc` para voltar às colunas).*

---

## 🎬 12. Demo — Ato 2: Adicionando Tarefa Atrasada (+Novo Projeto)

### No rodapé das colunas, pressione `:` e execute:
```text
topydo> add (A) Entregar slides finais +Apresentacao @faculdade due:2026-10-01
```

* O cartão aparece **imediatamente** tanto na coluna **"All tasks"** quanto na coluna **"Overdue tasks"**.

### Consulte as estatísticas novamente (`:` → `stats` → Enter):
```text
Todo List Statistics:
  Total tasks: 7
  Completed:   1
  Pending:     6
  Overdue:     3

Tasks by project:
  +Apresentacao: 1
  +Faculdade: 3
  +Pessoal: 1
  +Trabalho: 1
```

* **Total** subiu para `7`, **Pending** para `6`, **Overdue** para `3`, e **`+Apresentacao: 1`** surgiu automaticamente em ordem alfabética!

*(Pressione `Esc` para voltar às colunas).*

---

## 🎬 13. Demo — Ato 3: Alterando Prioridades e Navegando

Além de consultar estatísticas, todos os comandos do `topydo` funcionam no rodapé do modo colunas e refletem na hora:

### No rodapé, pressione `:` e eleve a prioridade da tarefa 4 para `(A)`:
```text
topydo> pri 4 A
```

* A tarefa **`Revisar documentação técnica +Trabalho`** recebe prioridade `(A)` e se reposiciona no topo da coluna de acordo com a ordenação visual.

---

## 🎬 14. Demo — Ato 4: Concluindo Todas as Tarefas Visíveis

Agora vamos limpar todas as tarefas visíveis na tela!

### Escolha uma das duas formas nas colunas:
* **Pelo atalho de teclado:** Selecione cada uma das **5 tarefas visíveis** na coluna `"All tasks"` usando `j`/`k` e pressione **`x`** em cada uma.
* **Ou pelo rodapé em um só comando** (`:` → Enter):
  ```text
  topydo> do 1 2 3 4 7
  ```

### Resultado Visual na Tela:
* Todas as colunas (**"All tasks"**, **"Due today"** e **"Overdue tasks"**) ficam **100% vazias**!

> 🗣️ **O que falar:** *"Olhando para a interface visual, parece que finalizamos 100% do nosso trabalho do dia, certo? Vamos confirmar no `stats`!"*

---

## 🕵️ 15. Demo — Ato 5 (Gran Finale): O Mistério da Tarefa Oculta (`h:1`)

Com a tela aparentemente vazia, pressione **`:`** e execute:
```text
topydo> stats
```

### Saída surpreendente no popup:
```text
Todo List Statistics:
  Total tasks: 7
  Completed:   6
  Pending:     1
  Overdue:     0
```

* **Por que ainda existe `Pending: 1` se a tela está vazia?** Porque há uma tarefa marcada com a tag **`h:1`** (*hidden*), ocultada automaticamente pelo `HiddenTagFilter` das colunas! *(Pressione `Esc` para fechar o popup).*

### Vamos revelar e concluir essa tarefa oculta ao vivo:
1. **Prove onde ela está** listando inclusive tarefas ocultas/concluídas (`:` → Enter → `Esc`):
   ```text
   topydo> ls -x
   ```
   *(Mostra a linha `6: Rascunho oculto de melhorias futuras h:1`)*.
2. **Remova a tag de ocultação `h:1`** pelo rodapé (`:` → Enter → `Esc`):
   ```text
   topydo> tag 6 h
   ```
   *(A tarefa aparece **instantaneamente** na coluna `"All tasks"` que estava vazia!)*.
3. **Conclua a tarefa** apertando **`x`** sobre ela e rode `:` → `stats`:
   * Resultado final: **`Total tasks: 7 | Completed: 7 | Pending: 0 | Overdue: 0`**!

---

## 🤖 16. Desafios Superados e Experiência com IA

### Principais Desafios Técnicos Descobertos e Resolvidos
1. **Integração com `TopydoString` na CLI:** O `output()` esperava objetos `TopydoString` quando recebia listas; corrigimos iterando linha por linha no `StatsCommand.py`.
2. **Comportamento do Auto-Archive:** Compreendemos que `do` arquiva no `done.txt` por padrão e documentamos a flag `-a` para manter estatísticas históricas em `todo.txt`.
3. **Sintaxe do Modo Colunas & Ambiente:** Identificamos que o rodapé `topydo> ` dispensa o `:` extra e que o `urwid` requer Linux/WSL (`wsl -d Ubuntu`).

### Experiência de *Pair Programming* com Agente de IA
* **Ganhos:** Leitura rápida de código legado, separação limpa entre negócio e formatação, criação de suíte determinística de 8 testes e agilidade na depuração.
* **Papel Humano:** Validar cenários reais no modo colunas, identificar divergências visuais (`lsprj`, `sort`, tarefas ocultas/bloqueadas) e orientar as decisões arquiteturais.

---

## 🏁 17. Conclusão

* ✅ Subcomando **`topydo stats`** entregue seguindo os padrões e estilo do projeto original.
* ✅ Arquitetura testável com cálculo desacoplado da formatação e suporte multilíngue (`en`/`pt`).
* ✅ **825 testes originais** intactos + **8 novos testes unitários** 100% aprovados.
* ✅ Compatibilidade total validada via **CLI** e ao vivo no **Modo Colunas**.

**Obrigado pela atenção! Perguntas?**
