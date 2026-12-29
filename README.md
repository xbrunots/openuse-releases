<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/logo-escuro.svg">
    <img src="img/logo-claro.svg" alt="OpenUse" height="48">
  </picture>
</p>

OpenUse é um avatar de IA que flutua na tela do Windows e do Mac. Você fala ou digita, e ele usa o navegador e os programas do PC para fazer
o que você pediu.

**Baixar a versão mais recente:** [Windows](https://github.com/xbrunots/openuse-releases/releases/latest/download/OpenUse-windows-portable.zip) (portable, ZIP) · [Mac com Apple Silicon](https://github.com/xbrunots/openuse-releases/releases/latest/download/OpenUse-macos.dmg) · [Mac com Intel](https://github.com/xbrunots/openuse-releases/releases/latest/download/OpenUse-macos-intel.dmg)

[Todas as versões](https://github.com/xbrunots/openuse-releases/releases) · [openuse.jocksoft.com](https://openuse.jocksoft.com)

![OpenUse: você pede, ele faz no seu PC](img/capa.jpg)

Este repositório guarda só as versões prontas para baixar. O código-fonte do OpenUse não está aqui. O app do celular sai pela Google Play e pela App Store, assim que as lojas aprovarem.

## O que ele faz

- **Tem três estilos e se veste para o seu dia:** Ghost, Dois Tons ou Lã, com a roupa que você montar ou a que combina com o tempo, o compromisso e o assunto.
- **Lê QR Codes por você:** quando um cadastro pede para escanear um código com o celular, ele lê o código da tela e pergunta se abre no computador ou no seu celular.
- **Conversa** por voz ou texto, direto no avatar ou no chat. Dá para interromper falando.
- **Usa o PC por você:** abre sites, terminais e programas do Windows no navegador do agente, que você acompanha no chat ou numa mini-tela por cima de tudo.
- **Cria sites com movimento:** peça no chat e veja o cursor dele construir a página na sua frente. Depois, é só pedir as mudanças.
- **Atende no WhatsApp:** responde clientes, mostra produtos, marca horários e anota pedidos, sozinho ou com a sua aprovação.
- **Um avatar em cada aparelho:** cada um tem nome, cor, voz e histórico próprios, e os da mesma conta se veem, se controlam e pedem coisas uns aos outros.
- **Começa com uma IA grátis,** sem chave. Se preferir, use a sua: Claude Code, Codex, Gemini CLI, OpenCode ou outra da lista do chat.

## Instalar

No Windows:

1. Baixe o ZIP e extraia numa pasta.
2. Abra o `OpenUse.exe`. Não tem instalador. Prefira uma pasta em que o Windows deixe gravar, como Documentos, para ele poder se atualizar.
3. Na primeira vez, a Configuração inicial pede para entrar com uma conta do Google e ajuda a escolher a IA, a voz, o nome do avatar e como chamá-lo. Ela também fica no menu.
4. Clique no avatar, aperte `Ctrl+Alt+O` ou, com a voz sempre ouvindo, diga o nome que você deu a ele.

No Mac (macOS 14 ou mais novo): abra o `.dmg`, arraste o OpenUse para Aplicativos e abra. Esta versão ainda não tem a assinatura da Apple. Na primeira vez o macOS bloqueia: abra Ajustes do Sistema, Privacidade e Segurança, e escolha **Abrir Mesmo Assim**. No Mac, para atualizar, baixe o `.dmg` novo e troque o programa.

No Windows o programa também não tem assinatura digital, e o sistema pode pedir confirmação ao abrir. Antes, compare o código SHA-256 do arquivo com o publicado na versão:

```powershell
Get-FileHash .\OpenUse-windows-portable.zip
```

## O PC precisa ter

- Windows 10 ou 11 de 64 bits, com o WebView2 Runtime (já vem no Windows 11);
- Chrome, Edge ou Brave, para a IA usar o navegador;
- [Node.js](https://nodejs.org), para a IA usar o navegador e para criar e conferir sites;
- `adb`, só para controlar um celular Android.

A voz usa pacotes que ficam no PC. Você escolhe quais baixar na Configuração inicial.

## A IA grátis

O OpenProvider já vem pronto, sem chave nem instalação. Antes de usar, vale saber:

- O texto das conversas passa por provedores grátis, que podem guardá-lo e usá-lo em treino. Não envie senhas nem dados sigilosos.
- Imagens da sua tela só vão a esses provedores se você permitir. As imagens que você anexa vão.
- Os provedores têm limite de uso. Quando um para, outro assume; se todos pararem, é preciso esperar ou adicionar uma chave grátis sua.

Tudo isso se ajusta em **Modelos grátis**, no menu do avatar. Com a sua própria conta em outra IA, as conversas não passam por esses provedores.

## Atualizar

No Windows, o OpenUse se atualiza sozinho: procura versões novas aqui a cada hora, confere o pacote pelo SHA-256 e troca os arquivos quando você não está usando. Se a versão nova não abrir direito, ele volta para a anterior. Para atualizar na hora, clique com o botão direito no avatar e escolha **Procurar atualização**.

A versão 1.0.0 ainda não faz isso. Quem está nela precisa sair do OpenUse e trocar os arquivos da pasta pelos do ZIP mais recente, uma única vez.

Os seus dados ficam em `%LOCALAPPDATA%\OpenUse` e não mudam. O que a conta guarda, e como apagar: [privacidade](https://conta.jocksoft.com/privacidade).

## Licenças de terceiros

Os avisos e os textos das licenças vêm no ZIP, na pasta `licencas`, e os da criação de sites, em `recursos/cinematic-web`. O pacote inclui o [OpenControl](https://github.com/JoshuaALawrence/OpenControl/tree/a0382bbc1ea635172065801d5b48c199444f67a0)
(AGPL-3.0 ou posterior), que roda como um programa separado; o código-fonte dele está nesse endereço, no commit usado.
