# Portfólio de Túlio Gabriel Domingos

Projeto em React 19 e Vite, com conteúdo, componentes e estilos em português do Brasil. Inspirado na apresentação editorial do site de Michael Pumo, com identidade visual e composição próprias.

## Executar

Requer Node.js 20.19+ ou 22.12+.

```sh
npm install
npm run dev
```

## Gerar versão de produção

```sh
npm run build
npm run preview
```

O resultado fica em `dist/`, pronto para hospedagem estática.

## Editar

- `src/principal.jsx`: informações, seções, entregas, experiências e interações.
- `src/estilos.css`: cores, tipografia, temas e regras responsivas.
- `public/tulio.jpg`: foto fornecida.
- `public/curriculo-tulio.pdf`: currículo para download.

Os dados profissionais foram extraídos do currículo fornecido. As entregas representam atuação nas empresas, sem atribuição de autoria exclusiva ou demos públicas. O link do LinkedIn foi atualizado para https://www.linkedin.com/in/tulio-gabriel-net, conforme informado pelo titular.

O botão de contato abre o aplicativo de e-mail do visitante. Não há formulário com servidor. A cópia de e-mail usa a API de área de transferência em contexto seguro. As fontes Google têm alternativas locais em caso de indisponibilidade.
