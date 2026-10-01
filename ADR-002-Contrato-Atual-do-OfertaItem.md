# ADR 002: Contrato Atual do OfertaItem (supersede ADR-001 parcial)

## Contexto
O ADR-001 definiu `id = produto + loja` (composto) e `validade` obrigatória. A evolução do backend e do app exigiu mudanças.

## Decisão (estado atual, verificado em 01/10/2026)
1. **ID via Firestore:** `@DocumentID var id: String?` — ID único do documento, sem composição manual.
2. **`validade: String?` opcional** — ofertas sem validade não quebram o decode.
3. **Novos campos:** `produtoId` (`produto_id`), `loja`, `supermercadoId` (`supermercado_id`) — base do carrossel de lojas e do Produto ID (#12).
4. **`imagemURL: URL?`** (`imagem_url`) — imagem opcional; curadoria visa 400×400 branco, mas ingestão e dados legados podem usar 200×200.
5. **Expiração:** `expiraEm: Date?` (`expira_em`), filtro no servidor e cliente; documentos sem o campo não entram na consulta.
6. **9 categorias oficiais** com fallback `?? .alimentos` (ver Blindagem-do-Decoder).

## Consequências
- A seção "Contrato de Dados" do ADR-001 fica como **histórico**; este ADR é a referência vigente.
- Qualquer mudança de chave no Firestore exige atualização conjunta: `salvar_produto_e_oferta` (backend) ↔ `CodingKeys` (app).

## Limitações vigentes

`supermercado_ids` ainda não é decodificado nem usado no filtro. Histórico de preços e notificações não estão implementados. Veja [[Estado-Atual]].
