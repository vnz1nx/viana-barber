# Viana Barber — Landing Page

**Demo online:** [viana-barber.vercel.app](https://viana-barber.vercel.app)

![Preview de viana-barber](./docs/preview.png)

| Catálogo de Serviços | Planos Mensais & Conversão WhatsApp |
| :---: | :---: |
| ![Catálogo de Serviços](./docs/preview-2.png) | ![Planos Mensais & Conversão WhatsApp](./docs/preview-3.png) |


Site institucional e página de conversão para a barbearia **Viana Barber**, construído em **Next.js 14 (App Router) + TypeScript + Tailwind CSS**.

## O que é

Uma landing page moderna, responsiva e de carregamento rápido, projetada para apresentar a marca, os serviços, os planos mensais de assinatura e direcionar clientes diretamente para o agendamento via WhatsApp.

## Qual necessidade atende

Muitas barbearias dependem apenas do perfil no Instagram, o que dificulta para o cliente encontrar rapidamente tabela de preços, planos recorrentes, horário de funcionamento, endereço e link direto de agendamento. O projeto atende a essa necessidade centralizando todas as informações comerciais em uma página profissional otimizada para dispositivos móveis e pronta para publicação na Vercel.

## O que oferece

- **Navegação responsiva (`Nav`, `MobileMenu`):** menu fixo para desktop e menu dedicado para celular.
- **Hero e posicionamento da marca (`Hero`, `Sobre`):** apresentação visual da barbearia e dos 4 pilares de atendimento (*Cuidado, Presença, Identidade e Acabamento*).
- **Catálogo de serviços com preços (`Servicos`):** listagem clara de cortes, barba na máquina/navalha, sobrancelha, luzes, nevou, pigmentação e hidratação.
- **Planos mensais recorrentes (`Planos`):** comparativo de assinaturas (*Plano Barba, Cortes, Luxo e Prime*) com destaque visual para os planos recomendados.
- **Conversão direta no WhatsApp (`CTAStrip`, `StickyWhats`, `Contato`):** botões de chamada para ação e botão flutuante com mensagem pré-preenchida, além de endereço, horário e link para o Instagram (`@viana.barber__`).
- **Configuração centralizada (`src/lib/data.ts`):** todos os dados editáveis (WhatsApp, endereço, horários, preços, planos e imagens) concentrados em um único arquivo TypeScript.

## Como usar

### Requisitos
- **Node.js 18+** e **npm**

### Instalação e execução local
```bash
# 1. Clonar o repositório
git clone https://github.com/vnz1nx/viana-barber.git
cd viana-barber

# 2. Instalar dependências
npm install

# 3. Iniciar servidor de desenvolvimento
npm run dev
```

Abra [http://localhost:3000](http://localhost:3000) no navegador.

### Build de produção
```bash
npm run build
npm start
```

### Personalização dos dados
Para atualizar telefone, WhatsApp, endereço, horários, serviços ou valores dos planos, edite apenas o arquivo **`src/lib/data.ts`**.

### Stack principal
- **Framework:** Next.js 14 (App Router), React 18, TypeScript
- **Estilização:** Tailwind CSS, PostCSS
- **Deploy:** Pronto para publicação direta na Vercel

## Decisões Técnicas & Aprendizados

- **Dados isolados em um único módulo tipado (`src/lib/data.ts`):** separar conteúdo comercial (serviços, planos, WhatsApp, horários) dos componentes React permite atualizar preços e campanhas sem risco de quebrar o layout.
- **Next.js App Router + geração estática:** a landing page é 100% pré-renderizada como conteúdo estático (`○ Static`), garantindo carregamento imediato no 4G onde a maioria dos clientes da barbearia acessa pelo Instagram.
- **Conversão com atrito mínimo:** o botão flutuante (`StickyWhats`) já abre o WhatsApp com mensagem pré-preenchida, reduzindo etapas entre ver o preço e marcar horário.
