# Batidas do Fellype

Landing page estática pronta para GitHub e Vercel.

## Conteúdo
- `index.html`: página principal.
- `assets/`: fotos fornecidas para morango, maracujá, açaí e divulgação.
- `vercel.json`: configuração simples para hospedagem estática na Vercel.

## Preços cadastrados
- Morango: R$ 15,00
- Maracujá: R$ 15,00
- Açaí: R$ 20,00

## WhatsApp
Todos os botões abrem uma conversa com `+55 73 98212-8239`, com mensagem inicial relacionada ao pedido.

## Publicar no GitHub e Vercel
1. Crie um repositório no GitHub (por exemplo: `batidas-do-fellype`).
2. Envie todos os arquivos e pastas deste projeto para a raiz do repositório.
3. Na Vercel, escolha **Add New → Project** e importe o repositório do GitHub.
4. Como é um site HTML estático, não precisa de framework nem comando de build. Deixe o diretório raiz como `./` e faça o deploy.

Também é possível publicar usando a Vercel CLI:
```bash
npx vercel
```

Para publicar em produção:
```bash
npx vercel --prod
```
