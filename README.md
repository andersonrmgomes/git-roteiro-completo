# 📘 Roteiro Prático de Git e GitHub
### Fluxo Completo — do Repositório Local ao Remoto

---

## 🧩 Etapa 1 — Criar o Repositório Local

```bash
# Inicializar um repositório Git
git init

# Criar um arquivo de exemplo
echo "# Meu Projeto" > README.md

# Mostrar o status (arquivo ainda não rastreado - untracked)
git status

# Adicionar o arquivo ao Git
git add README.md

# Mostrar o status novamente (arquivo agora está staged)
git status

# Fazer o primeiro commit (-m permite adicionar uma mensagem)
git commit -m "README inicial"
```

---

## 🧱 Etapa 2 — Adicionar Novos Arquivos

```bash
echo "<h1>Um título</h1>" > index.html
echo "console.log('Olá mundo')" > script.js
git status
git add .
git status
git commit -m "Adiciona arquivos index.html e script.js"
```

---

## ✏️ Etapa 3 — Realizar Alterações e Novos Commits

```bash
echo "Nova linha adicionada" >> README.md
git add README.md
git commit -m "Atualização README"

echo "<p>Nova informação adicionada</p>" >> index.html
git add index.html
git commit -m "Atualização index.html, adicionando mais informações"
```

---

## 🧰 Etapa 4 — Restaurar e Verificar Histórico

```bash
git diff
git restore index.html
git log
git log --oneline
git log --oneline --graph --all
```

---

## 🕓 Etapa 5 — Voltar no Tempo (somente demonstração)

```bash
git checkout <6_primeiros_caracteres_do_commit>
git checkout main
# ⚠️ Não executar
git reset --hard <hash_do_commit>
```

---

## 🌐 Etapa 6 — Configurar Usuário e Repositório Remoto

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seuemail@example.com"
git remote add origin https://github.com/seuusuario/meu-projeto.git
git branch
git branch -M main
git push -u origin main
```

---

## 🔄 Etapa 7 — Atualizar, Clonar e Sincronizar

```bash
echo "<p>Mais um parágrafo</p>" >> index.html
git add index.html
git commit -m "Atualização index.html, adicionando mais um parágrafo"
git push origin main

# Simular nova máquina
git clone https://github.com/seuusuario/meu-projeto.git
cd meu-projeto
echo "<footer>Rodapé do site</footer>" >> index.html
git add index.html
git commit -m "Atualização arquivo html após clone"
git push origin main
```

---

## ⬇️ Etapa 8 — Trazer Alterações do GitHub

```bash
git pull
git fetch
git log HEAD..origin/main --oneline
git diff HEAD..origin/main
git merge origin/main
```

---

## ⏪ Etapa 9 — Voltar Versões e Corrigir Commits

```bash
git reset --hard HEAD~1
git push --force origin main
```

> ⚠️ **Atenção:** `--force` sobrescreve o histórico remoto.  
> Em projetos colaborativos, **crie uma nova branch** em vez de forçar o push.

---

## 👤 Etapa 10 — Gerenciar Configurações do Usuário

```bash
git config --global --list
git config --global --unset user.name
git config --global --unset user.email
```

---

## 🧭 Etapa 11 — Comandos Resumo e de Consulta

| Ação | Comando |
|------|----------|
| Ver histórico completo | `git log --all` |
| Ver histórico simplificado | `git log --oneline` |
| Voltar apenas para visualizar versão antiga | `git checkout <hash>` |
| Voltar para versão principal | `git checkout main` |
| Reset suave (mantém arquivos staged) | `git reset --soft <hash>` |
| Reset misto (mantém alterações, mas unstaged) | `git reset --mixed <hash>` |
| Reset total (descarta tudo após o commit) | `git reset --hard <hash>` |
| Reverter um commit criando outro | `git revert <hash>` |
| Forçar envio de histórico reescrito | `git push origin main --force` |
| Alterar URL remota | `git remote set-url origin <novo-url>` |
| Remover link remoto | `git remote remove origin` |

---

## 🧠 Dica Final

> Antes de qualquer comando de **commit**, **restore** ou **reset**,  
> sempre execute:
>
> ```bash
> git status
> ```
>
> para entender o estado atual do seu repositório.
