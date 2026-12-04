# ciencio-web

Site de portfólio do **ciênc.io**, app de curiosidades científicas em português (Android, com código aberto, e uma versão para iPhone feita no Apple Developer Academy).

É um site estático (HTML e CSS, sem build), publicado pelo GitHub Pages.

## Publicar

1. No GitHub: **Settings → Pages**.
2. Em *Build and deployment*, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`.
3. Em um ou dois minutos o site fica em `https://dmrangel.github.io/ciencio-web/`.

## Ver localmente

Abra o `index.html` no navegador, ou rode um servidor simples na pasta:

```bash
python3 -m http.server 8000
```

e acesse `http://localhost:8000`. Prefira o servidor: abrindo o arquivo direto do disco, os links "Início" (`./`) mostram a pasta em vez da página.

## Páginas de privacidade e suporte

O app abre estas páginas na tela de Ajustes:

- `privacidade.html`: política de privacidade (o app não coleta dados; tudo fica no aparelho).
- `suporte.html`: perguntas frequentes e contato com o desenvolvedor.

As duas usam o estilo de `documento.css`. Se a política mudar, atualize a data no topo da página.

## Cuidados

- **Não renomeie as páginas nem mude o domínio sem atualizar os apps.** Os apps iOS e Android abrem `suporte.html` e `privacidade.html` por endereço fixo (em `Preferencias.swift` e `Preferencias.kt`), e a página da loja também aponta para elas.
- **O site não carrega nada de terceiros.** As fontes Inter e Space Grotesk ficam em `fonts/` (licença OFL, textos na mesma pasta), e uma política de segurança (`Content-Security-Policy`) em cada página bloqueia scripts e recursos externos. Se precisar de algo externo, ajuste essa linha e a seção "Este site" da política de privacidade.
- **A política de privacidade e o suporte descrevem o app Android**, distribuído pelas releases do `ciencio-android`. Se o app mudar o que faz com dados (um serviço novo, por exemplo), atualize a política e a data no topo antes de lançar a versão.
