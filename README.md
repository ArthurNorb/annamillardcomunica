# Anna Millard Portfolio

Portfolio profissional de Anna Millard, jornalista especializada em storytelling, SEO, assessoria de imprensa e produção audiovisual.

## 🚀 Tecnologias

- [Astro](https://astro.build) - Framework estático
- [React](https://react.dev) - Componentes interativos
- [Tailwind CSS](https://tailwindcss.com) - Estilização
- [React Icons](https://react-icons.github.io/react-icons) - Ícones

## 🎨 Design System

- **Cores**:
  - Fundo: `#F7F5F0` (creme)
  - Texto/primária: `#1B1F3B` (azul‑naval)
  - Destaque: `#CBA135` (dourado/mostarda)
- **Tipografia**:
  - Títulos: Playfair Display (serif)
  - Corpo: Inter (sans‑serif)
- **Layout**: Minimalista, elegante, com amplo espaçamento e elementos geométricos sutis.

## 📁 Estrutura do Projeto

```
src/
├── components/     # Componentes Astro/React
├── layouts/        # Layout principal
├── pages/          # Páginas (index.astro)
├── styles/         # Estilos globais (global.css)
└── assets/         # Imagens, fontes, etc.
public/             # Arquivos estáticos (favicon, CV)
```

## 🛠️ Desenvolvimento

1. **Instalar dependências**:
   ```bash
   npm install
   ```

2. **Rodar servidor de desenvolvimento**:
   ```bash
   npm run dev
   ```

3. **Abrir no navegador**:
   ```
   http://localhost:4321
   ```

4. **Build para produção**:
   ```bash
   npm run build
   ```
   A saída estará em `dist/`.

## 🚀 Implantação

O site é estático e pode ser implantado em qualquer serviço de hospedagem de arquivos:

- **Vercel**: `vercel deploy`
- **Netlify**: `netlify deploy`
- **GitHub Pages**: Ações do GitHub

## ✨ Personalização

1. **Conteúdo**: Edite os componentes em `src/components/` para atualizar textos, experiências, habilidades, etc.
2. **Imagens**: Substitua os placeholders em `public/` e atualize as referências nos componentes.
3. **CV**: Substitua `public/cv.pdf` pelo currículo real.
4. **Cores e fontes**: Ajuste em `tailwind.config.mjs` e `src/styles/global.css`.

## 📄 Licença

Este projeto é de uso pessoal. Sinta‑se à vontade para adaptá‑lo para seu próprio portfólio.

---

Desenvolvido com ❤️ e Astro.