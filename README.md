# NZ-Creator — atualizações

Feed assinado do [NZ-Creator](https://github.com/NZ-Apps/NZ-Creator).

- `latest.json` — manifesto da versão mais recente.
- `latest.json.sig` — assinatura detached ECDSA P-256/SHA-256 (Base64 do DER).
- Releases `v*` — instaladores `NZ-Creator-<versão>-setup.exe` e `SHA256SUMS.txt`.

O app consulta
`https://raw.githubusercontent.com/NZ-Apps/NZ-Creator-updates/main/latest.json`
e só instala depois de validar assinatura, SHA-256 e tamanho.

Não edite `latest.json` à mão: use `tools/NZCreator.UpdateSigner` ou o workflow de
release do repositório principal.
