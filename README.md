<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/logo-escuro.svg">
    <img src="img/logo-claro.svg" alt="OpenUse" height="48">
  </picture>
</p>

OpenUse é um avatar de IA que flutua na tela do Windows. Você fala ou digita, e ele usa o navegador e os programas do PC para fazer
o que você pediu.

**[Baixar a versão mais recente](https://github.com/xbrunots/openuse-releases/releases/latest)** · [openuse.jocksoft.com](https://openuse.jocksoft.com)

![OpenUse: você pede, ele faz no seu PC](img/capa.jpg)

Este repositório guarda só as versões prontas para baixar. O código-fonte do OpenUse não está aqui. macOS e Linux vêm em breve.

## Instalar

1. Baixe o ZIP na [página de versões](https://github.com/xbrunots/openuse-releases/releases) e extraia numa pasta.
2. Abra o `OpenUse.exe`. Não tem instalador. Prefira uma pasta em que o Windows deixe gravar, como Documentos, para ele poder se atualizar.
3. Na primeira vez, a Configuração inicial ajuda a escolher a IA, a voz, o nome do avatar e como chamá-lo. Ela também fica no menu.
4. Clique no avatar, aperte `Ctrl+Alt+O` ou, com a voz sempre ouvindo, diga o nome que você deu a ele.

O programa não tem assinatura digital, e o Windows pode pedir confirmação ao abrir. Antes, compare o código SHA-256 do arquivo com o publicado na versão:

```powershell
Get-FileHash .\OpenUse-portable-*-win-x64.zip
```

## O PC precisa ter

- Windows 10 ou 11 de 64 bits, com o WebView2 Runtime (já vem no Windows 11);
- uma IA de linha de comando com a sua conta, como Claude Code, Codex, Gemini CLI ou OpenCode;
- Chrome, Edge ou Brave e Node.js, para a IA usar o navegador;
- `adb`, só para controlar um celular Android.

A voz usa pacotes que ficam no PC. Você escolhe quais baixar na Configuração inicial.

## Atualizar

O OpenUse se atualiza sozinho: procura versões novas aqui a cada hora, confere o pacote pelo SHA-256 e troca os arquivos quando você não está usando. Se a versão nova não abrir direito, ele volta para a anterior. Para atualizar na hora, clique com o botão direito no avatar e escolha **Procurar atualização**.

A versão 1.0.0 ainda não faz isso. Quem está nela precisa sair do OpenUse e trocar os arquivos da pasta pelos do ZIP mais recente, uma única vez.

Os seus dados ficam em `%LOCALAPPDATA%\OpenUse` e não mudam.

## Licenças de terceiros

Os avisos e os textos das licenças vêm no ZIP, na pasta `licencas`. O pacote inclui o [OpenControl](https://github.com/JoshuaALawrence/OpenControl/tree/a0382bbc1ea635172065801d5b48c199444f67a0)
(AGPL-3.0 ou posterior), que roda como um programa separado; o código-fonte dele está nesse endereço, no commit usado.
