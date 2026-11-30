# BitChord 1.10.1 para Linux

**Port não oficial.** Esta compilação combina a versão oficial v1.10.1
com o cliente Electron do BitChord e o trabalho de paridade do PR #1908.
Não é pacote oficial BitChord e não é assinado pela equipe original.

## Baixar (Linux x86-64)

Página **Releases** deste repositório:

- **AppImage** — `BitChord-1.10.1-linux-x86_64.AppImage`
  `chmod +x BitChord-1.10.1-linux-x86_64.AppImage && ./BitChord-1.10.1-linux-x86_64.AppImage`
  Em distros que bloqueiam user namespaces (ex. Ubuntu 24.04+): use o
  `.deb` ou inicie com `--no-sandbox`. Sem FUSE 2: `--appimage-extract-and-run`.
- **Debian/Ubuntu** — `BitChord-1.10.1-linux-amd64.deb`
  `sudo apt install ./BitChord-1.10.1-linux-amd64.deb` (binário `bitchord`)
- **Tarball otimizado (linux-unpacked)** — `bitchord-linux-1.10.1-optimized-linux-unpacked.tar.gz`
  `tar xf ... && ./bitchord` (no Wayland pode precisar `--ozone-platform=x11`
  ou `--disable-vulkan`; `--no-sandbox` conforme a distro)
- **Fonte** — `bitchord-linux-1.10.1-source.tar.gz`, ou `git clone` deste repo.
- **Integridade** — `SHA256SUMS`: `sha256sum -c SHA256SUMS`.

Requisitos: Linux x86-64; streaming depende de rede e serviços conectados.
Offline: faixas baixadas ficam no Cache Storage do app; teste offline antes
de depender. Música/contas dependem dos serviços conectados; Drive sync
exige OAuth configurado. Sem Android Auto, Wear OS, Chromecast nem saída
USB exclusiva do Android. Builds **sem assinatura de código**.

Licença **GPLv3** (`LICENSE`); mantenha avisos de copyright e este aviso de
port não oficial. O código compartilhado em Kotlin/JS já está incluído
no arquivo-fonte.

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
