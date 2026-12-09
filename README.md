# Fintech – Movimentações financeiras

Projeto acadêmico de Análise e Desenvolvimento de Sistemas (FIAP). Uma única tela responsiva de resumo e histórico financeiro, baseada no protótipo da Fase 2.

## Como abrir

1. Extraia o ZIP em uma pasta.
2. Abra a pasta `fintech-fiap` no VS Code (Arquivo > Abrir Pasta).
3. Abra `index.html` no navegador (duplo clique no Explorador de Arquivos). A extensão Live Server é opcional.

Não é necessário instalar Node.js, iniciar servidor, usar JavaScript ou ter acesso à internet para visualizar a tela. O CSS do Tailwind v4.1.10 já está compilado no projeto.

## Arquivos

- `index.html`: estrutura HTML, conteúdo e classes utilitárias do Tailwind.
- `css/style.css`: identidade visual e estilos próprios da Fintech.
- `css/tailwind.css`: CSS gerado pelo framework Tailwind CSS.
- `tailwind.input.css`: fonte opcional para recompilar o Tailwind.
- `LICENSE-tailwind.txt`: licença MIT do framework.

## Escopo

A tela utiliza dados fictícios. O botão Nova movimentação e os demais itens de menu são ilustrativos, pois a atividade solicita apenas uma tela, sem necessidade de JavaScript ou back-end. O saldo corresponde à diferença entre receitas e despesas do período.

## Recompilar o Tailwind (opcional)

Somente se você adicionar novas classes do Tailwind ao HTML: instale o Node.js e execute, na pasta do projeto, com internet:

```bash
npm install -D tailwindcss@4.1.10 @tailwindcss/cli@4.1.10
npx @tailwindcss/cli -i ./tailwind.input.css -o ./css/tailwind.css
```

Não envie `node_modules` ao GitHub nem no ZIP final. O arquivo CSS compilado é necessário e deve ser mantido.

## GitHub e entrega

Crie um repositório público vazio no GitHub (sem README inicial). No terminal do VS Code, dentro desta pasta, execute:

```bash
git init
git add .
git commit -m "Cria tela responsiva da Fintech"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/fintech-fiap.git
git push -u origin main
```

Substitua a URL pelo endereço real do seu repositório. Se necessário, configure seu nome e e-mail do Git antes do commit. Confirme que o repositório está público e que os arquivos foram publicados.

Crie um PDF com o endereço real e público do repositório. Inclua esse PDF no ZIP junto dos arquivos do projeto antes de enviar no FIAP ON. O PDF não está incluído no ZIP inicial porque depende da URL que você criar.
