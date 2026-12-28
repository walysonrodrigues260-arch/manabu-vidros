# Manabu no GitHub Pages (dados continuam no Google)

A tela fica no GitHub; o banco (planilha) e as fotos (Drive) continuam no Apps Script.

1. Apps Script: cole o Code.gs novo (tem doPost e ?ping=1), Esquadrias.gs e o Index.html; Implantar > Gerenciar implantações > lápis > Nova versão. Acesso: Qualquer pessoa.
2. Teste: abra SEU_LINK_EXEC?ping=1 no navegador. Tem que aparecer {"ok":true,"app":"manabu"}.
3. Abra config.json e troque COLE_AQUI_O_LINK_EXEC pelo link /exec (começa com https://script.google.com/macros/s/ e termina em /exec).
4. GitHub: crie um repositório e suba index.html e config.json. Settings > Pages > Branch main, pasta / (root).
5. Para atualizar: o index.html novo vai no Apps Script (como Index.html) e no GitHub. Suba também icon-180.png, icon-512.png e manifest.webmanifest (o ícone do atalho do iPhone vem deles).
Os links de visualização (?v=) e do Alan continuam abrindo pelo endereço do Apps Script; o site também aceita ?v=CÓDIGO.
