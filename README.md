# Gerador de Descrição de Produto com IA

## Publicar no GitHub Pages (automático)
1. Confirme que o `vite.config.ts` tem `base: '/descricao-produto-2/'` (já está).
2. Faça **commit/push** no branch `main`.
3. No GitHub, em **Settings → Pages**, selecione **Source = GitHub Actions**.
4. Acompanhe o deploy na aba **Actions**.

URL prevista: `https://<seu-usuario>.github.io/descricao-produto-2/`

### Comandos locais (opcional)
```bash
npm ci
npm run dev
npm run build -- --base=/descricao-produto-2/
```

> Segurança: não exponha sua `GEMINI_API_KEY` no front-end em produção. Use um backend/proxy.
