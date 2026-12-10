# BitChord 1.10.1 para Windows 11 (portátil)

**Port não oficial.** Mesmo código do port Linux deste repositório: v1.10.1
com o cliente Electron e o trabalho de paridade do PR #1908. Não é pacote
oficial BitChord e não é assinado pela equipe original.

## Baixar

Página **Releases** deste repositório:

- `BitChord-1.10.1-win-x64.zip` — descompacte e execute `BitChord.exe`.
- `SHA256SUMS-Windows.txt` — conferência: `certutil -hashfile BitChord-1.10.1-win-x64.zip SHA256`.

Requisitos: Windows 11 x64 (também funciona no Windows 10 x64). O ZIP é
portátil: não instala, não escreve no registro e pode ficar em qualquer pasta.
O perfil do aplicativo fica em `%APPDATA%\bitchord`.

Como não há assinatura de código, o Windows SmartScreen pode avisar na primeira
execução. Confira o hash, escolha **Mais informações** → **Executar assim mesmo**.
O mesmo vale para o Microsoft Defender: use a verificação de hash como referência.

Para atualizar, substitua os arquivos do ZIP; faça uma cópia de
`%APPDATA%\bitchord` antes se quiser preservar configurações e cache.

## Compilar

O build é feito no GitHub Actions, em um runner Windows, pelo workflow
`.github/workflows/windows-portable.yml` (disparo manual). Também dá para
compilar localmente com Node.js 22+, pnpm 12.11.2 e Windows x64:

```powershell
cd web
pnpm install --frozen-lockfile
$env:VITE_PARTY_SERVER_URL = "https://bitchord-listen-together.onrender.com"
pnpm --filter @bitchord/desktop build:app
cd desktop
pnpm exec electron-builder --win zip --x64 --publish never
```

O ZIP fica em `web/desktop/release/`. A variável de repositório
`VITE_PARTY_SERVER_URL` precisa estar configurada para o build em CI.

Este port usa a licença GPLv3. Consulte `LICENSE`.
