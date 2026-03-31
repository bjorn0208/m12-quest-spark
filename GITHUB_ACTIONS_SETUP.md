# 📋 Guia: Conectar Bjorn0208 ao GitHub Actions

Seu repositório local está pronto! Aqui está como conectálo ao GitHub:

## 1️⃣ Criar um Repositório no GitHub

1. Acesse [github.com](https://github.com)
2. Faça login com sua conta **Bjorn0208**
3. Clique no botão **+** → **New repository**
4. Configure:
   - **Repository name**: `m12-quest-spark`
   - **Description**: Quest Spark - Gamified Lead Management
   - **Visibility**: Public (recomendado para projetos abertos)
   - **Initialize**: Deixe sem selecionar (já temos commits locais)
5. Clique em **Create repository**

## 2️⃣ Conectar Repositório Local ao GitHub

Após criar o repositório, você verá instruções. Execute no terminal:

```powershell
cd C:\Users\Notebook\Downloads\m12-quest-spark-main
git branch -M main
git remote add origin https://github.com/Bjorn0208/m12-quest-spark.git
git push -u origin main
```

**Nota**: Você pode precisar de um **Personal Access Token** se não tiver SSH configurado.

### Opção A: Personal Access Token (Recomendado)

1. No GitHub, vá para [settings/tokens](https://github.com/settings/tokens)
2. Clique em **Generate new token** → **Generate new token (classic)**
3. Configure:
   - **Token name**: `quest-spark-ci`
   - **Expiration**: 90 dias
   - **Scopes**: Selecione `repo` (acesso completo a repositórios públicos e privados)
4. Clique em **Generate token**
5. **Copie** o token (você não verá novamente!)
6. Use o token como senha quando o git solicitar:

```powershell
git push -u origin main
# Username: Bjorn0208
# Password: [cole seu token aqui]
```

### Opção B: SSH (Configuração única)

1. Gere uma chave SSH:
```powershell
ssh-keygen -t ed25519 -C "bjorn0208@github.com"
```

2. Adicione a chave ao GitHub:
   - Copie o conteúdo de `~/.ssh/id_ed25519.pub`
   - Vá para GitHub → Settings → SSH and GPG keys → New SSH key
   - Cole a chave

3. Use a URL SSH:
```powershell
git remote set-url origin git@github.com:Bjorn0208/m12-quest-spark.git
git push -u origin main
```

## 3️⃣ Verificar GitHub Actions

Após o push:

1. Acesse seu repositório no GitHub
2. Clique na aba **Actions**
3. Você verá o workflow **CI - Build and Test** sendo executado
4. O workflow:
   - ✅ Instala dependências
   - ✅ Executa linting
   - ✅ Faz build do projeto
   - ✅ Executa testes

## 4️⃣ Configurar Status Badge (Opcional)

Para adicionar um badge de status no README, copie para o seu `README.md`:

```markdown
[![CI](https://github.com/Bjorn0208/m12-quest-spark/actions/workflows/ci.yml/badge.svg)](https://github.com/Bjorn0208/m12-quest-spark/actions/workflows/ci.yml)
```

## 📝 Próximas Etapas

- [ ] Criar repositório no GitHub
- [ ] Fazer push do código
- [ ] Verificar execução do Actions
- [ ] Configurar proteção de branch (opcional)
- [ ] Configurar secrets para variáveis de ambiente (se necessário)

---

**Dúvidas?** Consulte a [documentação oficial do GitHub Actions](https://docs.github.com/en/actions)
