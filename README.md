# Bible Quiz Master 🙏

Um Quiz Bíblico interativo desenvolvido em React com TypeScript. Teste seus conhecimentos sobre a Bíblia de forma divertida!

## 🎮 Como Jogar Online

Após publicar no GitHub, o jogo estará disponível em:
```
https://seu-usuario-github.github.io/Bible-Quiz-Master
```

*Substitua `seu-usuario-github` pelo seu usuário real do GitHub*

## 📋 Características

- Quiz interativo com perguntas bíblicas
- Sistema de pontuação
- Leaderboard com ranking dos jogadores
- Interface responsiva e modern
- Tema claro/escuro

## 🚀 Como Publicar no GitHub

### Passo 1: Instalar Git
1. Baixe o Git em: https://git-scm.com/download/win
2. Execute o instalador (use as configurações padrão)
3. Reinicie o computador

### Passo 2: Criar Repositório no GitHub
1. Acesse https://github.com/new
2. Faça login (crie conta se não tiver)
3. Nome do repositório: `Bible-Quiz-Master`
4. Descrição: `Bible Quiz - Quiz interativo com perguntas bíblicas`
5. Selecione "Public"
6. **NÃO** adicione README, .gitignore ou license
7. Clique em "Create repository"

### Passo 3: Configurar Git Localmente
Abra PowerShell como Administrador e execute:

```powershell
# Configure seu Git com email e nome
git config --global user.email "seu-email@gmail.com"
git config --global user.name "Seu Nome"

# Vá para a pasta do projeto
cd "C:\Users\eliel\Downloads\Bible-Quiz-Master\Bible-Quiz-Master"

# Inicie um repositório Git
git init

# Adicione todos os arquivos
git add .

# Faça o primeiro commit
git commit -m "Commit inicial - Bible Quiz Master"

# Renomeie a branch para 'main'
git branch -M main

# Adicione o repositório remoto (copie a URL da página do GitHub)
git remote add origin https://github.com/SEU-USUARIO/Bible-Quiz-Master.git

# Faça o push para o GitHub
git push -u origin main
```

### Passo 4: Publicar no GitHub Pages (opcional - para jogar online)
1. Vá para as **Settings** do repositório no GitHub
2. Vá em **Pages** (na barra lateral esquerda)
3. Em "Source", selecione "Deploy from a branch"
4. Selecione `main` e `/root`
5. Clique em "Save"
6. Aguarde alguns minutos
7. Seu site estará em: `https://seu-usuario.github.io/Bible-Quiz-Master`

## 💻 Rodar Localmente

Se quiser testar antes de publicar:

```bash
# Instale as dependências
npm install
# ou com yarn
yarn install

# Inicie o servidor de desenvolvimento
npm run dev

# Acesse em http://localhost:5000
```

## 📦 Tecnologias Utilizadas

- **React 18** - UI interativa
- **TypeScript** - Type safety
- **Vite** - Build tool moderno e rápido
- **Tailwind CSS** - Estilos responsivos
- **Express** - Backend server
- **React Query** - Gerenciamento de dados
- **Shadcn/ui** - Componentes de UI

## 📝 Licença

MIT

---

**Precisa de ajuda?** Consulte a [Documentação do GitHub Pages](https://pages.github.com/)
