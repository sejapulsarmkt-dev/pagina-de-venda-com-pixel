# pagina-de-venda-com-pixel

Landing pages estáticas para tráfego pago que qualificam o lead antes do WhatsApp e disparam o Meta Pixel.

| Pasta | Cliente | Status |
|---|---|---|
| `anexo-energia-solar/` | Anexo Energia Solar (Visconde do Rio Branco/MG) | falta o ID real do pixel |
| `nk-advocacia/` | NK – Nariman Klemonire Advocacia (Direito da Saúde, SP) | no ar em nkadv.com.br (Netlify) |
| `tonello-advocacia/` | Tonello Advocacia – Jacira Tonello (Londrina/PR) | falta o ID do pixel |

## Como editar
Cada `index.html` tem um bloco `CONFIG` no topo (WhatsApp, ID do pixel etc.). Troque ali.

## Eventos do pixel
- `PageView` ao abrir
- `Lead` só para quem passa no questionário (perfil qualificado)
- `LeadForaDoPerfil` (custom) para quem não se encaixa
- `Contact` ao clicar no WhatsApp
- `AssistiuVideo` (custom) ao ativar o som do vídeo

Na NK (saúde) nenhuma resposta do formulário é enviada ao Meta.

## Publicar
Arraste a pasta da página em https://app.netlify.com/drop (ou conecte este repositório ao Netlify, apontando a pasta como diretório de publicação).
