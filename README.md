# Komik — leitor de HQs/mangás para PS3 (homebrew, PSL1GHT)

Leitor de CBZ para PS3 com duas fontes de biblioteca:

- **local**: pasta no HD do PS3 (`/dev_hdd0/comics`), cada subpasta = uma série, cada `.cbz` = um volume;
- **komga**: servidor [Komga](https://komga.org) na sua rede. O PS3 baixa **uma página por vez** (nunca o CBZ inteiro)
  e **sincroniza o progresso de leitura** com o servidor — o mesmo progresso que você vê no navegador/celular.

## O que foi testado e o que não foi

| Parte | Estado |
|---|---|
| Núcleo (CBZ, decodificação JPEG/PNG, reamostragem, leitor, listas, progresso, cliente HTTP, cliente Komga) | **Testado** no PC: `make -f Makefile.host test` (27 verificações, também rodado com AddressSanitizer/UBSan, sem erros) |
| Cliente Komga | Testado contra um **servidor falso** (`tests/mock_komga.py`) escrito a partir da documentação/API do Komga. **Falta testar contra um Komga real** |
| `source/platform_ps3.c` (vídeo, controle, rede do PS3) e `Makefile` | **Não compilados nem executados** — não há toolchain de PS3 neste ambiente. Escritos a partir dos samples do PSL1GHT (`graphics/blitting`, `network/*`), com símbolos conferidos nos headers. Espere pequenos ajustes no primeiro build |
| Velocidade de decodificação de JPEG na PPU | **Desconhecida**. Páginas grandes podem levar ~1 s para abrir (ver roadmap: pré-carregar a próxima página em outra thread) |

## Controles

Listas: `↑/↓` mover · `L1/R1` pular 10 · `X` abrir · `O` voltar · `△` recarregar · `START` sincronizar agora.

Leitor: `←/→` ou `X`, `L1/R1` virar página (no modo manga `←` avança) · `□` alterna manga/ocidental ·
`△` troca zoom (página inteira → largura → 150% → 200%) · `L2` volta para página inteira ·
analógico esquerdo / `↑↓` rolar · `START` esconde a barra · `O` sai.
Se a página é mais alta que a tela (zoom), avançar rola ~90% da tela antes de trocar de página.

## Configuração

Copie `config.example.json` para `/dev_hdd0/game/KOMIK0001/USRDIR/config.json` (FTP/webMAN) e edite:

```json
{ "source": "komga",
  "komga": { "host": "192.168.0.10", "port": 25600, "user": "ps3-leitor", "password": "..." },
  "local_dir": "/dev_hdd0/comics", "manga_mode": true, "force_720p": true }
```

**Komga:** crie um usuário só para o PS3, com acesso às bibliotecas e sem permissões de administrador.
A conexão é HTTP puro (TLS no PS3 é um projeto à parte): use apenas na rede local e uma senha que você não use em outro lugar.
`api_key` (cabeçalho `X-API-Key`) também é aceito no lugar de usuário/senha, se a sua versão do Komga suportar.

Sem `config.json` o app abre a pasta local `/dev_hdd0/comics`.

## Compilar (PS3)

Requer [ps3toolchain](https://github.com/ps3dev/ps3toolchain) + PSL1GHT instalados e no ambiente:

```sh
export PS3DEV=/usr/local/ps3dev PSL1GHT=$PS3DEV
export PATH=$PATH:$PS3DEV/bin:$PS3DEV/ppu/bin
make          # gera komik.elf / .self
make pkg      # gera komik.pkg (instala em /dev_hdd0/game/KOMIK0001)
```

## Compilar e testar no PC

```sh
make -f Makefile.host test      # precisa de gcc, python3 e Pillow (pip install pillow)
```

`tests/host_platform.c` troca o hardware do PS3 por um "controle por script" e salva screenshots `.ppm`.
`tests/mock_komga.py` imita o Komga (autenticação, paginação, JSON, chunked, página WebP, PATCH de progresso).

## Arquitetura

```
main.c ── platform.h ──┬─ platform_ps3.c   (RSX + pad + rede)       [PS3]
   │                   └─ tests/host_platform.c                      [testes]
   └─ app.c  (listas, estados, sincronização)
        ├─ reader.c  (página atual, zoom, pan, modo manga)  ── image.c (stb_image + reamostragem por área)
        ├─ progress.c  (progress.json: cache local + fila de envio)
        └─ source.h  ◄── interface única
              ├─ source_local.c   (pasta de CBZ, miniz)
              └─ source_komga.c   (REST do Komga) ── http.c (HTTP/1.1 sobre sockets BSD)
```

O leitor só conhece `Source`: `list_series`, `list_books`, `open_book`, `get_page`, `put_progress`.
Para o Komga, `get_page` é `GET /api/v1/books/{id}/pages/{n}`; se a imagem for WebP/AVIF (que o `stb_image` não lê)
o leitor repete o pedido com `?convert=jpeg` e o servidor converte.

## Como o progresso sincroniza

1. Cada virada de página grava `{página, total, concluído, dirty}` em `progress.json` (chave `komga:<idDoLivro>`).
2. Entradas `dirty` são enviadas com `PATCH /api/v1/books/{id}/read-progress` (`{"page":N}` com N 1-based, ou `{"completed":true}` na última página):
   ao fechar o livro, a cada 15 s lendo, ao apertar `START` e ao abrir/fechar o app.
3. Sem rede o app continua lendo; a entrada fica `dirty` (aparece com `*` na lista) e é reenviada na próxima tentativa (backoff de 60 s).
4. Ao abrir um livro: **alteração local ainda não enviada vence**; senão vale o progresso do servidor; livro concluído recomeça da página 1.

## Limitações conhecidas (v0.1)

- Fonte 8×8 só com ASCII: títulos com acentos/japonês aparecem com `?`. (Próximo passo: FreeType com a fonte do sistema.)
- Rede e decodificação bloqueiam a interface (o app mostra "Carregando..."). Rede com timeout de 5 s.
- Sem miniaturas ainda (`get_thumb` já existe no cliente Komga e está testado).
- CBR/RAR e PDF não são suportados; converta para CBZ ou deixe o Komga servir (o Komga entrega PDF/EPUB como páginas).
- Não verificado em hardware: semântica do timeout de socket (`SO_RCVTIMEO` em µs), `gethostbyname`, uso de RAM com páginas grandes.

## Roadmap

- **v0.2**: capas (miniaturas em cache no HD), pré-carregamento da próxima página em thread (`sysThreadCreate`), FreeType.
- **v0.3**: envio de progresso em thread, "continuar lendo" (`/api/v1/books/ondeck`), busca.
- Texturas via RSX (`rsxSetTransferScale`) para zoom/rolagem suaves em vez de reamostragem na CPU.

## Licenças

Código do projeto: sua escolha. Embutidos em `third_party/`: miniz (MIT), stb_image (domínio público/MIT),
cJSON (MIT), font8x8 (domínio público).
