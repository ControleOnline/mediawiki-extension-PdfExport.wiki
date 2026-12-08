# Funcionamento

## Na tela

- "Baixar PDF" aparece só em páginas de conteúdo existentes, lidas normalmente: não aparece em páginas especiais, histórico, edição, diferenças ou revisões antigas.
- Lugares: aba da página (`#ca-pdfexport`), menu Ferramentas (`#t-pdfexport`) e, com `$wgPdfExportContentButton`, um botão no topo do conteúdo (`.pdfexport-content-button`).
- O link leva a `index.php?title=Página&action=pdf`. Essa URL pode ser usada em documentação e por agentes.

## `action=pdf`

Mostra a página normal (com `noindex`) e abre a janela de impressão quando tudo estiver pronto: imagens carregadas (as de carregamento tardio são forçadas) e diagramas Mermaid desenhados. Espera no máximo 10 segundos. O leitor escolhe "Salvar como PDF".

## No papel

- Cabeçalho com logo, nome da wiki e título da página; o título da skin é escondido para não repetir.
- Rodapé com a URL da página e a data.
- Menus, barras, rodapés da skin e links de edição escondidos.
- Links externos com o endereço entre parênteses; links legíveis em papel branco.
- Títulos não ficam sozinhos no fim da página; blocos configurados não são cortados.
- Galerias `mode="slideshow"`: todas as imagens aparecem em grade, não só a atual.

## Navegadores

Usa só `window.print()` e CSS de impressão, suportados por Chrome, Edge, Firefox e Safari (desktop e celular).
