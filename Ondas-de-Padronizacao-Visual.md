> Registro histórico de lotes. Não comprova conformidade de todas as imagens atuais. Referência vigente: [[Estado-Atual]] (01/10/2026).

# Ondas de Padronização Visual da Vitrine

Padrão oficial: imagens **400×400 px (1:1)**, produto centralizado, fundo branco puro **`#FFFFFF`** estrito, cache-buster `?t=<timestamp>`, selo verde "Curadoria HD" (`checkmark.seal.fill`).

| Onda | Escopo | Volume | Issue |
|---|---|---|---|
| 1 — Fundos pretos/cinzas | Packshots de estúdio no lugar de fundos opacos e sombras | 34 produtos | — |
| 2 — Fundos coloridos de encarte | Azul-petróleo Mateus, faixas verdes e gôndolas → packshots de estúdio | 42 produtos | #14 |
| 3 — Off-white e URLs quebradas | Desvios sutis de tom + URLs legadas padronizados no `#FFFFFF` estrito | 96 produtos | #15 |

Resultado: **100% de conformidade visual** em toda a vitrine (ver `README.md` e commits `9c24492`, `c983c35`).

A curadoria é feita no backend (Google Imagens via Playwright, Issues #68–#70); o app apenas consome e exibe o badge.
