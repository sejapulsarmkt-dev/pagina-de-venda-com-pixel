# Como publicamos o site da NK de graça com o domínio dela (nkadv.com.br)

Resumo: hospedagem grátis no **Netlify** + domínio que ela já tinha na **Locaweb**, só trocando o DNS. O e-mail dela continuou na Locaweb.

## 1. Colocar o site no ar (Netlify, grátis)
1. Abrir https://app.netlify.com/drop e arrastar a **pasta** do site (com `index.html` na raiz da pasta).
2. Criar conta / entrar e clicar em **claim** (reivindicar) para o site não sumir em 1 hora.
3. Renomear o site: Project configuration → General → Change project name (ex.: `nkadvocacia` → nkadvocacia.netlify.app).
4. Deixar público: Project configuration → General → **Visitor access** → Public. (Se ficar privado, o link dá erro 401.)
5. NÃO clicar em "comprar domínio" no Netlify: o domínio já é do cliente.

## 2. Ligar o domínio próprio
1. No Netlify: Domain management → **Add a domain** → digitar `nkadv.com.br` → confirmar que já é dono ("Add domain"/"Verify").
2. Na Locaweb, painel de DNS: https://painel-dns.locaweb.com.br/SEU-DOMINIO (para a NK: https://painel-dns.locaweb.com.br/nkadv.com.br). Entrada pela central: https://central.locaweb.com.br
3. Mudar só estes dois registros:
   - Tipo **A**, nome `@` (o domínio sem www) → `75.2.60.5`
   - Tipo **CNAME**, nome `www` → `nkadvocacia.netlify.app` (o endereço .netlify.app do site)
4. **Não mexer** nos registros MX nem nos de webmail/e-mail, e **não excluir** a hospedagem na Locaweb se o e-mail estiver ligado a ela.

## 3. HTTPS (cadeado)
- Nas primeiras horas o navegador pode avisar "página não segura": é normal enquanto o DNS propaga.
- Depois, no Netlify: Domain management → HTTPS → **Verify DNS configuration** → **Provision certificate**. É grátis (Let's Encrypt).

## 4. Aparecer no Google (opcional)
- O Netlify não coloca no Google sozinho. Para acelerar: https://search.google.com/search-console → adicionar a propriedade do domínio → verificar por registro TXT no mesmo painel de DNS da Locaweb → pedir indexação da página inicial.

## 5. Pixel
- O ID fica no bloco `CONFIG` no topo do `index.html` (`PIXEL_ID: '...'`). Depois de trocar, arrastar a pasta de novo no Netlify: Deploys → arrastar a pasta (atualiza o mesmo site e o mesmo domínio).
- No Meta, verificar o domínio em Configurações do negócio → Segurança da marca → Domínios (também por registro TXT na Locaweb).
