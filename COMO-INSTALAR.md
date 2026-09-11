# Controle Financeiro

---

# ► JÁ PUBLICOU ANTES? É ESTA A PARTE QUE VOCÊ USA

Pule a seção "Primeira publicação", mais abaixo. Ela é só para quem nunca subiu
o app — e seguir aqueles passos criaria um endereço novo, o que faria o
navegador tratar o app como outro site e **deixaria seus lançamentos para trás**.

## O que NÃO fazer

Nenhuma destas coisas é necessária para atualizar:

- **Não** crie repositório novo
- **Não** apague o repositório atual
- **Não** renomeie o repositório
- **Não** apague os arquivos antigos antes de subir
- **Não** mexa em Settings → Pages (já está configurado)
- **Não** remova o ícone da tela inicial do celular

Os arquivos novos têm os mesmos nomes dos antigos. Subir por cima já substitui.

## Atualizar (3 minutos)

1. **Antes de tudo:** abra o app, toque em **•••** → **Backup** → **Baixar cópia**.
   Guarde esse `.json`. É o seu seguro, e leva trinta segundos.
2. Descompacte o `.zip` no computador.
3. Abra o **seu repositório de sempre** no GitHub.
4. Clique em **Add file** → **Upload files**.
5. Arraste os **8 arquivos** de dentro da pasta — os arquivos, não a pasta:
   `index.html`, `manifest.json`, `sw.js`, `icon-180.png`, `icon-192.png`,
   `icon-512.png`, `icon-maskable.png`, `COMO-INSTALAR.md`
6. Role até o fim e clique em **Commit changes**.
7. Espere um ou dois minutos. Na aba **Actions**, a execução mais recente fica
   verde quando terminou.

Não é preciso editar o `sw.js`: ele já vem marcado como `financeiro-v9`, e é
essa marca que faz o celular baixar a versão nova em vez de usar a antiga.

## Depois, no celular

Feche o app de vez (deslize para cima na lista de apps abertos) e abra pelo
ícone. Se ainda mostrar a versão antiga, abra uma segunda vez.

## Conferir se deu certo

- O selo do rodapé está **verde**
- Um mês que você editou continua marcado como **"Editado"**, em amarelo,
  com os seus valores
- Cada despesa tem um quadrinho à esquerda

Se algum mês voltou ao estado anterior, use **Backup → Carregar cópia** e
escolha o arquivo do passo 1.

## Por que os dados não se perdem

Os arquivos do app vêm do GitHub. Seus lançamentos ficam gravados no
armazenamento do aparelho, ligados ao endereço do site. Trocar os arquivos não
encosta no armazenamento — são gavetas separadas. O que apaga os dados é mudar
o endereço (repositório novo ou renomeado) ou remover o ícone do iPhone.

---
---

# PRIMEIRA PUBLICAÇÃO — pule se já publicou

Só siga daqui para baixo se este app ainda não estiver no ar.

O painel só guarda seus dados de verdade quando tem um endereço `https://`
próprio. Aberto como arquivo solto no celular, o sistema apaga tudo ao fechar.

1. Entre em **github.com** e crie uma conta, se ainda não tiver.
2. Clique em **New repository**. Nome: `financeiro`. Marque **Public**.
   Clique em **Create**.
3. Na página do repositório, clique em **uploading an existing file**.
4. Arraste os **8 arquivos** desta pasta. Os arquivos, não a pasta.
5. Clique em **Commit changes**.
6. Vá em **Settings** → **Pages** (menu da esquerda).
   Em *Branch*, escolha **main** e depois **Save**.
7. Espere um ou dois minutos. O endereço aparece no topo dessa mesma tela:
   `https://SEU-USUARIO.github.io/financeiro/`

Guarde esse endereço. Ele é a identidade do app: se mudar, os dados salvos no
aparelho ficam para trás.

O repositório precisa ser **público** — no plano gratuito o GitHub Pages não
publica de repositório privado. Os lançamentos embutidos no arquivo ficam
visíveis para quem abrir o endereço. O que você digitar depois é gravado só no
aparelho e nunca sobe para o GitHub.

## Colocar na tela inicial

**iPhone** — abra o endereço **no Safari** (não funciona pelo Chrome).
Compartilhar (quadrado com seta) → *Adicionar à Tela de Início* → Adicionar.

**Android** — abra no Chrome.
Menu (três pontinhos) → *Adicionar à tela inicial* ou *Instalar app*.

Abra sempre pelo ícone: roda em tela cheia e funciona sem internet.

No rodapé há um selo. Verde **"Salvo no aparelho"** é o certo. Vermelho
significa que você abriu o arquivo direto, em vez do endereço `https://`.

---
---

# COMO USAR

## Marcar despesas como pagas

Cada despesa tem um quadrinho à esquerda. Marcado, a linha fica riscada e entra
na conta de "pago" do mês. O topo da lista mostra quantas já saíram (ex.: 8/14)
e, abaixo da régua, quanto falta pagar.

A marcação é por mês — marcar em setembro não afeta outubro. O botão **todas**,
no cabeçalho da lista, marca ou desmarca tudo de uma vez.

Marcar como pago não altera faturamento, despesas nem saldo: é controle de
quitação, não de valor.

## Sincronizar computador e celular

Em **Backup → Sincronizar entre aparelhos**. É preciso um token do GitHub com
permissão **apenas de Gists**:

1. github.com → Settings → Developer settings → Personal access tokens
2. Fine-grained tokens → Generate new token
3. Em *Account permissions*, marque **Gists: Read and write**.
   Não dê acesso a repositório nenhum.
4. Copie o token e cole no painel, em cada aparelho que você usa.

O painel cria um **gist privado** chamado `painel-financeiro.json` e grava nele
a cada alteração. No segundo aparelho ele encontra o mesmo gist sozinho.

O token fica guardado só no aparelho e nunca entra no repositório do app. Sem
internet, o painel continua funcionando e envia quando a conexão voltar. Se os
dois aparelhos forem alterados sem sincronizar no intervalo, o painel avisa e
deixa você escolher qual versão manter.

## Estender a linha do tempo

A planilha original termina em dezembro de 2027. Quando chegar lá, o botão **+**
ao lado das setas acrescenta o próximo mês, já preenchido com o padrão
recorrente. Um mês recém-criado e ainda sem lançamentos pode ser removido
pelo **−**.

## Cópia de segurança

Em **Backup → Baixar cópia** você gera um `.json` com tudo. Vale fazer de vez em
quando e guardar no Drive.

## Em versões futuras

Ao subir uma versão nova que eu não tenha preparado, troque a linha
`const VERSAO` no `sw.js` (`financeiro-v9` → `financeiro-v10`). Sem trocar a
marca, o celular continua servindo a versão antiga do cache. Isso não afeta
seus lançamentos.
