# DWeb Studio - Site pronto para GitHub Pages

Arquivos inclusos:
- `index.html` — site completo em uma página.
- `favicon.svg` — ícone/logo do site.

## Como publicar no GitHub Pages
1. Crie um repositório no GitHub, por exemplo: `dweb-studio`.
2. Envie o arquivo `index.html` e `favicon.svg` para a raiz do repositório.
3. Vá em **Settings > Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**.
5. Selecione a branch `main` e a pasta `/root`.
6. Salve e aguarde o link ser gerado.

## Onde alterar o WhatsApp
No final do `index.html`, procure por:

```js
const WHATSAPP_NUMBER = '555191553919';
```

Troque pelo número desejado no formato: `55 + DDD + número`.

## Onde alterar preços
Procure pelas seções dos planos no HTML:
- Essencial: R$249
- Profissional: R$399
- Premium: R$699

E também pelo simulador na tag `<select id="type">`.
