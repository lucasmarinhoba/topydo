# Cola de Comandos — Demonstração ao Vivo (`topydo stats`)

---

## 1. Preparação do Ambiente (PowerShell → WSL Ubuntu)

No **PowerShell** do Windows:
```powershell
wsl -d Ubuntu
```

No terminal do **Ubuntu**:
```bash
cd "/mnt/c/Users/lucas/OneDrive/Documentos/GitHub/topydo"
source .venv/bin/activate
```

*(Opcional — antes de começar a demo, para garantir a base limpa de 6 tarefas)*:
```bash
git checkout -- meus_teste_topydo/todo.txt
```

Iniciar o **Modo Colunas** com auto-arquivamento desativado (`-a`):
```bash
python -m topydo.ui.UILoader -a -t meus_teste_topydo/todo.txt columns
```

---

## 2. Comandos dentro do Modo Colunas

> Aperte **`:`**, cole o comando (sem `:` no início) e dê **Enter**. Aperte **`Esc`** para fechar popups (`stats`, `ls -x`).

### Ato 1 — Estatísticas iniciais
```text
stats
```
*(Mostra `Total: 6 | Completed: 1 | Pending: 5 | Overdue: 2`, enquanto na coluna aparecem 4 visíveis).*

---

### Ato 2 — Adicionar tarefa atrasada (+novo projeto) e conferir `stats`
```text
add (A) Entregar slides finais +Apresentacao @faculdade due:2026-10-01
```
```text
stats
```
*(Mostra `Total: 7 | Completed: 1 | Pending: 6 | Overdue: 3` e `+Apresentacao: 1`).*

---

### Ato 3 — Alterar prioridade ao vivo
```text
pri 4 A
```

---

### Ato 4 — Concluir todas as tarefas visíveis (deixa as colunas vazias)
```text
do 1 2 3 4 7
```
*(Ou navegue com `j`/`k` e aperte **`x`** nas 5 tarefas visíveis).*

---

### Ato 5 — Gran Finale (Tarefa oculta `h:1`)

1. Conferir `stats` com a tela aparentemente vazia *(mostra `Pending: 1`)*:
```text
stats
```

2. Listar todas as tarefas, incluindo ocultas *(mostra `6: Rascunho oculto de melhorias futuras h:1`)*:
```text
ls -x
```

3. Remover a tag oculta `h:1` *(a tarefa aparece imediatamente na coluna!)*:
```text
tag 6 h
```

4. Concluir a tarefa revelada *(ou apertar **`x`** sobre ela)*:
```text
do 6
```

5. Conferir `stats` final *(encerra com `Total: 7 | Completed: 7 | Pending: 0 | Overdue: 0`)*:
```text
stats
```

---

## 3. Extras / Bônus (Opcional)

* **Adicionar tarefa para hoje (`Due today`) no Modo Colunas:**
  ```text
  add (A) Apresentar projeto topydo na aula +Faculdade @apresentacao due:tod
  ```

* **Sair do Modo Colunas:**
  Aperte **`q`** (ou `:` → `quit`).

* **Executar `stats` direto na CLI (fora das colunas):**
  ```bash
  python -m topydo.ui.UILoader -t meus_teste_topydo/todo.txt stats
  ```

* **Executar os 8 testes unitários (fora das colunas):**
  ```bash
  pytest test/test_stats_command.py -v
  ```
