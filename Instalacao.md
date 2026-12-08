# Instalação

1. Copie a extensão para `extensions/PdfExport` (clone ou arquivo da tag).
2. No `LocalSettings.php` (ou no arquivo de configuração versionado da wiki):

```php
wfLoadExtension( 'PdfExport' );
```

Requer MediaWiki 1.40 ou mais novo. Não altera o core.

## Configuração

Todas opcionais. As listas são **somadas** às padrão (não substituem).

| Variável | Padrão | Para quê |
| --- | --- | --- |
| `$wgPdfExportContentButton` | `false` | Também mostra "Baixar PDF" no topo do conteúdo, para skins que escondem as abas no celular. A skin pode esconder essa cópia em telas largas. |
| `$wgPdfExportLogo` | `null` | URL do logo do cabeçalho impresso. `null` usa o logo da wiki (`$wgLogos`). |
| `$wgPdfExportLogoInvert` | `false` | Inverte as cores do logo no papel (logo branco feito para fundo escuro). |
| `$wgPdfExportHideSelectors` | menus, barras e rodapés de Vector, Minerva e MonoBook | Seletores CSS escondidos no papel. Acrescente os da sua skin. |
| `$wgPdfExportPaperSelectors` | `html`, `body`, `#content` e afins | Seletores impressos com fundo branco e texto preto (skins escuras). |
| `$wgPdfExportAvoidBreakSelectors` | `figure`, `.thumb`, `li.gallerybox`, `.ext-mermaid`, `pre`, `blockquote`, `tr`, `img` | Blocos que nunca são cortados entre duas páginas. Acrescente as classes das suas predefinições (cards, passos, avisos). |

Exemplo (Central de Ajuda da Controle Online, skin escura própria):

```php
wfLoadExtension( 'PdfExport' );
$wgPdfExportContentButton = true;
$wgPdfExportLogoInvert = true;
$wgPdfExportHideSelectors = [ '.co-header', '.co-toolbar', '.co-drawer', '.co-hero', '.co-footer' ];
$wgPdfExportPaperSelectors = [ '.co-app', '.co-shell', '.co-content', '.co-article' ];
$wgPdfExportAvoidBreakSelectors = [ '.co-card', '.co-callout', '.co-step' ];
```
