# 📖 Guia de Upload para GitHub

## Opção 1: Criar um Novo Repositório (Recomendado)

### Passo 1: Criar repositório no GitHub
1. Acesse [github.com/new](https://github.com/new)
2. Nome do repositório: `portfolio` (ou `Fellipi-dev-lab.github.io`)
3. Descrição: "Portfólio profissional - Desenvolvedor Full-Stack"
4. Escolha: Public
5. Initialize with: Não (deixe em branco)
6. Clique em "Create repository"

### Passo 2: Configurar Git localmente

Abra PowerShell na pasta `c:\Users\User\Desktop\muniz` e execute:

```powershell
# Inicializar repositório git
git init

# Adicionar todos os arquivos
git add .

# Fazer o primeiro commit
git commit -m "Initial commit: Portfolio com projetos"

# Renomear branch principal (se necessário)
git branch -M main

# Adicionar origem remota (substitua SEU_USUARIO)
git remote add origin https://github.com/Fellipi-dev-lab/portfolio.git

# Fazer push
git push -u origin main
```

## Opção 2: Se quer GitHub Pages (domínio pessoal)

Se quiser que o portfólio seja sua página principal no GitHub:

1. Crie um repositório chamado: **`Fellipi-dev-lab.github.io`**
2. Renomeie `portfolio.html` para `index.html` neste repositório
3. Após fazer push, acesse: **https://fellipi-dev-lab.github.io**

## Passo 3: Habilitar GitHub Pages

1. Vá em Settings do repositório
2. Na aba "Pages"
3. Escolha "Deploy from branch"
4. Branch: main
5. Folder: / (root)
6. Clique em Save

## 🔗 Resultado

- URL do repositório: `https://github.com/Fellipi-dev-lab/portfolio`
- URL do portfólio (se GitHub Pages): `https://fellipi-dev-lab.github.io/portfolio`

## 📝 Arquivos a Enviar

```
✅ portfolio.html      (seu portfólio)
✅ index.html          (link para pizzaria - opcional)
✅ style.css           (se separado)
✅ script.js           (se separado)
✅ README.md           (já criado)
✅ data.js             (dados da pizzaria)
```

## ⚙️ Comandos Git Úteis

```powershell
# Ver status dos arquivos
git status

# Ver histórico de commits
git log --oneline

# Fazer atualização
git add .
git commit -m "Descrição das mudanças"
git push

# Clonar seu próprio repositório em outro lugar
git clone https://github.com/Fellipi-dev-lab/portfolio.git
```

## 🚀 Próximas Atualizações

Toda vez que fizer alterações:

```powershell
cd c:\Users\User\Desktop\muniz
git add .
git commit -m "Descrição das mudanças"
git push
```

## ❓ Dúvidas Comuns

**P: Qual opção escolher?**
R: Se quer apenas um portfólio separado, use a Opção 1. Se quer fazer dele sua página principal, use Opção 2.

**P: Preciso instalar algo?**
R: Git precisa estar instalado. Baixe em [git-scm.com](https://git-scm.com)

**P: Como checkar se deu certo?**
R: Acesse seu repositório no GitHub e veja se os arquivos aparecem lá!

---

**Precisando de ajuda? Contacte-me!** 😊
