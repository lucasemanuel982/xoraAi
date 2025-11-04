# Xora AI Video Editor

Landing page moderna e responsiva para o Xora AI Video Editor - uma plataforma SaaS de edição de vídeo com inteligência artificial.

Link do projeto: https://xora-ai-brown.vercel.app/

## Sobre o Projeto

O Xora é uma landing page desenvolvida para apresentar um editor de vídeo com IA que oferece:
- Edição de vídeo automatizada por IA
- Colaboração em equipe
- Motor de nuvem ultrarrápido
- Suporte ao cliente 24/7
- Integração fácil e segurança de ponta

## Funcionalidades

- **Design Moderno**: Interface limpa e profissional com animações suaves
- **Totalmente Responsivo**: Adaptado para desktop, tablet e mobile
- **Navegação Suave**: Scroll suave entre seções usando react-scroll
- **Animações**: Transições e animações usando Framer Motion
- **Seções Completas**:
  - Header com navegação
  - Hero section com call-to-action
  - Features com destaque para funcionalidades principais
  - Pricing com planos mensais e anuais
  - FAQ com perguntas frequentes
  - Testimonials com depoimentos de clientes
  - Download section com links para diferentes plataformas
  - Footer com links e redes sociais

## Tecnologias Utilizadas

### Principais
- **React 18.3.1** - Biblioteca JavaScript para construção da interface
- **Vite 5.4.1** - Build tool e dev server rápido
- **Tailwind CSS 3.4.12** - Framework CSS utility-first
- **Framer Motion 12.23.24** - Biblioteca para animações

### Outras Dependências
- **react-scroll 1.9.0** - Navegação suave entre seções
- **react-countup 6.5.3** - Animação de contadores numéricos
- **clsx 2.1.1** - Utilidade para construção de classes CSS condicionais

### Dev Dependencies
- **ESLint** - Linter para garantir qualidade do código
- **PostCSS & Autoprefixer** - Processamento de CSS
- **TypeScript Types** - Tipos TypeScript para React

## Como Executar

### Pré-requisitos
- Node.js (versão 16 ou superior)
- npm ou yarn

### Instalação

1. Clone o repositório:
```bash
git clone https://github.com/lucasemanuel982/xora.git
cd xora
```

2. Instale as dependências:
```bash
npm install
```

3. Execute o servidor de desenvolvimento:
```bash
npm run dev
```

4. Acesse no navegador:
```
http://localhost:5173
```

## Personalização

### Cores e Estilos
As cores e estilos podem ser personalizados no arquivo `tailwind.config.js` e nos arquivos CSS globais.

### Conteúdo
O conteúdo das seções (features, planos, FAQ, depoimentos) está definido em `src/constants/index.jsx`.

### Imagens
As imagens estão localizadas na pasta `public/images/`. Você pode substituí-las mantendo os mesmos nomes ou atualizando as referências no código.
