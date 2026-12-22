# Estoque de materiais

Site de controle de estoque que roda no GitHub Pages.

## Publicar

1. No GitHub, crie um repositório (por exemplo `estoque-materiais`). No plano gratuito ele precisa ser público.
2. Em **Add file > Upload files**, envie `index.html`, `xlsx.full.min.js` e este `README.md`.
3. Em **Settings > Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
4. Em alguns minutos o site abre em `https://SEU-USUARIO.github.io/estoque-materiais/`.

## Liberar a gravação

Quem só consulta não precisa disso. No navegador que vai editar, clique em **Conexão com o GitHub** e siga os passos da tela. O token deve ter acesso só a este repositório, com a permissão **Contents: Read and write**. Nunca coloque o token em um arquivo do repositório.

## Dia a dia

1. **Importar planilha** e conferir o resumo.
2. Marcar o local de uso dos materiais novos, na aba **Sem local**.
3. **Salvar alterações**.

O estoque fica no arquivo `estoque.json`, criado no primeiro salvamento. O histórico do arquivo no GitHub guarda todas as versões anteriores.
