# Totem de Impressão Autônoma 24h — Frontend

Ticket: WIL-47 (frontend) · Backend: WIL-46 · Projeto: WIL-48 (Toten)

Projeto independente do MK Gestão, do Site MK Negócios e do CyberCoffe. Este
diretório (`totem/`) contém apenas o frontend do totem.

## Fluxo

O cliente lê o QR code do totem, abre a página no celular, envia o arquivo,
ajusta o layout e a quantidade de cópias, paga via Pix e retira a impressão no
totem.

## Rotas (hash router, `src/router.ts`)

| Rota | Tela |
|------|------|
| `#/` | Página de demonstração |
| `#/totem/:code` | Tela do totem (16:9, sem toque): QR rotativo, fila, preços, status da impressora |
| `#/t/:code?t=token` | Entrada pelo QR, cria o pedido em rascunho |
| `#/pedido/:id` | Pedido no celular: envio → layout → Pix → acompanhamento → resultado |

## Estrutura

- `src/api/`: contrato (`contract.ts`), adaptador HTTP (`http.ts`) e modo demo (`demo.ts`)
- `src/pages/`: `KioskScreen`, `EntryPage`, `OrderPage` e as etapas em `pages/mobile/`
- `src/lib/`: preço, formatação, QR e status da impressora (testados em `tests/lib.test.ts`)

O contrato da API segue os Resources do backend (`app/Http/Resources/Totem/*`, worktree `totem-back`).

## Verificação (da raiz do repositório)

```
node --experimental-strip-types --test totem/tests/lib.test.ts
npx vue-tsc --noEmit -p totem/tsconfig.json
npx vite build --config totem/vite.config.ts
```

## Worktrees

| Worktree | Branch | Ticket |
|----------|--------|--------|
| totem-front | `willkurata/totem-front` | WIL-47 |
| totem-back | `willkurata/totem-back` | WIL-46 |
