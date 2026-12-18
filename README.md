# Páginas de Quinta — PWA Clube do Livro

Arquivos incluídos neste ZIP:
- `index.html` — Aplicação completa (temas claro e escuro, spoiler gates, Meu Caderno, BibliON, Encontro, Estante & Voto, fila offline e sincronização via Firebase Realtime Database).
- `manifest.json` — Configuração PWA para instalação no Android, desktop e iOS (via "Adicionar à Tela de Início").
- `service-worker.js` — Cache offline dos arquivos estáticos.
- `icon-192.png` e `icon-512.png` — Ícones prontos para o manifesto.

## Como publicar e testar
1. Extraia os arquivos em uma pasta e publique via **GitHub Pages** (HTTPS é obrigatório para PWA).
2. Abra a URL no navegador e instale o app.
3. Na aba **BibliON**, informe a URL do seu **Firebase Realtime Database** e o **Código da sala** para sincronizar entre aparelhos.
