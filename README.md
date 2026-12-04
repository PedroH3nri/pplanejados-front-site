# Site público (Vue 3 · Vite, estático)

Portfólio, serviços em 3D e avaliações dos clientes. Gera arquivos estáticos servidos pelo Nginx.
Só lê endpoints públicos da API (portfólio publicado e avaliações aprovadas). Regras em [`CLAUDE.md`](CLAUDE.md).

```
src/
├── components/global/   # cards/, navbar/ e demais peças padrão do site
├── modules/<modulo>/    # portfolio/, servicos/ (3D), avaliacoes/
│   ├── components/  views/  services/
├── router/  services/  styles/
```

```bash
npm ci
npm run dev
npm test && npm run build
```
