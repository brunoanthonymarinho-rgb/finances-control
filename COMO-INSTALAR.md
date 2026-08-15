# Controle Financeiro — instalar no celular

O painel só guarda seus dados de verdade quando tem um endereço `https://` próprio.
Aberto como arquivo solto no celular, o sistema apaga tudo ao fechar.

Publicar é gratuito, leva uns 4 minutos e se faz uma vez só.

---

## Publicar (uma vez)

1. Entre em **github.com** e crie uma conta, se ainda não tiver.
2. Clique em **New repository**. Nome: `financeiro`. Marque **Public**. Clique em **Create**.
3. Na página do repositório, clique em **uploading an existing file**.
4. Arraste os 7 arquivos desta pasta (`index.html`, `manifest.json`, `sw.js` e os 4 `.png`).
   Arraste os arquivos, não a pasta.
5. Clique em **Commit changes**.
6. Vá em **Settings** → **Pages** (menu da esquerda).
   Em *Branch*, escolha **main** e depois **Save**.
7. Espere um ou dois minutos. O endereço aparece no topo dessa mesma tela:
   `https://SEU-USUARIO.github.io/financeiro/`

Esta versão já vem com os seus lançamentos de ago/26, set/26, out/26 e fev–mai/27
embutidos, além do seu padrão recorrente. Não é preciso recarregar backup nenhum.

O repositório precisa ser **público** — no plano gratuito o GitHub Pages não
publica de repositório privado. Como estes lançamentos estão dentro do arquivo,
eles ficam visíveis para quem abrir o endereço. O que você digitar daqui em
diante é gravado só no aparelho e nunca sobe para o GitHub.

---

## Colocar na tela inicial

**iPhone** — abra o endereço **no Safari** (não funciona pelo Chrome).
Toque em Compartilhar (quadrado com seta) → *Adicionar à Tela de Início* → Adicionar.

**Android** — abra no Chrome.
Menu (três pontinhos) → *Adicionar à tela inicial* ou *Instalar app*.

Abra sempre pelo ícone. Ele roda em tela cheia, sem barra de navegador, e funciona sem internet.

---

## Conferir se está gravando

No rodapé há um selo. Verde **"Salvo no aparelho"** é o certo.
Se aparecer vermelho, você abriu o arquivo direto em vez do endereço `https://`.

## Atualizar depois

Repita o upload por cima e troque a linha `const VERSAO` no `sw.js`
(`financeiro-v6` → `financeiro-v7`). Sem trocar a versão, o celular continua
mostrando a versão antiga. Seus lançamentos não são afetados.

## Estender a linha do tempo

A planilha original termina em dezembro de 2027. Quando chegar lá, o botão **+**
ao lado das setas acrescenta o próximo mês, já preenchido com o padrão recorrente.
Um mês recém-criado e ainda sem lançamentos pode ser removido pelo **−**.

## Cópia de segurança

Em **Backup** → **Baixar cópia** você gera um `.json` com tudo.
Vale fazer de vez em quando e guardar no Drive.
