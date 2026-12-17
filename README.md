# Duarte PDF Tools V1.0

Aplicação web estática de Ângelo Braga Duarte, com oito ferramentas PDF: unir, compactar, converter para DOCX (texto editável), PNG e JPG, converter imagens para PDF, extrair páginas e girar.

## Executar
Extraia o ZIP e abra index.html em um navegador atualizado com internet. Se o navegador bloquear módulos ou workers ao abrir um arquivo local, execute um servidor HTTP local (por exemplo, `python -m http.server 8000` na pasta) ou publique em hospedagem estática.
As bibliotecas PDF-lib, PDF.js e JSZip são carregadas de CDN; os PDFs e imagens são processados pelo navegador, não enviados por esta aplicação a um servidor de conversão.

## Publicar
Envie index.html, style.css, script.js e README.md ao novo repositório. Na Cloudflare Workers com Git, use:
- Build: `mkdir -p dist && cp index.html style.css script.js dist/`
- Deploy: `npx wrangler deploy --assets=./dist --name=duarte-pdf-tools --compatibility-date=2026-12-17`

## Limitações
- PDF para DOCX extrai texto, não reproduz fielmente formatação, imagens, tabelas ou colunas e não oferece OCR. PDFs sem texto selecionável podem não ser convertidos.
- Compactação transforma páginas em JPEG, perdendo texto selecionável, links, formulários e assinaturas. Se não reduzir, entrega o original e informa isso.
- PDFs protegidos, assinados ou com formulários interativos precisam de cautela; cópia de páginas pode perder recursos. Guarde originais.
- Arquivos muito grandes podem exigir memória e tempo; exportação de imagens usa ZIP e limita resolução de páginas gigantes.
- Apoio voluntário via Pix com QR Code e código copia e cola, sem pagamento obrigatório. Não há processamento de pagamento nem confirmação automática. Nenhum analytics ou anúncio nesta versão.

Dependências: PDF-lib 1.17.1, PDF.js 4.10.38, JSZip 3.10.1. Verifique licenças e atualizações antes de publicar.
