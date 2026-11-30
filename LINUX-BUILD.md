# BitChord 1.10.1 para Linux

Esta compilação combina a versão oficial v1.10.1 com o cliente Electron
do BitChord e o trabalho de paridade do PR #1908. O código compartilhado
em Kotlin/JS já está incluído no arquivo-fonte.

O aplicativo tem player, Rádio, biblioteca local, cache de faixas para
uso offline, Replay, Replay Year, temporizador e backup em arquivo.
A disponibilidade de músicas e os recursos de contas dependem dos
serviços conectados. A sincronização do Google Drive requer um aplicativo
OAuth configurado. Integrações de Android Auto, Wear OS, Chromecast e a
saída USB exclusiva do Android ainda não estão disponíveis nesta edição.

## Compilar

Use Linux x86-64, Node.js 22 ou superior e pnpm 12.11.2. O empacotador baixa
o Electron e as ferramentas de distribuição.

```bash
cd web
pnpm install --frozen-lockfile
pnpm -r typecheck
pnpm -r test
VITE_PARTY_SERVER_URL=https://bitchord-listen-together.onrender.com \
  pnpm --filter @bitchord/desktop build:app
cd desktop
pnpm exec electron-builder --linux AppImage --x64 --publish never
```

O AppImage fica em `web/desktop/release/`. Para iniciar em uma distribuição
sem FUSE 2, execute o arquivo com o argumento `--appimage-extract-and-run`.

Este port usa a licença GPLv3. Consulte `LICENSE`.
