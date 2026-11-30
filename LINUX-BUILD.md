# BitChord para Linux

Esta compilação experimental combina a base Electron do projeto, commit
`8affb62e053a7441067683143b7c266aec5642e2`, com a tag
`v1.10.1` (commit `f4170ce2e101b8550592bd301bc367dc74984a9a`) e a
correção de empacotamento Linux do PR #2070. A versão usa o player web
embutido no aplicativo. Os recursos específicos do Android dependem de
implementações próprias para desktop.

Para compilar em Linux x86-64, use Node.js 22 ou superior e pnpm 12.11.2.
O empacotamento baixa o Electron e as ferramentas de distribuição.

```bash
cd web
pnpm install --frozen-lockfile
VITE_PARTY_SERVER_URL=https://bitchord-listen-together.onrender.com \
  pnpm --filter @bitchord/desktop build:app
cd desktop
pnpm exec electron-builder --linux AppImage deb --x64 --publish never
```

Os pacotes ficam em `web/desktop/release/`. O AppImage pode ser executado
depois de receber permissão de execução. O pacote `.deb` foi preparado
para o formato Debian e pode ser inspecionado antes de instalar.

O código segue a licença GPLv3. Consulte `LICENSE`.
