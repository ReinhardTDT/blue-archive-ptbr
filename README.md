<p align="center"><img src="./assets/hero.jpg" alt="Blue Archive — tradução comunitária PT-BR" width="100%" /></p>

<h1 align="center">BLUE ARCHIVE PT-BR</h1>
<p align="center"><strong>TRADUÇÃO COMUNITÁRIA / PC · VIA GACHA TRANSLATION HUB</strong></p>
<p align="center"><code>GRATUITO</code>&nbsp;&nbsp;<code>BACKUP E RESTAURAÇÃO</code>&nbsp;&nbsp;<code>SEM TELEMETRIA</code></p>
<p align="center">
  <a href="https://github.com/ReinhardTDT/blue-archive-ptbr/releases/latest"><strong>DOWNLOAD E VERSÃO ATUAL</strong></a>
  &nbsp;·&nbsp;<a href="#03--instalar-ou-atualizar">INSTALAÇÃO</a>
  &nbsp;·&nbsp;<a href="https://github.com/ReinhardTDT/gacha-translation-hub/releases/latest">BAIXAR O HUB</a>
</p>

## 01 / O PROJETO

Blue Archive PT-BR é a tradução para português brasileiro de **Blue Archive** — Versão global (Steam), mantida por **Reinhard** e distribuída pelo [Gacha Translation Hub](https://github.com/ReinhardTDT/gacha-translation-hub). Menus, interface e textos do jogo em pt-BR, preservando tags, placeholders e formatação do original.

Projeto gratuito, independente e não oficial, sem afiliação, patrocínio ou endosso de NEXON Games / Yostar. A tradução recebe revisões e complementos; atualizações do jogo podem acrescentar textos ainda sem tradução.

## 02 / STATUS DA TRADUÇÃO

| | |
|---|---|
| **Versão atual** | [v0.1.5](https://github.com/ReinhardTDT/blue-archive-ptbr/releases/latest) · 20/12/2026 |
| **Textos traduzidos** | **275.376** textos traduzidos · tradução completa (DB + imagens) |
| **Plataforma** | Versão global (Steam) |
| **Desenvolvedora** | NEXON Games / Yostar |

Tradução pt-BR de 275.376 textos aplicada pelo Hub direto no banco do jogo (ExcelDB.db) e nas imagens/UI, com backup para restaurar. Caixas de texto expandidas e traduções abreviadas para caber. String sem tradução fica em inglês. Feche o jogo antes de aplicar/restaurar.

A [Release atual](https://github.com/ReinhardTDT/blue-archive-ptbr/releases/latest) é a referência para versão, alterações e arquivos. O histórico completo fica nas [Releases](https://github.com/ReinhardTDT/blue-archive-ptbr/releases), sem exigir a reescrita desta página a cada atualização.

Arquivos da Release: `ba-ptbr-pack.zip` (tradução) e `ba-aplicador.exe` (aplicador usado pelo Hub).

## 03 / INSTALAR OU ATUALIZAR

1. Instale o [Gacha Translation Hub](https://github.com/ReinhardTDT/gacha-translation-hub/releases/latest) (na primeira vez, baixe e abra o instalador; depois disso ele se atualiza sozinho).
2. Atualize Blue Archive pelo launcher oficial/Steam, conclua os downloads internos e **feche o jogo**.
3. Abra o Hub, selecione **Blue Archive** e clique em **Instalar tradução**. Na primeira instalação aparece um aviso de responsabilidade: marque o aceite e confirme — ele vale para este jogo e não volta a aparecer.
4. O Hub baixa a Release atual, confere o SHA-256, guarda backup dos arquivos originais e aplica a tradução.
5. A tradução é parcial por desenho: string sem tradução conhecida fica em inglês.
6. Feche o jogo antes de aplicar ou restaurar. Depois de aplicar, clique em **Jogar** no Hub.

Nenhuma tradução é baixada ou instalada sem confirmação. Para desfazer, use **Restaurar** no cartão do jogo no Hub.

## 04 / INTEGRIDADE E RECUPERAÇÃO

- O Hub guarda o `ExcelDB.db` original em backup e aplica a tradução nos campos das tabelas de localização, conferindo cada campo por releitura antes de concluir.
- Depois do patch, o CRC32 do banco é fechado no valor que o `TableCatalog.bytes` do jogo espera, para o jogo não acusar cliente anormal.
- Para desfazer, **Restaurar original** no Hub devolve o banco byte a byte ao estado anterior.
- Downloads pelas Releases oficiais, com conferência de tamanho e SHA-256.
- Compatibilidade verificada antes da aplicação; nada é alterado com o jogo aberto.
- Os arquivos fora da tradução e os dados da conta do jogo não são tocados.

> **Aviso do Hub:** o executável é gratuito e sem assinatura comercial; se o Windows avisar “editor desconhecido”, use **Mais informações → Executar assim mesmo**. Baixe sempre pelas páginas oficiais e confira o hash nas notas da Release.

## 05 / ATUALIZAÇÕES E AVISOS

O Hub não substitui o launcher oficial/Steam nem os downloads internos do jogo. Conclua a atualização oficial antes de gerenciar a tradução.

- Com **“Atualizar traduções automaticamente”** ligado nas Configurações, o Hub baixa e aplica a versão nova sozinho — quando a tradução deste jogo já foi aceita.
- A aba **Novidades → Traduções** do Hub mostra as últimas versões publicadas por cada jogo, incluindo este.
- Se o jogo atualizar e os arquivos voltarem ao original, feche o jogo e clique em **Aplicar tradução** de novo; o Hub reconhece o estado e guia o fluxo.

## 06 / SOBRE A TRADUÇÃO

Textos extraídos do `ExcelDB.db` (SQLCipher) do jogo e traduzidos de inglês para pt-BR com glossário próprio. Tags (`[c]`, `[s]`, `[ns]`, `[i]`, `[log]`), placeholders (`{0}`, `{param;BasePower}`, `%s`) e a quantidade de quebras de linha são preservados e validados string a string. Nada do arquivo do jogo entra no pacote: o banco traduzido é gerado localmente no computador do jogador.

## 07 / ARTE

Arte oficial do jogo.

<p align="center"><img src="./assets/library-hero.jpg" alt="Blue Archive — arte oficial" /></p>

## 08 / SUPORTE, DOAÇÃO E DIREITOS

Relate problemas nas [Issues](https://github.com/ReinhardTDT/blue-archive-ptbr/issues). Informe a plataforma, a versão do jogo e do Hub, os passos e a mensagem de erro. Em problemas de tradução, inclua a tela e o texto observado. Remova informações pessoais antes de enviar registros.

Se o Hub te ajuda, dá para apoiar com uma doação pelo botão **Doação** dentro do próprio Hub (Pix gerado na hora, sem sair do aplicativo). Não é obrigatório: as traduções continuam de graça com ou sem doações.

Blue Archive e seus materiais pertencem aos respectivos titulares (NEXON Games / Yostar). O projeto é gratuito, independente e não oficial.

<p align="center"><code>REINHARD / COMMUNITY TRANSLATION / BRASIL</code></p>
