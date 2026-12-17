# Blue Archive - Tradução pt-BR

Tradução para Português (Brasil) do **Blue Archive** (versão global/Steam, appid 3557620), distribuída pelo **Gacha Translation Hub**.

## Status

Pacote v0.1.1 (17/12/2026): 275.373 strings no dicionário EN -> PT-BR. O aplicador traduz os campos das tabelas de localização dentro do `ExcelDB.db` do próprio jogador - 337.075 campos em 17 tabelas na build validada - e confere cada campo por releitura antes de concluir. Depois do patch, o CRC32 do banco é fechado no valor que o `TableCatalog.bytes` do jogo espera, para o jogo não acusar cliente anormal. A tradução é parcial por desenho: string sem tradução fica em inglês.

## Como instalar

1. Abra o Gacha Translation Hub e selecione **Blue Archive**.
2. Feche o jogo.
3. Clique em **Instalar tradução**. O Hub baixa esta Release, guarda o `ExcelDB.db` original em backup e aplica a tradução.
4. Clique em **Jogar**.

Para desfazer, use **Restaurar original** no Hub: o banco volta byte a byte ao estado anterior.

## Sobre a tradução

Textos extraídos do `ExcelDB.db` (SQLCipher) do jogo e traduzidos de inglês para pt-BR com glossário próprio. Tags (`[c]`, `[s]`, `[ns]`, `[i]`, `[log]`), placeholders (`{0}`, `{param;BasePower}`, `%s`) e a quantidade de quebras de linha são preservados e validados string a string. Nada do arquivo do jogo entra no pacote: o banco traduzido é gerado localmente no computador do jogador.

## Arquivos da Release

- `ba-ptbr-pack.zip` - dicionário de tradução (`pacote.json` + `textos.json`).
- `ba-aplicador.exe` - aplicador usado pelo Hub (`apply` / `status` / `restore`).
