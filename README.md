# Ofetino — Chat Bot do 4º Juizado Especial Cível da Capital e Cabedelo (TJPB)

O **Ofetino** é um assistente virtual em página única para orientar o público sobre o atendimento do 4º Juizado Especial Cível da Capital e Cabedelo (TJPB). A aplicação informa rotinas do Juizado, canais de contato e dúvidas frequentes, com respostas de caráter informativo.

## Site publicado

Acesse o site no GitHub Pages:

**https://solucoessustentaveistjpb-alt.github.io/chat_bot_juizados/**

## Principais funcionalidades e como usar

1. Abra o link publicado no navegador.
2. Toque em um dos botões de ação rápida ou digite a dúvida no campo inferior e envie.
3. Leia a resposta do assistente. Cada resposta pode sugerir perguntas relacionadas da base de conhecimento.

### Ações rápidas

- **Balcão Virtual** — orientação e link para atendimento ao vivo por vídeo.
- **Ação sem Advogado** — como usar o sistema Peça Você Mesmo do TJPB.
- **Audiência On-line** — como obter informações da pauta com o cartório.
- **Pagar Custas** — gratuidade em 1º grau e acesso ao portal de custas do TJPB.
- **Endereço e Telefone** — sede, canais de contato e horário de expediente.
- **Consulta PJe 1º Grau** — link para a consulta pública do PJe.
- **Competência e Limites** — o que o Juizado Especial Cível pode julgar.
- **Dúvidas & Precedentes** — abre a base de conhecimento com busca e filtros por tema.

### Outros recursos da página

- Modal **Cartório**, com dados institucionais da unidade.
- **QR Code** e cópia do link de acesso configurado na página.
- Tema **Claro** / **Escuro**.
- **Acessibilidade**: tamanho da fonte, alto contraste e fonte Atkinson Hyperlegible.
- Ditado por voz (quando o navegador oferece reconhecimento de fala) e leitura em voz alta das respostas.
- Botão **Reiniciar conversa**, que recarrega a página.

As perguntas digitadas são processadas no navegador. O código tenta consultar um serviço externo de IA; se essa consulta falhar, o assistente responde com a base local embutida em `index.html` (cerca de 245 itens em `FAQ_DATA`). O assistente orienta sobre serviços do Juizado e recusa consultoria jurídica sobre casos concretos.

## Onde os dados ficam salvos

O código usa `localStorage` apenas para guardar a preferência de tema (`ofetino_theme`) no navegador do visitante. A conversa do chat permanece na página enquanto ela estiver aberta e some ao recarregar ou ao usar **Reiniciar conversa**.

Não há `IndexedDB`, exportação, importação nem backup de dados neste projeto.

## Estrutura principal de arquivos

| Arquivo | Função |
| --- | --- |
| `index.html` | Página completa do assistente: interface, estilos, scripts e base de conhecimento |
| `README.md` | Documentação do repositório |
| `.nojekyll` | Indica ao GitHub Pages para publicar os arquivos estáticos sem processamento Jekyll |
| `.github/workflows/static.yml` | Workflow que publica o conteúdo do repositório no GitHub Pages |

A página carrega bibliotecas externas (Tailwind CSS, fontes, ícones e gerador de QR Code) por CDN; o navegador precisa de acesso à internet para esses recursos.

## Como atualizar

1. Altere os arquivos do projeto (em especial `index.html`, se a mudança for no assistente).
2. Envie as alterações e mescle-as na branch `main`.
3. O workflow **Deploy static content to Pages** dispara no push para `main` e atualiza o GitHub Pages.

Também é possível executar esse workflow manualmente pela aba Actions do repositório.
