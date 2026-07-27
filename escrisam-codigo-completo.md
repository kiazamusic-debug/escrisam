# Escrisam Papéis — Loja Virtual Moderna

> Código-fonte completo do projeto Next.js 16 recriado para a Escrisam Papéis.
> Gerado em: 27/07/2026 20:40

## Stack
- **Framework**: Next.js 16 (App Router) + TypeScript 5
- **Estilo**: Tailwind CSS 4 + shadcn/ui
- **Estado**: Zustand com persistência (carrinho e wishlist)
- **Toasts**: Sonner • **Ícones**: Lucide + SVGs animados próprios
- **Fontes**: Inter (corpo) + Lora (serif) + Plus Jakarta Sans (display)

## Paleta de cores
- **Azul claro** (#38BDF8 / sky-400) — primária
- **Preto** (#0A0A0A) — texto e footer
- **Branco** (#FFFFFF) — fundo
- **Laranja** (#F97316 / orange-500) — accent / ofertas

## Estrutura de arquivos
```
src/
├── app/
│   ├── layout.tsx          # Layout raiz + fontes + metadata
│   ├── page.tsx            # Página única com roteamento por estado
│   └── globals.css         # Tema Kraft→Azul/Laranja + animações
├── lib/
│   ├── types.ts            # Tipos TypeScript
│   ├── products.ts         # Catálogo (24 produtos) + categorias
│   └── store.ts            # Zustand (cart, wishlist, navegação)
└── components/store/
    ├── header.tsx          # Topbar + logo + busca + menu mega
    ├── footer.tsx          # Newsletter + colunas + pagamentos
    ├── hero-slider.tsx     # Slider com 3 slides + ícones
    ├── category-grid.tsx   # Grid visual de categorias
    ├── product-card.tsx    # Card com hover actions
    ├── product-carousel.tsx# Carrossel horizontal
    ├── cart-drawer.tsx     # Drawer lateral do carrinho
    ├── search-dialog.tsx   # Busca modal com atalho /
    ├── quick-view-dialog.tsx # Modal de visualização rápida
    ├── stationery-icons.tsx# 10 SVGs animados de papelaria
    ├── whatsapp-float.tsx  # Botão flutuante WhatsApp
    └── views/
        ├── home-view.tsx
        ├── category-view.tsx
        ├── product-view.tsx
        ├── about-view.tsx
        ├── contact-view.tsx
        ├── checkout-view.tsx
        └── wishlist-view.tsx
```

---

## Como rodar localmente

```bash
# 1. Instalar dependências
bun install   # ou npm install

# 2. Rodar em desenvolvimento
bun run dev   # abre em http://localhost:3000

# 3. Build de produção
bun run build && bun run start
```

---

## Código-fonte

### 1. `src/app/layout.tsx`
*70 linhas*

```tsx
import type { Metadata } from "next";
import { Inter, Plus_Jakarta_Sans, Lora } from "next/font/google";
import "./globals.css";
import { Toaster } from "@/components/ui/sonner";

const sans = Inter({
  variable: "--font-geist-sans",
  subsets: ["latin"],
});

const display = Plus_Jakarta_Sans({
  variable: "--font-display",
  subsets: ["latin"],
  weight: ["500", "600", "700", "800"],
});

const serif = Lora({
  variable: "--font-serif",
  subsets: ["latin"],
  weight: ["400", "500", "600", "700"],
  style: ["normal", "italic"],
});

export const metadata: Metadata = {
  title: "Escrisam Papéis — Papéis, adesivos e acessórios para projetos criativos",
  description:
    "Loja especializada em papéis offset, kraft, adesivo, Colorplus, laminados e acessórios para artesanato, gráfica e projetos criativos em Goiânia/GO.",
  keywords: [
    "papel kraft",
    "papel color plus",
    "papel laminado",
    "papel offset",
    "papelaria",
    "artesanato",
    "gráfica",
    "Escrisam",
    "Goiânia",
  ],
  authors: [{ name: "Escrisam Papéis" }],
  openGraph: {
    title: "Escrisam Papéis",
    description: "Papéis, adesivos e acessórios para projetos criativos",
    siteName: "Escrisam Papéis",
    type: "website",
    locale: "pt_BR",
  },
  twitter: {
    card: "summary_large_image",
    title: "Escrisam Papéis",
    description: "Papéis, adesivos e acessórios para projetos criativos",
  },
};

export default function RootLayout({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) {
  return (
    <html lang="pt-BR" suppressHydrationWarning>
      <body
        className={`${sans.variable} ${display.variable} ${serif.variable} antialiased bg-background text-foreground`}
      >
        {children}
        <Toaster />
      </body>
    </html>
  );
}
```

---

### 2. `src/app/page.tsx`
*56 linhas*

```tsx
'use client';

import { useStore } from '@/lib/store';
import { Header } from '@/components/store/header';
import { Footer } from '@/components/store/footer';
import { CartDrawer } from '@/components/store/cart-drawer';
import { SearchDialog } from '@/components/store/search-dialog';
import { QuickViewDialog } from '@/components/store/quick-view-dialog';
import { WhatsAppFloat } from '@/components/store/whatsapp-float';
import { HomeView } from '@/components/store/views/home-view';
import { CategoryView } from '@/components/store/views/category-view';
import { ProductView } from '@/components/store/views/product-view';
import { AboutView } from '@/components/store/views/about-view';
import { ContactView } from '@/components/store/views/contact-view';
import { CheckoutView } from '@/components/store/views/checkout-view';
import { WishlistView } from '@/components/store/views/wishlist-view';

export default function Page() {
  const currentView = useStore((s) => s.currentView);

  const renderView = () => {
    switch (currentView.type) {
      case 'home':
        return <HomeView />;
      case 'category':
        return <CategoryView slug={currentView.slug} />;
      case 'product':
        return <ProductView slug={currentView.slug} />;
      case 'about':
        return <AboutView />;
      case 'contact':
        return <ContactView />;
      case 'checkout':
        return <CheckoutView />;
      case 'wishlist':
        return <WishlistView />;
      default:
        return <HomeView />;
    }
  };

  return (
    <div className="min-h-screen flex flex-col bg-background">
      <Header />
      <main className="flex-1">{renderView()}</main>
      <Footer />

      {/* Overlays */}
      <CartDrawer />
      <SearchDialog />
      <QuickViewDialog />
      <WhatsAppFloat />
    </div>
  );
}
```

---

### 3. `src/app/globals.css`
*328 linhas*

```css
@import "tailwindcss";
@import "tw-animate-css";

@custom-variant dark (&:is(.dark *));

@theme inline {
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --font-sans: var(--font-geist-sans);
  --font-mono: var(--font-geist-mono);
  --font-serif: var(--font-serif);
  --color-sidebar-ring: var(--sidebar-ring);
  --color-sidebar-border: var(--sidebar-border);
  --color-sidebar-accent-foreground: var(--sidebar-accent-foreground);
  --color-sidebar-accent: var(--sidebar-accent);
  --color-sidebar-primary-foreground: var(--sidebar-primary-foreground);
  --color-sidebar-primary: var(--sidebar-primary);
  --color-sidebar-foreground: var(--sidebar-foreground);
  --color-sidebar: var(--sidebar);
  --color-chart-5: var(--chart-5);
  --color-chart-4: var(--chart-4);
  --color-chart-3: var(--chart-3);
  --color-chart-2: var(--chart-2);
  --color-chart-1: var(--chart-1);
  --color-ring: var(--ring);
  --color-input: var(--input);
  --color-border: var(--border);
  --color-destructive: var(--destructive);
  --color-accent-foreground: var(--accent-foreground);
  --color-accent: var(--accent);
  --color-muted-foreground: var(--muted-foreground);
  --color-muted: var(--muted);
  --color-secondary-foreground: var(--secondary-foreground);
  --color-secondary: var(--secondary);
  --color-primary-foreground: var(--primary-foreground);
  --color-primary: var(--primary);
  --color-popover-foreground: var(--popover-foreground);
  --color-popover: var(--popover);
  --color-card-foreground: var(--card-foreground);
  --color-card: var(--card);
  --radius-sm: calc(var(--radius) - 4px);
  --radius-md: calc(var(--radius) - 2px);
  --radius-lg: var(--radius);
  --radius-xl: calc(var(--radius) + 4px);
}

:root {
  --radius: 0.5rem;
  /* Branco */
  --background: oklch(1 0 0);
  --foreground: oklch(0.13 0.005 250); /* Preto com leve tom neutro */

  --card: oklch(1 0 0);
  --card-foreground: oklch(0.13 0.005 250);

  --popover: oklch(1 0 0);
  --popover-foreground: oklch(0.13 0.005 250);

  /* Azul claro (#38BDF8 / sky-400) */
  --primary: oklch(0.72 0.16 230);
  --primary-foreground: oklch(1 0 0);

  /* Azul mais claro (#7DD3FC / sky-300) */
  --secondary: oklch(0.86 0.11 230);
  --secondary-foreground: oklch(0.13 0.005 250);

  --muted: oklch(0.97 0.012 230);
  --muted-foreground: oklch(0.45 0.02 250);

  /* Laranja (#F97316 / orange-500) */
  --accent: oklch(0.70 0.18 55);
  --accent-foreground: oklch(1 0 0);

  --destructive: oklch(0.58 0.22 27);
  --border: oklch(0.91 0.01 230);
  --input: oklch(0.91 0.01 230);
  --ring: oklch(0.72 0.16 230);

  --chart-1: oklch(0.72 0.16 230);
  --chart-2: oklch(0.70 0.18 55);
  --chart-3: oklch(0.86 0.11 230);
  --chart-4: oklch(0.58 0.20 35);
  --chart-5: oklch(0.55 0.13 230);

  --sidebar: oklch(0.99 0.005 230);
  --sidebar-foreground: oklch(0.13 0.005 250);
  --sidebar-primary: oklch(0.72 0.16 230);
  --sidebar-primary-foreground: oklch(1 0 0);
  --sidebar-accent: oklch(0.97 0.012 230);
  --sidebar-accent-foreground: oklch(0.13 0.005 250);
  --sidebar-border: oklch(0.91 0.01 230);
  --sidebar-ring: oklch(0.72 0.16 230);
}

.dark {
  --background: oklch(0.13 0.005 250);
  --foreground: oklch(0.98 0 0);
  --card: oklch(0.18 0.01 250);
  --card-foreground: oklch(0.98 0 0);
  --popover: oklch(0.18 0.01 250);
  --popover-foreground: oklch(0.98 0 0);
  --primary: oklch(0.72 0.16 230);
  --primary-foreground: oklch(0.13 0.005 250);
  --secondary: oklch(0.30 0.03 230);
  --secondary-foreground: oklch(0.98 0 0);
  --muted: oklch(0.25 0.01 250);
  --muted-foreground: oklch(0.70 0.02 230);
  --accent: oklch(0.70 0.18 55);
  --accent-foreground: oklch(0.98 0 0);
  --destructive: oklch(0.70 0.19 22);
  --border: oklch(1 0 0 / 12%);
  --input: oklch(1 0 0 / 15%);
  --ring: oklch(0.72 0.16 230);
  --sidebar: oklch(0.18 0.01 250);
  --sidebar-foreground: oklch(0.98 0 0);
  --sidebar-primary: oklch(0.72 0.16 230);
  --sidebar-primary-foreground: oklch(0.13 0.005 250);
  --sidebar-accent: oklch(0.25 0.01 250);
  --sidebar-accent-foreground: oklch(0.98 0 0);
  --sidebar-border: oklch(1 0 0 / 12%);
  --sidebar-ring: oklch(0.72 0.16 230);
}

@layer base {
  * {
    @apply border-border outline-ring/50;
  }
  body {
    @apply bg-background text-foreground;
    font-feature-settings: "ss01" on, "cv11" on;
  }
  /* Subtle blue + orange texture overlay */
  body::before {
    content: "";
    position: fixed;
    inset: 0;
    pointer-events: none;
    z-index: 0;
    background-image:
      radial-gradient(circle at 25% 25%, oklch(0.72 0.16 230 / 0.05) 0, transparent 40%),
      radial-gradient(circle at 75% 75%, oklch(0.70 0.18 55 / 0.05) 0, transparent 40%);
  }
  body > * {
    position: relative;
    z-index: 1;
  }
}

/* Custom scrollbar */
::-webkit-scrollbar {
  width: 10px;
  height: 10px;
}
::-webkit-scrollbar-track {
  background: oklch(0.97 0.012 230);
}
::-webkit-scrollbar-thumb {
  background: oklch(0.72 0.16 230);
  border-radius: 5px;
}
::-webkit-scrollbar-thumb:hover {
  background: oklch(0.55 0.16 230);
}

/* Marquee for difference banner */
@keyframes marquee {
  from { transform: translateX(0); }
  to { transform: translateX(-50%); }
}
.animate-marquee {
  animation: marquee 30s linear infinite;
}

/* Fade-in for sections */
@keyframes fadeUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
.fade-up {
  animation: fadeUp 0.5s ease-out forwards;
}

/* Hide horizontal scrollbar */
.hide-scrollbar {
  -ms-overflow-style: none;
  scrollbar-width: none;
}
.hide-scrollbar::-webkit-scrollbar {
  display: none;
}

/* Hero gradient overlay */
.hero-overlay {
  background: linear-gradient(135deg,
    oklch(0.13 0.005 250 / 0.7) 0%,
    oklch(0.13 0.005 250 / 0.3) 50%,
    transparent 100%
  );
}

/* ========================================
   Animated stationery icons
   ======================================== */
.stationery-icon {
  display: inline-block;
  transform-origin: center;
  will-change: transform;
}

/* Scissors — snipping motion (rotate slightly + scale) */
@keyframes snip {
  0%, 100% { transform: rotate(-8deg) scale(1); }
  50% { transform: rotate(8deg) scale(1.05); }
}
.stationery-scissors {
  animation: snip 2.4s ease-in-out infinite;
}

/* Pencil — writing wiggle */
@keyframes wiggle {
  0%, 100% { transform: rotate(-6deg) translateY(0); }
  25% { transform: rotate(-2deg) translateY(-2px); }
  50% { transform: rotate(2deg) translateY(0); }
  75% { transform: rotate(-2deg) translateY(-2px); }
}
.stationery-pencil {
  animation: wiggle 3s ease-in-out infinite;
}

/* Paper — gentle float up/down */
@keyframes float-paper {
  0%, 100% { transform: translateY(0) rotate(0deg); }
  50% { transform: translateY(-6px) rotate(2deg); }
}
.stationery-paper {
  animation: float-paper 4s ease-in-out infinite;
}

/* Clip — bounce like hanging */
@keyframes clip-swing {
  0%, 100% { transform: rotate(-4deg); }
  50% { transform: rotate(4deg); }
}
.stationery-clip {
  transform-origin: top center;
  animation: clip-swing 2.8s ease-in-out infinite;
}

/* Ruler — subtle slide */
@keyframes ruler-slide {
  0%, 100% { transform: translateX(0); }
  50% { transform: translateX(3px); }
}
.stationery-ruler {
  animation: ruler-slide 2.5s ease-in-out infinite;
}

/* Stamp — pressing down */
@keyframes stamp-press {
  0%, 70%, 100% { transform: translateY(0) scale(1); }
  80% { transform: translateY(4px) scale(0.92); }
  90% { transform: translateY(0) scale(1.05); }
}
.stationery-stamp {
  animation: stamp-press 3.5s ease-in-out infinite;
}

/* Pen — drawing arc */
@keyframes pen-draw {
  0%, 100% { transform: rotate(-12deg); }
  50% { transform: rotate(8deg); }
}
.stationery-pen {
  transform-origin: bottom right;
  animation: pen-draw 3s ease-in-out infinite;
}

/* Notebook — page flip illusion */
@keyframes notebook-flip {
  0%, 100% { transform: rotateY(0deg); }
  50% { transform: rotateY(8deg); }
}
.stationery-notebook {
  animation: notebook-flip 4s ease-in-out infinite;
}

/* Envelope — opening flap */
@keyframes envelope-open {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.04) translateY(-2px); }
}
.stationery-envelope {
  animation: envelope-open 3.2s ease-in-out infinite;
}

/* Paint — lightbulb pulse */
@keyframes paint-glow {
  0%, 100% { transform: scale(1); filter: brightness(1); }
  50% { transform: scale(1.08); filter: brightness(1.15); }
}
.stationery-paint {
  animation: paint-glow 2.6s ease-in-out infinite;
}

/* Floating decoration variant — slow drift */
@keyframes drift {
  0%, 100% { transform: translate(0, 0) rotate(0deg); }
  33% { transform: translate(8px, -10px) rotate(6deg); }
  66% { transform: translate(-6px, 6px) rotate(-4deg); }
}
.stationery-icon.drift {
  animation: drift 9s ease-in-out infinite;
}

/* Respect reduced motion */
@media (prefers-reduced-motion: reduce) {
  .stationery-icon,
  .stationery-icon.drift {
    animation: none !important;
  }
}
```

---

### 4. `src/lib/types.ts`
*56 linhas*

```ts
// Type definitions for the Escrisam Papéis modern store

export interface Product {
  id: string;
  slug: string;
  name: string;
  description: string;
  price: number;
  pixPrice: number;
  image: string;
  images: string[];
  category: string;
  color?: string;
  inStock: boolean;
  rating: number;
  reviews: number;
  isNew: boolean;
  isSale: boolean;
}

export interface Category {
  slug: string;
  name: string;
  description: string;
  image?: string;
  icon?: string;
}

export interface CartItem {
  product: Product;
  quantity: number;
}

export type ViewType =
  | { type: 'home' }
  | { type: 'category'; slug: string }
  | { type: 'product'; slug: string }
  | { type: 'about' }
  | { type: 'contact' }
  | { type: 'checkout' }
  | { type: 'wishlist' };

export interface StoreInfo {
  name: string;
  tagline: string;
  whatsapp: string;
  phone: string;
  email: string;
  address: string;
  logo: string;
  social: {
    instagram?: string;
    facebook?: string;
  };
}
```

---

### 5. `src/lib/products.ts`
*526 linhas*

```ts
import type { Product, Category, StoreInfo } from './types';

export const storeInfo: StoreInfo = {
  name: 'Escrisam Papéis',
  tagline: 'Papéis, adesivos e acessórios para projetos criativos',
  whatsapp: '5562996921673',
  phone: '(62) 3212-3003',
  email: 'contato@escrisam.com.br',
  address: 'Rua 229 A, 131, Quadra 55, Lote 13 — Setor Leste Universitário, Goiânia/GO',
  logo: 'https://dcdn-us.mitiendanube.com/stores/007/367/586/themes/common/logo-6062460323725011083-1774264876-51c909acc43c4230bb74f46b65485b1b1774264876.png',
  social: {
    instagram: 'https://instagram.com/escrisam.papeis',
    facebook: 'https://facebook.com/escrisam',
  },
};

export const categories: Category[] = [
  {
    slug: 'papel-colorido',
    name: 'Papel Colorido',
    description: 'Color Plus e papéis coloridos em diversas tonalidades e gramaturas',
  },
  {
    slug: 'papel-laminado',
    name: 'Papel Laminado',
    description: 'Papéis com acabamento metálico premium para projetos sofisticados',
  },
  {
    slug: 'papel-branco',
    name: 'Papel Branco',
    description: 'Papéis offset e brancos para uso cotidiano em escritório e gráfica',
  },
  {
    slug: 'papel-kraft',
    name: 'Papel Kraft',
    description: 'Papel kraft natural para embalagens, artesanato e projetos rústicos',
  },
  {
    slug: 'papel-fotografico',
    name: 'Papel Fotográfico',
    description: 'Papéis fotográficos de alta resolução para impressões profissionais',
  },
  {
    slug: 'papel-perolado',
    name: 'Papel Perolado',
    description: 'Papéis com acabamento perolado e brilho sutil',
  },
  {
    slug: 'papel-textura',
    name: 'Papel Textura',
    description: 'Papéis com texturas especiais e táteis para projetos únicos',
  },
  {
    slug: 'papel-vegetal',
    name: 'Papel Vegetal',
    description: 'Papel vegetal translúcido para desenho técnico e projetos criativos',
  },
  {
    slug: 'papelao-pardo',
    name: 'Papelão Pardo',
    description: 'Papelão rígido para suportes, embalagens e encadernação',
  },
  {
    slug: 'adesivos',
    name: 'Adesivos & Acetato',
    description: 'Adesivos, acetatos e fitas para projetos criativos e personalização',
  },
  {
    slug: 'filme-termico',
    name: 'Filme Térmico',
    description: 'Filmes térmicos para plastificação e acabamento de impressões',
  },
  {
    slug: 'kits',
    name: 'Kits Prontos',
    description: 'Kits montados para projetos específicos e presentes criativos',
  },
  {
    slug: 'acessorios',
    name: 'Acessórios',
    description: 'Tesouras, grampeadores, estiletes e acessórios para escritório',
  },
  {
    slug: 'promocoes',
    name: 'Promoções',
    description: 'Produtos em oferta com descontos especiais por tempo limitado',
  },
];

export const products: Product[] = [
  {
    id: '2800.180.03.41',
    slug: 'papel-color-plus-toquio-180g-a4-20-folhas',
    name: 'Papel Color Plus Tóquio 180g A4 20 Folhas',
    description: 'O papel Color Plus A4 180g é indicado para projetos criativos que exigem qualidade, resistência e acabamento sofisticado. Produzido com tecnologia que mantém a vivacidade das cores, oferece excelente gramatura para trabalhos manuais, convites, cartões, scrapbooking e materiais gráficos de alto padrão. O pack traz 20 folhas no formato A4 (21 × 29,7 cm) com tonalidade Tóquio — um cinza neutro e elegante que combina com composições modernas e minimalistas. Compatível com impressoras jato de tinta e激光, atendendo tanto profissionais quanto entusiastes do artesanato.',
    price: 15.5,
    pixPrice: 14.73,
    image: 'https://dcdn-us.mitiendanube.com/stores/007/367/586/products/eac829575b3714eb31e6aea7b3c9b923-0deffb79241034b23317738425978268-480-0.webp',
    images: ['https://dcdn-us.mitiendanube.com/stores/007/367/586/products/eac829575b3714eb31e6aea7b3c9b923-0deffb79241034b23317738425978268-480-0.webp'],
    category: 'papel-colorido',
    color: 'Cinza',
    inStock: true,
    rating: 4.8,
    reviews: 23,
    isNew: true,
    isSale: false,
  },
  {
    id: '2800.180.03.37',
    slug: 'papel-color-plus-santorini-180g-a4-20-folhas',
    name: 'Papel Color Plus Santorini 180g A4 20 Folhas',
    description: 'O papel Color Plus A4 180g é indicado para projetos criativos que exigem qualidade, resistência e acabamento sofisticado. Produzido com tecnologia que mantém a vivacidade das cores, oferece excelente gramatura para trabalhos manuais, convites, cartões, scrapbooking e materiais gráficos de alto padrão. O pack traz 20 folhas no formato A4 (21 × 29,7 cm) com tonalidade Santorini — um bege suave inspirado nas paisagens gregas, perfeito para composições elegantes e atemporais. Compatível com impressoras jato de tinta e laser.',
    price: 13.5,
    pixPrice: 12.83,
    image: 'https://dcdn-us.mitiendanube.com/stores/007/367/586/products/6bbb75bff146a806b29817db2a2ccd5b-73f3e5331c6659f70e17738425863931-480-0.webp',
    images: ['https://dcdn-us.mitiendanube.com/stores/007/367/586/products/6bbb75bff146a806b29817db2a2ccd5b-73f3e5331c6659f70e17738425863931-480-0.webp'],
    category: 'papel-colorido',
    color: 'Bege',
    inStock: true,
    rating: 4.7,
    reviews: 18,
    isNew: true,
    isSale: false,
  },
  {
    id: '2800.180.03.36',
    slug: 'papel-color-plus-santiago-180g-a4-20-folhas',
    name: 'Papel Color Plus Santiago 180g A4 20 Folhas',
    description: 'O papel Color Plus A4 180g é indicado para projetos criativos que exigem qualidade, resistência e acabamento sofisticado. A tonalidade Santiago traz um terracota quente e acolhedor, inspirado nas montanhas andinas — perfeito para projetos artesanais, encadernações criativas e materiais gráficos que buscam aconchego visual. Formato A4 (21 × 29,7 cm), 20 folhas por pacote, gramatura 180g que oferece estrutura sem perder flexibilidade. Compatível com impressoras jato de tinta e laser.',
    price: 17.5,
    pixPrice: 16.63,
    image: 'https://dcdn-us.mitiendanube.com/stores/007/367/586/products/112ce5dcb7b0515260ce1db7db14b512-65b9f4762acf8f0f0317738425837581-480-0.webp',
    images: ['https://dcdn-us.mitiendanube.com/stores/007/367/586/products/112ce5dcb7b0515260ce1db7db14b512-65b9f4762acf8f0f0317738425837581-480-0.webp'],
    category: 'papel-colorido',
    color: 'Terracota',
    inStock: true,
    rating: 4.9,
    reviews: 31,
    isNew: true,
    isSale: false,
  },
  {
    id: '2800.180.03.44',
    slug: 'papel-color-plus-veneza-limao-180g-a4-20-folhas',
    name: 'Papel Color Plus Veneza Limão 180g A4 20 Folhas',
    description: 'O papel Color Plus A4 180g é indicado para projetos criativos que exigem qualidade, resistência e acabamento sofisticado. A tonalidade Veneza Limão traz um amarelo vibrante e iluminado, ideal para convites festivos, materiais infantis e projetos que pedem alegria visual. Formato A4 (21 × 29,7 cm), 20 folhas por pacote, gramatura 180g. Compatível com impressoras jato de tinta e laser, mantém a saturação das cores mesmo após a impressão.',
    price: 15.5,
    pixPrice: 14.73,
    image: 'https://dcdn-us.mitiendanube.com/stores/007/367/586/products/870f5108e5ea58d52fbd94bea71dbadd-f07368bcfa2a66647a17738426056264-480-0.webp',
    images: ['https://dcdn-us.mitiendanube.com/stores/007/367/586/products/870f5108e5ea58d52fbd94bea71dbadd-f07368bcfa2a66647a17738426056264-480-0.webp'],
    category: 'papel-colorido',
    color: 'Amarelo',
    inStock: true,
    rating: 4.6,
    reviews: 14,
    isNew: true,
    isSale: false,
  },
  {
    id: '2800.180.03.23',
    slug: 'papel-color-plus-madrid-180g-a4-20-folhas',
    name: 'Papel Color Plus Madrid 180g A4 20 Folhas',
    description: 'O papel Color Plus A4 180g é indicado para projetos criativos que exigem qualidade, resistência e acabamento sofisticado. A tonalidade Madrid traz um vermelho intenso e apaixonado, perfeito para convites de casamento, materiais comemorativos e projetos que demandam impacto visual. Formato A4 (21 × 29,7 cm), 20 folhas por pacote, gramatura 180g. Compatível com impressoras jato de tinta e laser.',
    price: 13.5,
    pixPrice: 12.83,
    image: 'https://dcdn-us.mitiendanube.com/stores/007/367/586/products/2153ce4d27897fc3a8f88f1bbfdb14e6-43ba407ce6558e7e3d17738425529327-480-0.webp',
    images: ['https://dcdn-us.mitiendanube.com/stores/007/367/586/products/2153ce4d27897fc3a8f88f1bbfdb14e6-43ba407ce6558e7e3d17738425529327-480-0.webp'],
    category: 'papel-colorido',
    color: 'Vermelho',
    inStock: true,
    rating: 4.7,
    reviews: 19,
    isNew: true,
    isSale: false,
  },
  {
    id: '2800.180.03.14',
    slug: 'papel-color-plus-dominica-violet-180g-a4',
    name: 'Papel Color Plus Dominica Violet 180g A4',
    description: 'O papel Color Plus A4 180g é indicado para projetos criativos que exigem qualidade, resistência e acabamento sofisticado. A tonalidade Dominica Violet traz um violeta profundo e misterioso, ideal para projetos místicos, convites sofisticados e materiais que buscam elegância singular. Formato A4 (21 × 29,7 cm), gramatura 180g. Compatível com impressoras jato de tinta e laser.',
    price: 15.5,
    pixPrice: 14.73,
    image: 'https://dcdn-us.mitiendanube.com/stores/007/367/586/products/4ddcf7e26fad4fefd9d98be77af0e325-53be9f8b0720a24d1717738425313637-480-0.webp',
    images: ['https://dcdn-us.mitiendanube.com/stores/007/367/586/products/4ddcf7e26fad4fefd9d98be77af0e325-53be9f8b0720a24d1717738425313637-480-0.webp'],
    category: 'papel-colorido',
    color: 'Violeta',
    inStock: true,
    rating: 4.8,
    reviews: 22,
    isNew: true,
    isSale: false,
  },
  {
    id: '2800.180.03.02',
    slug: 'papel-color-plus-aruba-180g-a4-20-folhas',
    name: 'Papel Color Plus Aruba 180g A4 20 Folhas',
    description: 'O papel Color Plus A4 180g é indicado para projetos criativos que exigem qualidade, resistência e acabamento visual mais sofisticado. A tonalidade Aruba traz um turquesa vibrante que remete às águas caribenhas, perfeito para projetos estivais, convites festivos e composições ousadas. Formato A4 (21 × 29,7 cm), 20 folhas por pacote, gramatura 180g. Compatível com impressoras jato de tinta e laser.',
    price: 15.5,
    pixPrice: 14.73,
    image: 'https://dcdn-us.mitiendanube.com/stores/007/367/586/products/a2e1f5adc4a79bea455d4abdea4c7fc9-2c5daaeacc3ba9412417738425052067-480-0.webp',
    images: ['https://dcdn-us.mitiendanube.com/stores/007/367/586/products/a2e1f5adc4a79bea455d4abdea4c7fc9-2c5daaeacc3ba9412417738425052067-480-0.webp'],
    category: 'papel-colorido',
    color: 'Turquesa',
    inStock: true,
    rating: 4.6,
    reviews: 16,
    isNew: true,
    isSale: false,
  },
  {
    id: '2800.180.03.05',
    slug: 'papel-color-plus-brasil-180g-a4-20-folhas',
    name: 'Papel Color Plus Brasil 180g A4 20 Folhas',
    description: 'O papel Color Plus A4 180g é indicado para projetos criativos que exigem qualidade, resistência e acabamento sofisticado. A tonalidade Brasil traz um verde esperançoso e vibrante, perfeito para projetos temáticos, materiais sustentáveis e composições que celebram a natureza. Formato A4 (21 × 29,7 cm), 20 folhas por pacote, gramatura 180g. Compatível com impressoras jato de tinta e laser.',
    price: 17.5,
    pixPrice: 16.63,
    image: 'https://dcdn-us.mitiendanube.com/stores/007/367/586/products/c2b732fcb4cbb5d3697e732a0b803a60-de7baa45bb6ee1062417738425122409-480-0.webp',
    images: ['https://dcdn-us.mitiendanube.com/stores/007/367/586/products/c2b732fcb4cbb5d3697e732a0b803a60-de7baa45bb6ee1062417738425122409-480-0.webp'],
    category: 'papel-colorido',
    color: 'Verde',
    inStock: true,
    rating: 4.9,
    reviews: 28,
    isNew: true,
    isSale: false,
  },
  {
    id: '1000.075.07.00',
    slug: 'papel-offset-a4-75g-500-folhas-report',
    name: 'Papel Offset A4 75g 500 Folhas Report',
    description: 'O papel offset 75g/m² no formato A4 (21 × 29,7 cm) é a escolha ideal para o uso cotidiano, proporcionando versatilidade e excelente custo-benefício em diversas aplicações. Com 500 folhas por resma, atende perfeitamente escritórios, escolas, gráficas e profissionais que necessitam de alto volume de impressão. Sua gramatura 75g oferece boa opacidade e rigidez, garantindo qualidade de impressão tanto em jato de tinta quanto em laser, sem comprometer o orçamento. Indicado para documentos, relatórios, provas, materiais educacionais e impressões cotidianas.',
    price: 30.9,
    pixPrice: 29.36,
    image: 'https://dcdn-us.mitiendanube.com/stores/007/367/586/products/73e8cd93634caa56f21c0cc4e132aaa5-bb2f79ba2c075bcfe717738428284325-480-0.webp',
    images: ['https://dcdn-us.mitiendanube.com/stores/007/367/586/products/73e8cd93634caa56f21c0cc4e132aaa5-bb2f79ba2c075bcfe717738428284325-480-0.webp'],
    category: 'papel-branco',
    inStock: true,
    rating: 4.7,
    reviews: 42,
    isNew: false,
    isSale: true,
  },
  {
    id: '6550.100.00.05',
    slug: 'kit-de-tintas-kora-4-cores-l664-refil-impressao',
    name: 'Kit de Tintas Kora 4 Cores L664 Refil Impressão',
    description: 'O Kit de Tintas K664/673 compatível com impressoras Epson foi desenvolvido para oferecer impressões de alta qualidade com cores vivas e duradouras. Composto por 4 frascos nas cores preto, ciano, magenta e amarelo, o kit garante reposição completa do sistema de impressão, atendendo às demandas de profissionais que necessitam de consistência cromática em grandes volumes de trabalho. A formulação premium oferece secagem rápida, resistência à água e proteção contra desbotamento, mantendo a qualidade das impressões por mais tempo. Compatível com modelos Epson L664, L673 e similares.',
    price: 59.7,
    pixPrice: 56.72,
    image: 'https://dcdn-us.mitiendanube.com/stores/007/367/586/products/site-2-4d04a14ffd455b3cdf17847251789947-480-0.webp',
    images: ['https://dcdn-us.mitiendanube.com/stores/007/367/586/products/site-2-4d04a14ffd455b3cdf17847251789947-480-0.webp'],
    category: 'acessorios',
    inStock: true,
    rating: 4.6,
    reviews: 35,
    isNew: false,
    isSale: true,
  },
  {
    id: '5700.000.00.10',
    slug: 'tesoura-grande-21cm-multiuso-corte-preciso-escritorio',
    name: 'Tesoura Grande 21cm Multiuso Corte Preciso Escritório',
    description: 'A Tesoura Grande 21cm Multiuso foi projetada para oferecer corte preciso e confortável em uma ampla variedade de materiais, incluindo papel, papelão, tecidos finos e plásticos. Com lâminas em aço inoxidável temperado, mantém o fio por mais tempo e proporciona cortes limpos sem esforço. O design ergonômico das alças revestidas com material emborrachado garante pegada segura e reduz a fadiga durante o uso prolongado. Indicada para uso em escritórios, escolas, atelieres de artesanato e ambientes domésticos. Comprimento total de 21cm com lâmina de corte de 9cm.',
    price: 12.5,
    pixPrice: 11.88,
    image: 'https://dcdn-us.mitiendanube.com/stores/007/367/586/products/8a5215a62c1c0ff989f2399546af3f5f-267c1a5c171a8b181a17738432296219-480-0.webp',
    images: ['https://dcdn-us.mitiendanube.com/stores/007/367/586/products/8a5215a62c1c0ff989f2399546af3f5f-267c1a5c171a8b181a17738432296219-480-0.webp'],
    category: 'acessorios',
    inStock: true,
    rating: 4.5,
    reviews: 24,
    isNew: false,
    isSale: false,
  },
  {
    id: '5800.000.00.05',
    slug: 'mini-clips-coloridos-n5-com-100-unidades-organizacao',
    name: 'Mini Clips Coloridos Nº5 Com 100 Unidades Organização',
    description: 'Os Mini Clips Coloridos Nº5 são essenciais para organizar documentos, separar páginas e marcar informações importantes. Com 100 unidades por pacote, em cores variadas e vibrantes, facilitam a identificação visual e a categorização de materiais. Produzidos em metal com revestimento antioxidante, oferecem durabilidade e firmeza na fixação sem amassar o papel. Indicados para uso em escritórios, escolas,_atividades criativas e projetos que demandam organização visual eficiente. Tamanho Nº5, ideal para pequenos volumes de papel.',
    price: 7.5,
    pixPrice: 7.13,
    image: 'https://dcdn-us.mitiendanube.com/stores/007/367/586/products/c2810cb55a19d00403e73dd060152b24-619294342be873a2a617738426793045-480-0.webp',
    images: ['https://dcdn-us.mitiendanube.com/stores/007/367/586/products/c2810cb55a19d00403e73dd060152b24-619294342be873a2a617738426793045-480-0.webp'],
    category: 'acessorios',
    inStock: true,
    rating: 4.4,
    reviews: 18,
    isNew: false,
    isSale: false,
  },
  {
    id: '5600.000.00.07',
    slug: 'grampeador-de-mesa-metal-uso-escritorio-diario',
    name: 'Grampeador de Mesa Metal Uso Escritório Diário',
    description: 'O Grampeador de Mesa em Metal foi desenvolvido para uso intensivo em escritórios, escolas e ambientes profissionais que demandam fixação frequente de documentos. Estrutura robusta em metal reforçado garante durabilidade e desempenho consistente, grampeando de 2 a 20 folhas com facilidade. Possui base antiderrapante que estabiliza o equipamento durante o uso e evita marcas na superfície de trabalho. Sistema de carga rápida e mecanismo de precisão que reduz atropelos. Compatível com grampos padrão 24/6 e 26/6. Design clássico e funcional.',
    price: 16.9,
    pixPrice: 16.06,
    image: 'https://dcdn-us.mitiendanube.com/stores/007/367/586/products/1a668c02d53a728a245e59e553f19b65-49f2dfc56658158c0b17738426602126-480-0.webp',
    images: ['https://dcdn-us.mitiendanube.com/stores/007/367/586/products/1a668c02d53a728a245e59e553f19b65-49f2dfc56658158c0b17738426602126-480-0.webp'],
    category: 'acessorios',
    inStock: true,
    rating: 4.5,
    reviews: 26,
    isNew: false,
    isSale: false,
  },
  {
    id: '4500.000.00.45',
    slug: 'fita-adesiva-transparente-45mm-100m-para-embalagem',
    name: 'Fita Adesiva Transparente 45mm 100m para Embalagem',
    description: 'A Fita Adesiva Transparente 45mm é a solução ideal para embalagens, fixação e selagem de pacotes em geral. Com 100 metros de comprimento por rolo e largura de 45mm, oferece alta durabilidade e excelente aderência em diversos tipos de superfícies como papel, papelão, plástico e metal. Sua composição transparente permite visualização do conteúdo, mantendo a estética das embalagens. Indicada para uso em escritórios, e-commerces, armazéns e embalagens domésticas. Resistente à umidade e a variações de temperatura.',
    price: 12.0,
    pixPrice: 11.4,
    image: 'https://dcdn-us.mitiendanube.com/stores/007/367/586/products/126fe96368341d2f711b524f1e7efd2f-44d0f4469f6d95af0c17738431804837-480-0.webp',
    images: ['https://dcdn-us.mitiendanube.com/stores/007/367/586/products/126fe96368341d2f711b524f1e7efd2f-44d0f4469f6d95af0c17738431804837-480-0.webp'],
    category: 'adesivos',
    inStock: true,
    rating: 4.4,
    reviews: 16,
    isNew: false,
    isSale: false,
  },
  {
    id: '5300.000.00.18',
    slug: 'estilete-largo-com-lamina-de-18mm',
    name: 'Estilete Largo com Lâmina de 18mm',
    description: 'O Estilete Largo com Lâmina de 18mm é uma ferramenta essencial para cortes precisos em materiais como papelão, papel grosso, plástico e lonas. Possui corpo emborrachado antiderrapante que garante pegada confortável e segura durante o uso. Sistema de quebra de lâmina segmentada que permite renovar o corte facilmente, estendendo a vida útil do produto. Lâmina em aço temperado de alta dureza que mantém o fio por mais tempo. Indicado para profissionais de embalagens, artesanato, marcenaria e uso doméstico geral.',
    price: 4.0,
    pixPrice: 3.8,
    image: 'https://dcdn-us.mitiendanube.com/stores/007/367/586/products/7f5fcbbf210df81ce97f96a49eff9cd2-c1e817806d3a134e9717738426768062-480-0.webp',
    images: ['https://dcdn-us.mitiendanube.com/stores/007/367/586/products/7f5fcbbf210df81ce97f96a49eff9cd2-c1e817806d3a134e9717738426768062-480-0.webp'],
    category: 'acessorios',
    inStock: true,
    rating: 4.3,
    reviews: 12,
    isNew: false,
    isSale: false,
  },
  {
    id: '4300.075.00.50',
    slug: 'cola-spray-75-3m-500ml-fixacao-temporaria',
    name: 'Cola Spray 75 3M 500ml Fixação Temporária',
    description: 'A Cola Spray 75 3M 500ml é ideal para fixação temporária de materiais leves em projetos criativos, gráficos e profissionais. Sua fórmula reposicionável permite ajustes durante o processo de montagem, sem danificar as superfícies ou deixar resíduos. Indicada para colar papel, fotografia, tecidos leves, espumas e materiais de scrapbooking. Aplica-se uniformemente em ampla área, formando uma película adesiva transparente que mantém a fixação por tempo prolongado, podendo ser descolada quando necessário. Frasco de 500ml com válvula spray de alta precisão.',
    price: 85.0,
    pixPrice: 80.75,
    image: 'https://dcdn-us.mitiendanube.com/stores/007/367/586/products/c61452203d3304db1dc62bd6df511a68-693f94fa844acd8c8e17738431853598-480-0.webp',
    images: ['https://dcdn-us.mitiendanube.com/stores/007/367/586/products/c61452203d3304db1dc62bd6df511a68-693f94fa844acd8c8e17738431853598-480-0.webp'],
    category: 'adesivos',
    inStock: true,
    rating: 4.8,
    reviews: 29,
    isNew: false,
    isSale: true,
  },
  {
    id: '4050.180.02.11',
    slug: 'papel-laminado-roxo-180g-a4-20-folhas',
    name: 'Papel Laminado Roxo 180g A4 20 Folhas',
    description: 'O papel laminado A4 180g é indicado para projetos criativos e escolares que exigem brilho visual, resistência e versatilidade no uso. Sua frente laminada proporciona efeito metálico sofisticado, enquanto o verso em papel branco permite impressão e colagem. A tonalidade Roxo traz um coloração intensa e misteriosa, perfeita para convites elegantes, decorações temáticas e projetos de alto impacto visual. Formato A4 (21 × 29,7 cm), 20 folhas por pacote, gramatura 180g. Compatível com impressoras jato de tinta e laser.',
    price: 22.0,
    pixPrice: 20.9,
    image: 'https://dcdn-us.mitiendanube.com/stores/007/367/586/products/27152668db8593d640ea36f777d27e6d-51baf42b36d0fe748517738426673714-480-0.webp',
    images: ['https://dcdn-us.mitiendanube.com/stores/007/367/586/products/27152668db8593d640ea36f777d27e6d-51baf42b36d0fe748517738426673714-480-0.webp'],
    category: 'papel-laminado',
    color: 'Roxo',
    inStock: true,
    rating: 4.7,
    reviews: 21,
    isNew: false,
    isSale: false,
  },
  {
    id: '4050.180.02.18',
    slug: 'papel-laminado-rose-gold-180g-a4-20-folhas',
    name: 'Papel Laminado Rose Gold 180g A4 20 Folhas',
    description: 'O papel laminado A4 180g é indicado para projetos criativos e escolares que exigem brilho visual, resistência e versatilidade no uso. A tonalidade Rose Gold traz um rosé dourado sofisticado, muito utilizado em convites de casamento, decoração de festas e projetos premium. Sua frente laminada proporciona efeito metálico luxuoso, enquanto o verso em papel branco permite impressão e colagem. Formato A4 (21 × 29,7 cm), 20 folhas por pacote, gramatura 180g. Compatível com impressoras jato de tinta e laser.',
    price: 22.0,
    pixPrice: 20.9,
    image: 'https://dcdn-us.mitiendanube.com/stores/007/367/586/products/58f20af62477062b4a5f5e1340ddcaa6-470d1788e26a7fcbaa17738431900383-480-0.webp',
    images: ['https://dcdn-us.mitiendanube.com/stores/007/367/586/products/58f20af62477062b4a5f5e1340ddcaa6-470d1788e26a7fcbaa17738431900383-480-0.webp'],
    category: 'papel-laminado',
    color: 'Rose Gold',
    inStock: true,
    rating: 4.9,
    reviews: 33,
    isNew: false,
    isSale: false,
  },
  {
    id: '4050.180.02.16',
    slug: 'papel-laminado-verde-escuro-180g-a4-20-folhas',
    name: 'Papel Laminado Verde Escuro 180g A4 20 Folhas',
    description: 'O papel laminado A4 180g é indicado para projetos criativos e escolares que exigem brilho visual, resistência e versatilidade no uso. A tonalidade Verde Escuro traz uma cor profunda e elegante, perfeita para projetos natalinos, embalagens premium e convites sofisticados. Sua frente laminada proporciona efeito metálico intenso, enquanto o verso em papel branco permite impressão e colagem. Formato A4 (21 × 29,7 cm), 20 folhas por pacote, gramatura 180g. Compatível com impressoras jato de tinta e laser.',
    price: 22.0,
    pixPrice: 20.9,
    image: 'https://dcdn-us.mitiendanube.com/stores/007/367/586/products/8a33c472c839464de81600c673586073-be6bd68919147c379c17738426910960-480-0.webp',
    images: ['https://dcdn-us.mitiendanube.com/stores/007/367/586/products/8a33c472c839464de81600c673586073-be6bd68919147c379c17738426910960-480-0.webp'],
    category: 'papel-laminado',
    color: 'Verde Escuro',
    inStock: true,
    rating: 4.6,
    reviews: 17,
    isNew: false,
    isSale: false,
  },
  {
    id: '4050.180.02.13',
    slug: 'papel-laminado-rosa-pink-a4-180g-20-folhas',
    name: 'Papel Laminado Rosa Pink A4 180g 20 Folhas',
    description: 'O papel laminado A4 180g é indicado para projetos criativos e escolares que exigem brilho visual, resistência e versatilidade no uso. A tonalidade Rosa Pink traz uma cor vibrante e moderna, ideal para projetos jovens, festas infantis e composições ousadas. Sua frente laminada proporciona efeito metálico luminoso, enquanto o verso em papel branco permite impressão e colagem. Formato A4 (21 × 29,7 cm), 20 folhas por pacote, gramatura 180g. Compatível com impressoras jato de tinta e laser.',
    price: 22.0,
    pixPrice: 20.9,
    image: 'https://dcdn-us.mitiendanube.com/stores/007/367/586/products/054d2863e7acfbb22b0c084ddb10c899-745c118bd9ab14485c17738426864319-480-0.webp',
    images: ['https://dcdn-us.mitiendanube.com/stores/007/367/586/products/054d2863e7acfbb22b0c084ddb10c899-745c118bd9ab14485c17738426864319-480-0.webp'],
    category: 'papel-laminado',
    color: 'Rosa Pink',
    inStock: true,
    rating: 4.7,
    reviews: 20,
    isNew: false,
    isSale: false,
  },
  {
    id: '4050.180.02.12',
    slug: 'papel-laminado-vermelho-180g-a4-20-folhas',
    name: 'Papel Laminado Vermelho 180g A4 20 Folhas',
    description: 'O papel laminado A4 180g é indicado para projetos criativos e escolares que exigem brilho visual, resistência e versatilidade no uso. A tonalidade Vermelho traz uma cor intensa e apaixonada, perfeita para convites de casamento, materiais comemorativos e projetos que demandam impacto visual. Sua frente laminada proporciona efeito metálico sofisticado, enquanto o verso em papel branco permite impressão e colagem. Formato A4 (21 × 29,7 cm), 20 folhas por pacote, gramatura 180g. Compatível com impressoras jato de tinta e laser.',
    price: 22.0,
    pixPrice: 20.9,
    image: 'https://dcdn-us.mitiendanube.com/stores/007/367/586/products/badf48b65cf04ee30b02e96491983378-3cab4ba44064a3815717738426841805-480-0.webp',
    images: ['https://dcdn-us.mitiendanube.com/stores/007/367/586/products/badf48b65cf04ee30b02e96491983378-3cab4ba44064a3815717738426841805-480-0.webp'],
    category: 'papel-laminado',
    color: 'Vermelho',
    inStock: true,
    rating: 4.8,
    reviews: 25,
    isNew: false,
    isSale: false,
  },
  {
    id: '4050.180.02.14',
    slug: 'papel-laminado-azul-180g-a4-20-folhas',
    name: 'Papel Laminado Azul 180g A4 20 Folhas',
    description: 'O papel laminado A4 180g é indicado para projetos criativos e escolares que exigem brilho visual, resistência e versatilidade no uso. A tonalidade Azul traz uma cor clássica e elegante, ideal para convites corporativos, projetos náuticos e composições sofisticadas. Sua frente laminada proporciona efeito metálico intenso, enquanto o verso em papel branco permite impressão e colagem. Formato A4 (21 × 29,7 cm), 20 folhas por pacote, gramatura 180g. Compatível com impressoras jato de tinta e laser.',
    price: 22.0,
    pixPrice: 20.9,
    image: 'https://dcdn-us.mitiendanube.com/stores/007/367/586/products/7f5deb0fa4bf612e3b3fcd17843195c9-73db084d7c0845361917738432227673-480-0.webp',
    images: ['https://dcdn-us.mitiendanube.com/stores/007/367/586/products/7f5deb0fa4bf612e3b3fcd17843195c9-73db084d7c0845361917738432227673-480-0.webp'],
    category: 'papel-laminado',
    color: 'Azul',
    inStock: true,
    rating: 4.6,
    reviews: 19,
    isNew: false,
    isSale: false,
  },
  {
    id: '4050.180.02.17',
    slug: 'papel-laminado-ouro-a4-180g-20-folhas',
    name: 'Papel Laminado Ouro A4 180g 20 Folhas',
    description: 'O papel laminado A4 180g é indicado para projetos criativos e escolares que exigem brilho visual, resistência e versatilidade no uso. A tonalidade Ouro traz um dourado clássico e luxuoso, amplamente utilizado em convites de casamento, decorações de festa e projetos premium. Sua frente laminada proporciona efeito metálico nobre, enquanto o verso em papel branco permite impressão e colagem. Formato A4 (21 × 29,7 cm), 20 folhas por pacote, gramatura 180g. Compatível com impressoras jato de tinta e laser.',
    price: 22.0,
    pixPrice: 20.9,
    image: 'https://dcdn-us.mitiendanube.com/stores/007/367/586/products/f1a1733e2f9cc98feaaf25f4be7e4478-afed89064a156717ca17738431713380-480-0.webp',
    images: ['https://dcdn-us.mitiendanube.com/stores/007/367/586/products/f1a1733e2f9cc98feaaf25f4be7e4478-afed89064a156717ca17738431713380-480-0.webp'],
    category: 'papel-laminado',
    color: 'Dourado',
    inStock: true,
    rating: 4.9,
    reviews: 38,
    isNew: false,
    isSale: false,
  },
  {
    id: '4050.250.02.19',
    slug: 'papel-laminado-prata-250g-a4-20-folhas',
    name: 'Papel Laminado Prata 250g A4 20 Folhas',
    description: 'O papel laminado A4 250g é indicado para projetos criativos e profissionais que exigem brilho visual intenso, alta resistência e acabamento premium. A gramatura 250g oferece rigidez superior, ideal para convites estruturados, capas de menus, cartões de visita e projetos gráficos de alto padrão. A tonalidade Prata traz um efeito metálico moderno e versátil, combinando com qualquer paleta cromática. Sua frente laminada reflete a luz com sofisticação, enquanto o verso em papel branco permite impressão e colagem. Formato A4 (21 × 29,7 cm), 20 folhas por pacote.',
    price: 25.0,
    pixPrice: 23.75,
    image: 'https://dcdn-us.mitiendanube.com/stores/007/367/586/products/387b24b9179716e2c76dff10d44ecdbf-9b0259f6ff3cce255517738426816736-480-0.webp',
    images: ['https://dcdn-us.mitiendanube.com/stores/007/367/586/products/387b24b9179716e2c76dff10d44ecdbf-9b0259f6ff3cce255517738426816736-480-0.webp'],
    category: 'papel-laminado',
    color: 'Prata',
    inStock: true,
    rating: 4.9,
    reviews: 27,
    isNew: false,
    isSale: false,
  },
];

// Helper functions
export function getProductBySlug(slug: string): Product | undefined {
  return products.find((p) => p.slug === slug);
}

export function getProductsByCategory(categorySlug: string): Product[] {
  if (categorySlug === 'promocoes') return products.filter((p) => p.isSale);
  return products.filter((p) => p.category === categorySlug);
}

export function getNewProducts(): Product[] {
  return products.filter((p) => p.isNew);
}

export function getSaleProducts(): Product[] {
  return products.filter((p) => p.isSale);
}

export function getCategoryBySlug(slug: string): Category | undefined {
  return categories.find((c) => c.slug === slug);
}

export function formatPrice(value: number): string {
  return value.toLocaleString('pt-BR', {
    style: 'currency',
    currency: 'BRL',
  });
}

export function calculateInstallment(price: number): string {
  const installment = price / 12;
  return formatPrice(installment);
}
```

---

### 6. `src/lib/store.ts`
*127 linhas*

```ts
'use client';

import { create } from 'zustand';
import { persist } from 'zustand/middleware';
import type { CartItem, Product, ViewType } from './types';

interface StoreState {
  // Navigation
  currentView: ViewType;
  navigate: (view: ViewType) => void;

  // Cart
  cart: CartItem[];
  cartOpen: boolean;
  setCartOpen: (open: boolean) => void;
  addToCart: (product: Product, quantity?: number) => void;
  removeFromCart: (productId: string) => void;
  updateQuantity: (productId: string, quantity: number) => void;
  clearCart: () => void;
  cartTotal: () => number;
  cartCount: () => number;

  // Wishlist
  wishlist: string[]; // product IDs
  toggleWishlist: (productId: string) => void;
  isWishlisted: (productId: string) => boolean;

  // Search
  searchOpen: boolean;
  setSearchOpen: (open: boolean) => void;

  // Quick view
  quickViewProduct: Product | null;
  setQuickViewProduct: (product: Product | null) => void;

  // Mobile menu
  mobileMenuOpen: boolean;
  setMobileMenuOpen: (open: boolean) => void;
}

export const useStore = create<StoreState>()(
  persist(
    (set, get) => ({
      currentView: { type: 'home' },
      navigate: (view) => {
        set({ currentView: view, mobileMenuOpen: false });
        if (typeof window !== 'undefined') {
          window.scrollTo({ top: 0, behavior: 'smooth' });
        }
      },

      cart: [],
      cartOpen: false,
      setCartOpen: (open) => set({ cartOpen: open }),

      addToCart: (product, quantity = 1) => {
        const existing = get().cart.find((i) => i.product.id === product.id);
        if (existing) {
          set({
            cart: get().cart.map((i) =>
              i.product.id === product.id
                ? { ...i, quantity: i.quantity + quantity }
                : i
            ),
            cartOpen: true,
          });
        } else {
          set({
            cart: [...get().cart, { product, quantity }],
            cartOpen: true,
          });
        }
      },

      removeFromCart: (productId) =>
        set({ cart: get().cart.filter((i) => i.product.id !== productId) }),

      updateQuantity: (productId, quantity) => {
        if (quantity <= 0) {
          get().removeFromCart(productId);
          return;
        }
        set({
          cart: get().cart.map((i) =>
            i.product.id === productId ? { ...i, quantity } : i
          ),
        });
      },

      clearCart: () => set({ cart: [] }),

      cartTotal: () =>
        get().cart.reduce((sum, i) => sum + i.product.price * i.quantity, 0),

      cartCount: () =>
        get().cart.reduce((sum, i) => sum + i.quantity, 0),

      wishlist: [],
      toggleWishlist: (productId) => {
        const current = get().wishlist;
        if (current.includes(productId)) {
          set({ wishlist: current.filter((id) => id !== productId) });
        } else {
          set({ wishlist: [...current, productId] });
        }
      },
      isWishlisted: (productId) => get().wishlist.includes(productId),

      searchOpen: false,
      setSearchOpen: (open) => set({ searchOpen: open }),

      quickViewProduct: null,
      setQuickViewProduct: (product) => set({ quickViewProduct: product }),

      mobileMenuOpen: false,
      setMobileMenuOpen: (open) => set({ mobileMenuOpen: open }),
    }),
    {
      name: 'escrisam-store',
      partialize: (state) => ({
        cart: state.cart,
        wishlist: state.wishlist,
      }),
    }
  )
);
```

---

### 7. `src/components/store/header.tsx`
*388 linhas*

```tsx
'use client';

import { useState, useEffect, useMemo } from 'react';
import {
  Search,
  ShoppingBag,
  Heart,
  Menu,
  ChevronDown,
  Phone,
  MapPin,
} from 'lucide-react';
import { useStore } from '@/lib/store';
import { categories, storeInfo } from '@/lib/products';
import { cn } from '@/lib/utils';
import {
  Sheet,
  SheetContent,
  SheetHeader,
  SheetTitle,
} from '@/components/ui/sheet';
import { Button } from '@/components/ui/button';

export function Header() {
  const navigate = useStore((s) => s.navigate);
  const cartCount = useStore((s) => s.cartCount());
  const wishlistCount = useStore((s) => s.wishlist.length);
  const setCartOpen = useStore((s) => s.setCartOpen);
  const setSearchOpen = useStore((s) => s.setSearchOpen);
  const mobileMenuOpen = useStore((s) => s.mobileMenuOpen);
  const setMobileMenuOpen = useStore((s) => s.setMobileMenuOpen);
  const currentView = useStore((s) => s.currentView);

  const [scrolled, setScrolled] = useState(false);
  const [openMenu, setOpenMenu] = useState<string | null>(null);

  useEffect(() => {
    const onScroll = () => setScrolled(window.scrollY > 10);
    window.addEventListener('scroll', onScroll);
    return () => window.removeEventListener('scroll', onScroll);
  }, []);

  const menuCategories = useMemo(
    () =>
      categories.filter((c) =>
        [
          'papel-colorido',
          'papel-laminado',
          'papel-branco',
          'papel-kraft',
          'adesivos',
          'filme-termico',
          'kits',
          'acessorios',
          'promocoes',
        ].includes(c.slug)
      ),
    []
  );

  const papeisSubs = menuCategories.filter((c) => c.slug.startsWith('papel-'));
  const others = menuCategories.filter((c) => !c.slug.startsWith('papel-'));

  const goHome = () => navigate({ type: 'home' });

  return (
    <header className="sticky top-0 z-50">
      <div className="bg-primary text-primary-foreground text-xs">
        <div className="mx-auto max-w-7xl px-4 py-2 flex items-center justify-between gap-4">
          <div className="hidden md:flex items-center gap-4 text-[11px] uppercase tracking-wider">
            <span className="flex items-center gap-1">
              <MapPin className="h-3 w-3" />
              Goiânia/GO
            </span>
            <span className="flex items-center gap-1">
              <Phone className="h-3 w-3" />
              {storeInfo.phone}
            </span>
          </div>
          <div className="flex-1 md:flex-none overflow-hidden">
            <div className="flex animate-marquee whitespace-nowrap gap-12">
              {[...Array(2)].map((_, i) => (
                <div key={i} className="flex items-center gap-12">
                  <span className="flex items-center gap-2">
                    <span className="h-1.5 w-1.5 rounded-full bg-accent" />
                    Frete para todo o Brasil
                  </span>
                  <span className="flex items-center gap-2">
                    <span className="h-1.5 w-1.5 rounded-full bg-accent" />
                    5% de desconto no Pix
                  </span>
                  <span className="flex items-center gap-2">
                    <span className="h-1.5 w-1.5 rounded-full bg-accent" />
                    Parcele em até 12x sem juros
                  </span>
                  <span className="flex items-center gap-2">
                    <span className="h-1.5 w-1.5 rounded-full bg-accent" />
                    Compra 100% segura
                  </span>
                </div>
              ))}
            </div>
          </div>
          <div className="hidden md:flex items-center gap-3 text-[11px] uppercase tracking-wider">
            <button
              onClick={() => navigate({ type: 'about' })}
              className="hover:text-accent transition"
            >
              Sobre nós
            </button>
            <button
              onClick={() => navigate({ type: 'contact' })}
              className="hover:text-accent transition"
            >
              Contato
            </button>
          </div>
        </div>
      </div>

      <div
        className={cn(
          'border-b border-border bg-card/95 backdrop-blur supports-[backdrop-filter]:bg-card/80 transition-shadow',
          scrolled && 'shadow-sm'
        )}
      >
        <div className="mx-auto max-w-7xl px-4">
          <div className="flex items-center justify-between gap-4 py-3">
            <button
              className="md:hidden p-2 -ml-2 text-foreground"
              onClick={() => setMobileMenuOpen(true)}
              aria-label="Abrir menu"
            >
              <Menu className="h-6 w-6" />
            </button>

            <button onClick={goHome} className="flex items-center gap-3 group">
              <div className="flex items-center gap-3">
                <div className="h-12 w-12 rounded-full overflow-hidden border-2 border-primary/30 bg-secondary/20 flex items-center justify-center">
                  { }
                  <img
                    src={storeInfo.logo}
                    alt="Escrisam Papéis"
                    className="h-full w-full object-cover"
                    onError={(e) => {
                      (e.target as HTMLImageElement).style.display = 'none';
                      const parent = (e.target as HTMLImageElement).parentElement;
                      if (parent) {
                        parent.innerHTML =
                          '<span class="font-serif text-xl font-bold text-primary">E</span>';
                      }
                    }}
                  />
                </div>
                <div className="hidden sm:flex flex-col items-start leading-none">
                  <span
                    className="text-2xl font-bold text-primary"
                    style={{ fontFamily: 'var(--font-serif)' }}
                  >
                    Escrisam
                  </span>
                  <span className="text-[10px] uppercase tracking-[0.25em] text-muted-foreground mt-1">
                    Papéis &amp; Artesanato
                  </span>
                </div>
              </div>
            </button>

            <button
              onClick={() => setSearchOpen(true)}
              className="hidden md:flex flex-1 max-w-md items-center gap-3 px-4 py-2.5 rounded-full bg-muted/80 border border-border text-muted-foreground hover:border-primary/50 hover:bg-card transition group"
            >
              <Search className="h-4 w-4" />
              <span className="text-sm">Buscar papéis, adesivos, acessórios...</span>
              <kbd className="ml-auto text-[10px] px-1.5 py-0.5 bg-card border border-border rounded font-mono">
                /
              </kbd>
            </button>

            <div className="flex items-center gap-1">
              <button
                onClick={() => setSearchOpen(true)}
                className="md:hidden p-2.5 rounded-full hover:bg-muted transition"
                aria-label="Buscar"
              >
                <Search className="h-5 w-5" />
              </button>
              <button
                onClick={() => navigate({ type: 'wishlist' })}
                className="relative p-2.5 rounded-full hover:bg-muted transition"
                aria-label="Lista de desejos"
              >
                <Heart className="h-5 w-5" />
                {wishlistCount > 0 && (
                  <span className="absolute top-1 right-1 h-4 min-w-4 px-1 rounded-full bg-accent text-accent-foreground text-[10px] font-bold flex items-center justify-center">
                    {wishlistCount}
                  </span>
                )}
              </button>
              <button
                onClick={() => setCartOpen(true)}
                className="relative p-2.5 rounded-full hover:bg-muted transition"
                aria-label="Carrinho"
              >
                <ShoppingBag className="h-5 w-5" />
                {cartCount > 0 && (
                  <span className="absolute top-1 right-1 h-4 min-w-4 px-1 rounded-full bg-primary text-primary-foreground text-[10px] font-bold flex items-center justify-center">
                    {cartCount}
                  </span>
                )}
              </button>
            </div>
          </div>

          <nav className="hidden md:flex items-center gap-1 py-2.5 border-t border-border">
            <button
              onClick={goHome}
              className={cn(
                'px-3 py-2 text-sm font-medium hover:text-primary transition',
                currentView.type === 'home' && 'text-primary'
              )}
            >
              Início
            </button>

            <div
              className="relative"
              onMouseEnter={() => setOpenMenu('papeis')}
              onMouseLeave={() => setOpenMenu(null)}
            >
              <button className="flex items-center gap-1 px-3 py-2 text-sm font-medium hover:text-primary transition">
                Papéis
                <ChevronDown className="h-3.5 w-3.5" />
              </button>
              {openMenu === 'papeis' && (
                <div className="absolute top-full left-0 pt-1 z-50">
                  <div className="w-[480px] bg-card border border-border rounded-xl shadow-xl p-3 grid grid-cols-2 gap-1">
                    {papeisSubs.map((c) => (
                      <button
                        key={c.slug}
                        onClick={() => {
                          navigate({ type: 'category', slug: c.slug });
                          setOpenMenu(null);
                        }}
                        className="text-left p-3 rounded-lg hover:bg-muted transition group/item"
                      >
                        <div className="text-sm font-semibold text-foreground group-hover/item:text-primary">
                          {c.name}
                        </div>
                        <div className="text-xs text-muted-foreground line-clamp-2 mt-0.5">
                          {c.description}
                        </div>
                      </button>
                    ))}
                  </div>
                </div>
              )}
            </div>

            {others.map((c) => (
              <button
                key={c.slug}
                onClick={() => navigate({ type: 'category', slug: c.slug })}
                className={cn(
                  'px-3 py-2 text-sm font-medium hover:text-primary transition',
                  currentView.type === 'category' &&
                    currentView.slug === c.slug &&
                    'text-primary'
                )}
              >
                {c.name}
                {c.slug === 'promocoes' && (
                  <span className="ml-2 inline-block px-1.5 py-0.5 text-[10px] uppercase bg-accent text-accent-foreground rounded">
                    Ofertas
                  </span>
                )}
              </button>
            ))}

            <div className="ml-auto flex items-center gap-4">
              <Button
                variant="ghost"
                size="sm"
                onClick={() => navigate({ type: 'about' })}
                className="text-muted-foreground hover:text-primary"
              >
                Sobre nós
              </Button>
              <Button
                variant="ghost"
                size="sm"
                onClick={() => navigate({ type: 'contact' })}
                className="text-muted-foreground hover:text-primary"
              >
                Contato
              </Button>
            </div>
          </nav>
        </div>
      </div>

      <Sheet open={mobileMenuOpen} onOpenChange={setMobileMenuOpen}>
        <SheetContent side="left" className="w-[85vw] max-w-sm p-0">
          <SheetHeader className="px-5 py-4 border-b border-border">
            <SheetTitle className="flex items-center gap-2 text-xl" style={{ fontFamily: 'var(--font-serif)' }}>
              <span className="h-8 w-8 rounded-full bg-primary text-primary-foreground flex items-center justify-center text-sm font-bold">
                E
              </span>
              Escrisam Papéis
            </SheetTitle>
          </SheetHeader>
          <div className="overflow-y-auto h-full pb-20">
            <nav className="flex flex-col p-3">
              <button
                onClick={() => navigate({ type: 'home' })}
                className="text-left px-4 py-3 rounded-lg hover:bg-muted font-medium"
              >
                Início
              </button>

              <div className="px-4 py-2 mt-2 text-xs uppercase tracking-wider text-muted-foreground">
                Papéis
              </div>
              {papeisSubs.map((c) => (
                <button
                  key={c.slug}
                  onClick={() => navigate({ type: 'category', slug: c.slug })}
                  className="text-left px-4 py-2.5 rounded-lg hover:bg-muted text-sm"
                >
                  {c.name}
                </button>
              ))}

              <div className="px-4 py-2 mt-2 text-xs uppercase tracking-wider text-muted-foreground">
                Departamentos
              </div>
              {others.map((c) => (
                <button
                  key={c.slug}
                  onClick={() => navigate({ type: 'category', slug: c.slug })}
                  className="text-left px-4 py-2.5 rounded-lg hover:bg-muted text-sm flex items-center justify-between"
                >
                  {c.name}
                  {c.slug === 'promocoes' && (
                    <span className="text-[10px] uppercase px-1.5 py-0.5 bg-accent text-accent-foreground rounded">
                      Ofertas
                    </span>
                  )}
                </button>
              ))}

              <div className="border-t border-border mt-3 pt-3">
                <button
                  onClick={() => navigate({ type: 'about' })}
                  className="w-full text-left px-4 py-3 rounded-lg hover:bg-muted text-sm"
                >
                  Sobre nós
                </button>
                <button
                  onClick={() => navigate({ type: 'contact' })}
                  className="w-full text-left px-4 py-3 rounded-lg hover:bg-muted text-sm"
                >
                  Contato
                </button>
                <button
                  onClick={() => navigate({ type: 'wishlist' })}
                  className="w-full text-left px-4 py-3 rounded-lg hover:bg-muted text-sm flex items-center gap-2"
                >
                  <Heart className="h-4 w-4" />
                  Lista de desejos ({wishlistCount})
                </button>
              </div>

              <div className="mt-4 p-4 bg-muted/50 rounded-lg">
                <p className="text-xs text-muted-foreground mb-1">Atendimento</p>
                <p className="text-sm font-medium">{storeInfo.phone}</p>
                <p className="text-xs text-muted-foreground mt-2">
                  {storeInfo.address}
                </p>
              </div>
            </nav>
          </div>
        </SheetContent>
      </Sheet>
    </header>
  );
}
```

---

### 8. `src/components/store/footer.tsx`
*232 linhas*

```tsx
'use client';

import { useState } from 'react';
import { Mail, Phone, MapPin, Instagram, Facebook, Send, ArrowRight } from 'lucide-react';
import { useStore } from '@/lib/store';
import { categories, storeInfo } from '@/lib/products';
import { toast } from 'sonner';

export function Footer() {
  const navigate = useStore((s) => s.navigate);
  const [email, setEmail] = useState('');

  const handleNewsletter = (e: React.FormEvent) => {
    e.preventDefault();
    if (!email.includes('@')) {
      toast.error('Digite um e-mail válido');
      return;
    }
    toast.success('Cupom ESC10% enviado para seu e-mail!');
    setEmail('');
  };

  const papeisSubs = categories.filter((c) => c.slug.startsWith('papel-'));
  const others = categories.filter(
    (c) => !c.slug.startsWith('papel-') && c.slug !== 'promocoes'
  );

  return (
    <footer className="mt-auto bg-foreground text-background">
      {/* Newsletter */}
      <div className="border-b border-background/10">
        <div className="mx-auto max-w-7xl px-4 py-10 grid md:grid-cols-2 gap-8 items-center">
          <div>
            <h3
              className="text-2xl md:text-3xl font-bold mb-2"
              style={{ fontFamily: 'var(--font-serif)' }}
            >
              Ganhe 10% na primeira compra
            </h3>
            <p className="text-background/70 text-sm">
              Assine a newsletter e receba ofertas exclusivas, novidades em
              papéis e dicas criativas para seus projetos.
            </p>
          </div>
          <form onSubmit={handleNewsletter} className="flex gap-2">
            <input
              type="email"
              value={email}
              onChange={(e) => setEmail(e.target.value)}
              placeholder="Seu melhor e-mail"
              className="flex-1 px-4 py-3 rounded-lg bg-background/10 border border-background/20 text-background placeholder:text-background/50 focus:outline-none focus:ring-2 focus:ring-accent"
            />
            <button
              type="submit"
              className="px-6 py-3 bg-accent text-accent-foreground rounded-lg font-medium hover:bg-accent/90 transition flex items-center gap-2"
            >
              <Send className="h-4 w-4" />
              <span className="hidden sm:inline">Quero o cupom</span>
            </button>
          </form>
        </div>
      </div>

      {/* Main footer */}
      <div className="mx-auto max-w-7xl px-4 py-12 grid grid-cols-2 md:grid-cols-4 gap-8">
        <div className="col-span-2 md:col-span-1">
          <div className="flex items-center gap-3 mb-4">
            <span className="h-10 w-10 rounded-full bg-primary flex items-center justify-center text-primary-foreground font-bold text-lg">
              E
            </span>
            <span
              className="text-xl font-bold"
              style={{ fontFamily: 'var(--font-serif)' }}
            >
              Escrisam
            </span>
          </div>
          <p className="text-sm text-background/70 leading-relaxed mb-4">
            Papéis, adesivos e acessórios para artesanato, gráfica e projetos
            criativos. Atendimento personalizado em Goiânia e envio para todo o
            Brasil.
          </p>
          <div className="flex gap-3">
            <a
              href={storeInfo.social.instagram}
              target="_blank"
              rel="noopener noreferrer"
              className="h-9 w-9 rounded-full bg-background/10 hover:bg-accent hover:text-accent-foreground transition flex items-center justify-center"
              aria-label="Instagram"
            >
              <Instagram className="h-4 w-4" />
            </a>
            <a
              href={storeInfo.social.facebook}
              target="_blank"
              rel="noopener noreferrer"
              className="h-9 w-9 rounded-full bg-background/10 hover:bg-accent hover:text-accent-foreground transition flex items-center justify-center"
              aria-label="Facebook"
            >
              <Facebook className="h-4 w-4" />
            </a>
          </div>
        </div>

        <div>
          <h4 className="text-sm font-bold uppercase tracking-wider mb-4">
            Departamentos
          </h4>
          <ul className="space-y-2 text-sm text-background/70">
            {papeisSubs.slice(0, 6).map((c) => (
              <li key={c.slug}>
                <button
                  onClick={() => navigate({ type: 'category', slug: c.slug })}
                  className="hover:text-accent transition text-left"
                >
                  {c.name}
                </button>
              </li>
            ))}
            <li>
              <button
                onClick={() => navigate({ type: 'category', slug: 'promocoes' })}
                className="hover:text-accent transition text-left font-medium text-accent"
              >
                Promoções
              </button>
            </li>
          </ul>
        </div>

        <div>
          <h4 className="text-sm font-bold uppercase tracking-wider mb-4">
            Outros
          </h4>
          <ul className="space-y-2 text-sm text-background/70">
            {others.map((c) => (
              <li key={c.slug}>
                <button
                  onClick={() => navigate({ type: 'category', slug: c.slug })}
                  className="hover:text-accent transition text-left"
                >
                  {c.name}
                </button>
              </li>
            ))}
            <li className="pt-2 border-t border-background/10">
              <button
                onClick={() => navigate({ type: 'about' })}
                className="hover:text-accent transition text-left"
              >
                Sobre nós
              </button>
            </li>
            <li>
              <button
                onClick={() => navigate({ type: 'contact' })}
                className="hover:text-accent transition text-left"
              >
                Contato
              </button>
            </li>
          </ul>
        </div>

        <div>
          <h4 className="text-sm font-bold uppercase tracking-wider mb-4">
            Atendimento
          </h4>
          <ul className="space-y-3 text-sm text-background/70">
            <li className="flex items-start gap-2">
              <MapPin className="h-4 w-4 mt-0.5 text-accent flex-shrink-0" />
              <span>{storeInfo.address}</span>
            </li>
            <li className="flex items-center gap-2">
              <Phone className="h-4 w-4 text-accent" />
              <a
                href={`tel:+${storeInfo.whatsapp}`}
                className="hover:text-accent transition"
              >
                {storeInfo.phone}
              </a>
            </li>
            <li className="flex items-center gap-2">
              <Mail className="h-4 w-4 text-accent" />
              <a
                href={`mailto:${storeInfo.email}`}
                className="hover:text-accent transition break-all"
              >
                {storeInfo.email}
              </a>
            </li>
          </ul>
          <a
            href={`https://wa.me/${storeInfo.whatsapp}`}
            target="_blank"
            rel="noopener noreferrer"
            className="mt-4 inline-flex items-center gap-2 text-sm font-medium text-accent hover:text-accent/80 transition"
          >
            Falar no WhatsApp
            <ArrowRight className="h-4 w-4" />
          </a>
        </div>
      </div>

      {/* Payments + copyright */}
      <div className="border-t border-background/10">
        <div className="mx-auto max-w-7xl px-4 py-6 flex flex-col md:flex-row items-center justify-between gap-4">
          <div className="flex flex-wrap items-center gap-2">
            <span className="text-xs text-background/60 mr-2">Pagamento:</span>
            <span className="px-3 py-1.5 text-xs font-bold bg-background/10 rounded-md">
              PIX <span className="text-accent">-5%</span>
            </span>
            <span className="px-3 py-1.5 text-xs font-bold bg-background/10 rounded-md">
              Cartão 12x
            </span>
            <span className="px-3 py-1.5 text-xs font-bold bg-background/10 rounded-md flex items-center gap-1">
              <span className="h-3 w-3 rounded-full bg-accent" />
              Mercado Pago
            </span>
          </div>
          <div className="text-xs text-background/60 text-center md:text-right">
            <p>© {new Date().getFullYear()} Escrisam Papéis — CNPJ 00.000.000/0001-00</p>
            <p className="mt-1">
              Rua 229 A, 131 — Setor Leste Universitário, Goiânia/GO
            </p>
          </div>
        </div>
      </div>
    </footer>
  );
}
```

---

### 9. `src/components/store/hero-slider.tsx`
*212 linhas*

```tsx
'use client';

import { useState, useEffect } from 'react';
import { ArrowRight, Sparkles, Tag, Truck } from 'lucide-react';
import { useStore } from '@/lib/store';
import { cn } from '@/lib/utils';
import { FloatingStationeryIcon } from './stationery-icons';

interface Slide {
  id: string;
  title: string;
  subtitle: string;
  cta: string;
  category?: string;
  bg: string;
  badge: string;
}

const slides: Slide[] = [
  {
    id: '1',
    title: 'Papéis Color Plus',
    subtitle:
      'Mais de 8 tonalidades vibrantes em 180g para seus projetos criativo ganhar vida.',
    cta: 'Ver coleção',
    category: 'papel-colorido',
    bg: 'from-[#0EA5E9] via-[#0284C7] to-[#0C4A6E]',
    badge: 'Cores que inspiram',
  },
  {
    id: '2',
    title: 'Linha Laminado Premium',
    subtitle:
      'Papéis com brilho metálico em 12 cores. Ideal para convites, festas e acabamentos sofisticados.',
    cta: 'Conhecer',
    category: 'papel-laminado',
    bg: 'from-[#0C4A6E] via-[#0369A1] to-[#38BDF8]',
    badge: 'Brilho que encanta',
  },
  {
    id: '3',
    title: 'Promoção da Semana',
    subtitle:
      'Até 20% OFF em papéis selecionados. Estoque limitado — aproveite enquanto dura!',
    cta: 'Aproveitar',
    category: 'promocoes',
    bg: 'from-[#F97316] via-[#EA580C] to-[#7C2D12]',
    badge: 'Ofertas',
  },
];

export function HeroSlider() {
  const navigate = useStore((s) => s.navigate);
  const [active, setActive] = useState(0);

  useEffect(() => {
    const id = setInterval(() => {
      setActive((p) => (p + 1) % slides.length);
    }, 5500);
    return () => clearInterval(id);
  }, []);

  const goTo = (i: number) => setActive(i);

  return (
    <section className="relative">
      <div className="mx-auto max-w-7xl px-4 py-4 md:py-6">
        <div className="relative h-[400px] md:h-[500px] rounded-2xl md:rounded-3xl overflow-hidden">
          {slides.map((slide, i) => (
            <div
              key={slide.id}
              className={cn(
                'absolute inset-0 bg-gradient-to-br transition-opacity duration-700',
                slide.bg,
                i === active ? 'opacity-100' : 'opacity-0 pointer-events-none'
              )}
            >
              {/* Texture overlay */}
              <div className="absolute inset-0 opacity-30 mix-blend-overlay">
                <svg width="100%" height="100%" xmlns="http://www.w3.org/2000/svg">
                  <defs>
                    <pattern id={`paper-${i}`} x="0" y="0" width="40" height="40" patternUnits="userSpaceOnUse">
                      <circle cx="20" cy="20" r="0.5" fill="white" />
                    </pattern>
                  </defs>
                  <rect width="100%" height="100%" fill={`url(#paper-${i})`} />
                </svg>
              </div>

              {/* Floating stationery icons — decorative, one set per slide */}
              {i === 0 && (
                <>
                  <FloatingStationeryIcon name="scissors" size={80} className="text-white top-12 right-[18%]" />
                  <FloatingStationeryIcon name="paper" size={64} className="text-white bottom-16 right-[8%]" />
                  <FloatingStationeryIcon name="pencil" size={56} className="text-white top-1/2 right-[28%]" />
                </>
              )}
              {i === 1 && (
                <>
                  <FloatingStationeryIcon name="clip" size={72} className="text-white top-16 right-[20%]" />
                  <FloatingStationeryIcon name="ruler" size={88} className="text-white bottom-20 right-[10%]" />
                  <FloatingStationeryIcon name="stamp" size={56} className="text-white top-1/3 right-[6%]" />
                </>
              )}
              {i === 2 && (
                <>
                  <FloatingStationeryIcon name="paint" size={80} className="text-white top-12 right-[18%]" />
                  <FloatingStationeryIcon name="pen" size={64} className="text-white bottom-20 right-[8%]" />
                  <FloatingStationeryIcon name="notebook" size={56} className="text-white top-1/2 right-[30%]" />
                </>
              )}

              <div className="relative h-full max-w-7xl mx-auto px-6 md:px-12 flex items-center">
                <div
                  className={cn(
                    'max-w-xl text-white transition-all duration-700',
                    i === active
                      ? 'opacity-100 translate-x-0'
                      : 'opacity-0 -translate-x-8'
                  )}
                >
                  <span className="inline-flex items-center gap-2 px-3 py-1 text-xs uppercase tracking-wider bg-white/20 backdrop-blur rounded-full mb-4">
                    <Sparkles className="h-3 w-3" />
                    {slide.badge}
                  </span>
                  <h2
                    className="text-4xl md:text-6xl font-bold mb-4 leading-tight"
                    style={{ fontFamily: 'var(--font-serif)' }}
                  >
                    {slide.title}
                  </h2>
                  <p className="text-base md:text-lg text-white/90 mb-6 leading-relaxed max-w-md">
                    {slide.subtitle}
                  </p>
                  <button
                    onClick={() =>
                      slide.category &&
                      navigate({ type: 'category', slug: slide.category })
                    }
                    className="inline-flex items-center gap-2 px-6 py-3 bg-white text-foreground rounded-full font-medium hover:bg-white/90 transition shadow-lg"
                  >
                    {slide.cta}
                    <ArrowRight className="h-4 w-4" />
                  </button>
                </div>
              </div>
            </div>
          ))}

          {/* Dots */}
          <div className="absolute bottom-4 left-1/2 -translate-x-1/2 flex gap-2">
            {slides.map((_, i) => (
              <button
                key={i}
                onClick={() => goTo(i)}
                className={cn(
                  'h-2 rounded-full transition-all',
                  i === active ? 'w-8 bg-white' : 'w-2 bg-white/50 hover:bg-white/80'
                )}
                aria-label={`Slide ${i + 1}`}
              />
            ))}
          </div>
        </div>

        {/* Differentials strip */}
        <div className="mt-4 grid grid-cols-2 md:grid-cols-4 gap-2 md:gap-4">
          {[
            {
              icon: Truck,
              title: 'Frete para todo Brasil',
              desc: 'Entrega rápida e segura',
            },
            {
              icon: Tag,
              title: '5% OFF no Pix',
              desc: 'Desconto à vista garantido',
            },
            {
              icon: Sparkles,
              title: '12x sem juros',
              desc: 'Parcele suas compras',
            },
            {
              icon: ArrowRight,
              title: 'Compra segura',
              desc: 'Ambiente 100% protegido',
            },
          ].map((item, i) => (
            <div
              key={i}
              className="flex items-center gap-3 p-3 bg-card border border-border rounded-xl"
            >
              <div className="h-10 w-10 rounded-full bg-secondary/30 flex items-center justify-center flex-shrink-0">
                <item.icon className="h-5 w-5 text-primary" />
              </div>
              <div className="min-w-0">
                <p className="text-xs md:text-sm font-semibold leading-tight">
                  {item.title}
                </p>
                <p className="text-[10px] md:text-xs text-muted-foreground leading-tight">
                  {item.desc}
                </p>
              </div>
            </div>
          ))}
        </div>
      </div>
    </section>
  );
}
```

---

### 10. `src/components/store/category-grid.tsx`
*97 linhas*

```tsx
'use client';

import { ArrowRight } from 'lucide-react';
import { useStore } from '@/lib/store';
import { categories, products } from '@/lib/products';
import { cn } from '@/lib/utils';

export function CategoryGrid() {
  const navigate = useStore((s) => s.navigate);

  // Categories to feature on the home grid
  const featured = [
    { slug: 'papel-colorido', name: 'Papel Colorido', emoji: '🎨', gradient: 'from-rose-300 to-orange-300' },
    { slug: 'papel-laminado', name: 'Papel Laminado', emoji: '✨', gradient: 'from-amber-300 to-yellow-400' },
    { slug: 'papel-branco', name: 'Papel Branco', emoji: '📄', gradient: 'from-slate-200 to-slate-300' },
    { slug: 'papel-kraft', name: 'Papel Kraft', emoji: '📦', gradient: 'from-amber-700 to-amber-900' },
    { slug: 'adesivos', name: 'Adesivos & Acetato', emoji: '🌀', gradient: 'from-emerald-300 to-teal-400' },
    { slug: 'filme-termico', name: 'Filme Térmico', emoji: '🔆', gradient: 'from-cyan-300 to-blue-300' },
    { slug: 'kits', name: 'Kits Prontos', emoji: '🎁', gradient: 'from-fuchsia-300 to-pink-400' },
    { slug: 'acessorios', name: 'Acessórios', emoji: '✂️', gradient: 'from-stone-400 to-stone-600' },
  ];

  return (
    <section className="py-12 md:py-16">
      <div className="mx-auto max-w-7xl px-4">
        <div className="text-center mb-10">
          <span className="inline-block text-xs uppercase tracking-[0.25em] text-accent font-medium mb-2">
            Explore por categoria
          </span>
          <h2
            className="text-3xl md:text-4xl font-bold"
            style={{ fontFamily: 'var(--font-serif)' }}
          >
            Tudo para o seu projeto criativo
          </h2>
          <p className="mt-2 text-muted-foreground max-w-2xl mx-auto">
            Das tonalidades mais vibrantes aos acabamentos mais sofisticados,
            encontramos o papel perfeito para cada criação.
          </p>
        </div>

        <div className="grid grid-cols-2 md:grid-cols-4 gap-3 md:gap-5">
          {featured.map((cat, idx) => {
            const sampleProduct = products.find((p) => p.category === cat.slug);
            return (
              <button
                key={cat.slug}
                onClick={() => navigate({ type: 'category', slug: cat.slug })}
                className={cn(
                  'group relative overflow-hidden rounded-xl md:rounded-2xl aspect-[4/5] border border-border bg-card hover:border-primary/40 transition-all hover:shadow-lg',
                  idx === 0 && 'md:row-span-2 md:aspect-auto',
                  idx === 5 && 'md:row-span-2 md:aspect-auto'
                )}
              >
                {sampleProduct && (
                  <div className="absolute inset-0">
                    { }
                    <img
                      src={sampleProduct.image}
                      alt={cat.name}
                      className="h-full w-full object-cover transition-transform duration-500 group-hover:scale-110"
                    />
                    <div className="absolute inset-0 bg-gradient-to-t from-foreground/90 via-foreground/40 to-transparent" />
                  </div>
                )}
                <div className="absolute inset-0 p-4 flex flex-col justify-end text-left">
                  <span className="text-3xl mb-1">{cat.emoji}</span>
                  <h3
                    className="text-lg md:text-xl font-bold text-white"
                    style={{ fontFamily: 'var(--font-serif)' }}
                  >
                    {cat.name}
                  </h3>
                  <div className="flex items-center gap-1 text-xs text-white/80 mt-1 opacity-0 group-hover:opacity-100 transition">
                    Ver produtos
                    <ArrowRight className="h-3 w-3" />
                  </div>
                </div>
              </button>
            );
          })}
        </div>

        <div className="mt-8 text-center">
          <button
            onClick={() => navigate({ type: 'category', slug: 'promocoes' })}
            className="inline-flex items-center gap-2 px-6 py-3 bg-accent text-accent-foreground rounded-full font-medium hover:bg-accent/90 transition"
          >
            Ver todas as ofertas
            <ArrowRight className="h-4 w-4" />
          </button>
        </div>
      </div>
    </section>
  );
}
```

---

### 11. `src/components/store/product-card.tsx`
*183 linhas*

```tsx
'use client';

import { Heart, Eye, ShoppingBag, Star, Check } from 'lucide-react';
import { useStore } from '@/lib/store';
import { formatPrice, calculateInstallment } from '@/lib/products';
import type { Product } from '@/lib/types';
import { cn } from '@/lib/utils';
import { toast } from 'sonner';

interface ProductCardProps {
  product: Product;
  compact?: boolean;
}

export function ProductCard({ product, compact = false }: ProductCardProps) {
  const navigate = useStore((s) => s.navigate);
  const addToCart = useStore((s) => s.addToCart);
  const toggleWishlist = useStore((s) => s.toggleWishlist);
  const isWishlisted = useStore((s) => s.isWishlisted(product.id));
  const setQuickViewProduct = useStore((s) => s.setQuickViewProduct);

  const discount = Math.round(
    ((product.price - product.pixPrice) / product.price) * 100
  );

  const handleAddToCart = (e: React.MouseEvent) => {
    e.stopPropagation();
    addToCart(product, 1);
    toast.success(`${product.name} adicionado ao carrinho`);
  };

  const handleWishlist = (e: React.MouseEvent) => {
    e.stopPropagation();
    toggleWishlist(product.id);
    toast.success(
      isWishlisted ? 'Removido da lista de desejos' : 'Adicionado à lista de desejos'
    );
  };

  const handleQuickView = (e: React.MouseEvent) => {
    e.stopPropagation();
    setQuickViewProduct(product);
  };

  const goToProduct = () => {
    navigate({ type: 'product', slug: product.slug });
  };

  return (
    <article
      onClick={goToProduct}
      className={cn(
        'group relative bg-card border border-border rounded-xl overflow-hidden cursor-pointer transition-all duration-300 hover:shadow-xl hover:border-primary/30 hover:-translate-y-1',
        compact && 'flex flex-col'
      )}
    >
      {/* Image */}
      <div className="relative aspect-square overflow-hidden bg-muted">
        { }
        <img
          src={product.image}
          alt={product.name}
          loading="lazy"
          className="h-full w-full object-cover transition-transform duration-500 group-hover:scale-105"
        />

        {/* Badges */}
        <div className="absolute top-2 left-2 flex flex-col gap-1">
          {product.isNew && (
            <span className="px-2 py-0.5 text-[10px] uppercase font-bold tracking-wider bg-primary text-primary-foreground rounded">
              Novo
            </span>
          )}
          {product.isSale && (
            <span className="px-2 py-0.5 text-[10px] uppercase font-bold tracking-wider bg-accent text-accent-foreground rounded">
              Oferta
            </span>
          )}
        </div>

        {/* Wishlist */}
        <button
          onClick={handleWishlist}
          className={cn(
            'absolute top-2 right-2 h-9 w-9 rounded-full backdrop-blur bg-card/80 border border-border flex items-center justify-center transition hover:scale-110',
            isWishlisted && 'bg-accent text-accent-foreground border-accent'
          )}
          aria-label="Adicionar à lista de desejos"
        >
          <Heart className={cn('h-4 w-4', isWishlisted && 'fill-current')} />
        </button>

        {/* Quick view + Add to cart - appear on hover */}
        <div className="absolute inset-x-2 bottom-2 flex gap-2 translate-y-12 opacity-0 group-hover:translate-y-0 group-hover:opacity-100 transition-all duration-300">
          <button
            onClick={handleQuickView}
            className="flex-1 h-10 bg-card/95 backdrop-blur border border-border rounded-lg flex items-center justify-center gap-2 text-xs font-medium hover:bg-card transition"
          >
            <Eye className="h-4 w-4" />
            <span className="hidden sm:inline">Visualizar</span>
          </button>
          <button
            onClick={handleAddToCart}
            className="flex-1 h-10 bg-primary text-primary-foreground rounded-lg flex items-center justify-center gap-2 text-xs font-medium hover:bg-primary/90 transition"
          >
            <ShoppingBag className="h-4 w-4" />
            <span className="hidden sm:inline">Comprar</span>
          </button>
        </div>
      </div>

      {/* Content */}
      <div className="p-3 flex flex-col gap-1.5">
        {product.color && (
          <span className="text-[10px] uppercase tracking-wider text-muted-foreground">
            Cor: {product.color}
          </span>
        )}
        <h3
          className="text-sm font-medium leading-snug line-clamp-2 min-h-[2.5rem] group-hover:text-primary transition"
          style={{ fontFamily: 'var(--font-serif)' }}
        >
          {product.name}
        </h3>

        {/* Rating */}
        <div className="flex items-center gap-1 text-xs text-muted-foreground">
          <div className="flex items-center">
            {[1, 2, 3, 4, 5].map((i) => (
              <Star
                key={i}
                className={cn(
                  'h-3 w-3',
                  i <= Math.round(product.rating)
                    ? 'fill-accent text-accent'
                    : 'text-border'
                )}
              />
            ))}
          </div>
          <span>
            {product.rating.toFixed(1)} ({product.reviews})
          </span>
        </div>

        {/* Price */}
        <div className="mt-1">
          <div className="flex items-baseline gap-2 flex-wrap">
            <span className="text-lg font-bold text-foreground">
              {formatPrice(product.price)}
            </span>
            {discount > 0 && (
              <span className="text-xs text-accent font-medium">
                ou {formatPrice(product.pixPrice)} no Pix
              </span>
            )}
          </div>
          <p className="text-[11px] text-muted-foreground">
            12x de {calculateInstallment(product.price)}
          </p>
        </div>

        {/* In stock */}
        {product.inStock && (
          <div className="flex items-center gap-1 text-[11px] text-muted-foreground">
            <Check className="h-3 w-3 text-primary" />
            Em estoque
          </div>
        )}

        {/* Mobile add-to-cart button (always visible on mobile since hover doesn't work) */}
        <button
          onClick={handleAddToCart}
          className="mt-2 md:hidden h-10 bg-primary text-primary-foreground rounded-lg flex items-center justify-center gap-2 text-sm font-medium"
        >
          <ShoppingBag className="h-4 w-4" />
          Adicionar
        </button>
      </div>
    </article>
  );
}
```

---

### 12. `src/components/store/product-carousel.tsx`
*101 linhas*

```tsx
'use client';

import { useRef } from 'react';
import { ArrowLeft, ArrowRight } from 'lucide-react';
import { ProductCard } from './product-card';
import type { Product } from '@/lib/types';
import { cn } from '@/lib/utils';

interface ProductCarouselProps {
  title: string;
  subtitle?: string;
  products: Product[];
  badge?: string;
  accentColor?: 'primary' | 'accent';
}

export function ProductCarousel({
  title,
  subtitle,
  products,
  badge,
  accentColor = 'primary',
}: ProductCarouselProps) {
  const scrollRef = useRef<HTMLDivElement>(null);

  const scroll = (dir: 'left' | 'right') => {
    if (!scrollRef.current) return;
    const w = scrollRef.current.clientWidth;
    scrollRef.current.scrollBy({
      left: dir === 'left' ? -w * 0.75 : w * 0.75,
      behavior: 'smooth',
    });
  };

  if (products.length === 0) return null;

  return (
    <section className="py-12 md:py-16 bg-muted/30">
      <div className="mx-auto max-w-7xl px-4">
        <div className="flex items-end justify-between mb-8 gap-4">
          <div>
            {badge && (
              <span
                className={cn(
                  'inline-block px-2.5 py-1 text-[10px] uppercase tracking-wider font-bold rounded mb-2',
                  accentColor === 'accent'
                    ? 'bg-accent text-accent-foreground'
                    : 'bg-primary text-primary-foreground'
                )}
              >
                {badge}
              </span>
            )}
            <h2
              className="text-2xl md:text-3xl font-bold"
              style={{ fontFamily: 'var(--font-serif)' }}
            >
              {title}
            </h2>
            {subtitle && (
              <p className="mt-1 text-sm md:text-base text-muted-foreground">
                {subtitle}
              </p>
            )}
          </div>
          <div className="hidden md:flex gap-2">
            <button
              onClick={() => scroll('left')}
              className="h-10 w-10 rounded-full border border-border bg-card hover:border-primary hover:text-primary transition flex items-center justify-center"
              aria-label="Anterior"
            >
              <ArrowLeft className="h-4 w-4" />
            </button>
            <button
              onClick={() => scroll('right')}
              className="h-10 w-10 rounded-full border border-border bg-card hover:border-primary hover:text-primary transition flex items-center justify-center"
              aria-label="Próximo"
            >
              <ArrowRight className="h-4 w-4" />
            </button>
          </div>
        </div>

        <div
          ref={scrollRef}
          className="flex gap-4 overflow-x-auto pb-4 hide-scrollbar snap-x snap-mandatory -mx-4 px-4"
        >
          {products.map((p) => (
            <div
              key={p.id}
              className="min-w-[240px] sm:min-w-[260px] max-w-[280px] snap-start"
            >
              <ProductCard product={p} compact />
            </div>
          ))}
        </div>
      </div>
    </section>
  );
}
```

---

### 13. `src/components/store/cart-drawer.tsx`
*196 linhas*

```tsx
'use client';

import { X, Plus, Minus, Trash2, ShoppingBag, ArrowRight, ShieldCheck } from 'lucide-react';
import { useStore } from '@/lib/store';
import { formatPrice, calculateInstallment } from '@/lib/products';
import {
  Sheet,
  SheetContent,
  SheetHeader,
  SheetTitle,
} from '@/components/ui/sheet';

export function CartDrawer() {
  const open = useStore((s) => s.cartOpen);
  const setOpen = useStore((s) => s.setCartOpen);
  const cart = useStore((s) => s.cart);
  const updateQuantity = useStore((s) => s.updateQuantity);
  const removeFromCart = useStore((s) => s.removeFromCart);
  const total = useStore((s) => s.cartTotal());
  const navigate = useStore((s) => s.navigate);

  const pixTotal = total * 0.95;
  const installment = total / 12;

  const goCheckout = () => {
    setOpen(false);
    navigate({ type: 'checkout' });
  };

  return (
    <Sheet open={open} onOpenChange={setOpen}>
      <SheetContent className="w-full sm:max-w-md p-0 flex flex-col">
        <SheetHeader className="px-5 py-4 border-b border-border flex-row items-center justify-between space-y-0">
          <SheetTitle className="flex items-center gap-2 text-lg">
            <ShoppingBag className="h-5 w-5 text-primary" />
            Seu carrinho
            <span className="text-sm text-muted-foreground font-normal">
              ({cart.reduce((s, i) => s + i.quantity, 0)} itens)
            </span>
          </SheetTitle>
          <button
            onClick={() => setOpen(false)}
            className="p-1.5 hover:bg-muted rounded-md"
            aria-label="Fechar"
          >
            <X className="h-4 w-4" />
          </button>
        </SheetHeader>

        {cart.length === 0 ? (
          <div className="flex-1 flex flex-col items-center justify-center px-6 py-12 text-center">
            <div className="h-20 w-20 rounded-full bg-muted flex items-center justify-center mb-4">
              <ShoppingBag className="h-10 w-10 text-muted-foreground" />
            </div>
            <h3 className="text-lg font-semibold mb-1">Seu carrinho está vazio</h3>
            <p className="text-sm text-muted-foreground mb-6">
              Adicione papéis e acessórios para seus projetos criativos.
            </p>
            <button
              onClick={() => {
                setOpen(false);
                navigate({ type: 'home' });
              }}
              className="px-5 py-2.5 bg-primary text-primary-foreground rounded-lg font-medium hover:bg-primary/90 transition"
            >
              Continuar comprando
            </button>
          </div>
        ) : (
          <>
            <div className="flex-1 overflow-y-auto px-3 py-3">
              <ul className="space-y-2">
                {cart.map((item) => (
                  <li
                    key={item.product.id}
                    className="flex gap-3 p-2 rounded-lg hover:bg-muted/50 transition"
                  >
                    { }
                    <img
                      src={item.product.image}
                      alt={item.product.name}
                      className="h-20 w-20 rounded-md object-cover border border-border flex-shrink-0"
                    />
                    <div className="flex-1 min-w-0 flex flex-col">
                      <h4 className="text-sm font-medium line-clamp-2">
                        {item.product.name}
                      </h4>
                      {item.product.color && (
                        <p className="text-[11px] text-muted-foreground mt-0.5">
                          Cor: {item.product.color}
                        </p>
                      )}
                      <div className="flex items-center justify-between mt-auto">
                        <div className="flex items-center gap-1 border border-border rounded-md bg-card">
                          <button
                            onClick={() =>
                              updateQuantity(item.product.id, item.quantity - 1)
                            }
                            className="h-7 w-7 flex items-center justify-center hover:bg-muted rounded-l-md"
                            aria-label="Diminuir"
                          >
                            <Minus className="h-3 w-3" />
                          </button>
                          <span className="w-7 text-center text-sm font-medium">
                            {item.quantity}
                          </span>
                          <button
                            onClick={() =>
                              updateQuantity(item.product.id, item.quantity + 1)
                            }
                            className="h-7 w-7 flex items-center justify-center hover:bg-muted rounded-r-md"
                            aria-label="Aumentar"
                          >
                            <Plus className="h-3 w-3" />
                          </button>
                        </div>
                        <span className="text-sm font-bold">
                          {formatPrice(item.product.price * item.quantity)}
                        </span>
                      </div>
                    </div>
                    <button
                      onClick={() => removeFromCart(item.product.id)}
                      className="p-1.5 text-muted-foreground hover:text-destructive transition self-start"
                      aria-label="Remover"
                    >
                      <Trash2 className="h-4 w-4" />
                    </button>
                  </li>
                ))}
              </ul>
            </div>

            <div className="border-t border-border p-4 space-y-3 bg-card">
              {/* Pix discount */}
              <div className="bg-secondary/15 border border-secondary/30 rounded-lg p-3 flex items-center justify-between">
                <div>
                  <p className="text-xs text-muted-foreground">Pagamento no Pix</p>
                  <p className="text-sm font-bold text-primary">
                    {formatPrice(pixTotal)}{' '}
                    <span className="text-xs text-accent font-medium">
                      (-5%)
                    </span>
                  </p>
                </div>
                <span className="text-xs px-2 py-1 bg-accent text-accent-foreground rounded font-medium">
                  Economize {formatPrice(total - pixTotal)}
                </span>
              </div>

              <div className="flex items-center justify-between text-sm">
                <span className="text-muted-foreground">Subtotal</span>
                <span className="font-semibold">{formatPrice(total)}</span>
              </div>
              <div className="flex items-center justify-between text-sm">
                <span className="text-muted-foreground">Frete</span>
                <span className="text-muted-foreground">Calculado no checkout</span>
              </div>
              <div className="flex items-center justify-between text-sm">
                <span className="text-muted-foreground">Ou 12x de</span>
                <span className="font-medium">{formatPrice(installment)}</span>
              </div>
              <div className="border-t border-border pt-3 flex items-center justify-between">
                <span className="font-semibold">Total</span>
                <span className="text-xl font-bold text-primary">
                  {formatPrice(total)}
                </span>
              </div>

              <button
                onClick={goCheckout}
                className="w-full h-12 bg-primary text-primary-foreground rounded-lg font-semibold hover:bg-primary/90 transition flex items-center justify-center gap-2"
              >
                Finalizar compra
                <ArrowRight className="h-4 w-4" />
              </button>

              <button
                onClick={() => setOpen(false)}
                className="w-full h-10 text-sm text-muted-foreground hover:text-foreground transition"
              >
                Continuar comprando
              </button>

              <div className="flex items-center justify-center gap-1.5 text-[11px] text-muted-foreground">
                <ShieldCheck className="h-3 w-3" />
                Compra 100% segura e protegida
              </div>
            </div>
          </>
        )}
      </SheetContent>
    </Sheet>
  );
}
```

---

### 14. `src/components/store/search-dialog.tsx`
*250 linhas*

```tsx
'use client';

import { useState, useEffect, useMemo, useRef } from 'react';
import { Search, X, TrendingUp, ArrowRight } from 'lucide-react';
import { useStore } from '@/lib/store';
import { products, categories, formatPrice } from '@/lib/products';
import {
  Dialog,
  DialogContent,
  DialogHeader,
  DialogTitle,
} from '@/components/ui/dialog';

export function SearchDialog() {
  const open = useStore((s) => s.searchOpen);
  const setOpen = useStore((s) => s.setSearchOpen);
  const navigate = useStore((s) => s.navigate);
  const [query, setQuery] = useState('');
  const inputRef = useRef<HTMLInputElement>(null);

  const handleOpenChange = (nextOpen: boolean) => {
    setOpen(nextOpen);
    if (!nextOpen) {
      // Reset query when closing
      setTimeout(() => setQuery(''), 200);
    }
  };

  // Keyboard shortcut "/" to open search
  useEffect(() => {
    const onKey = (e: KeyboardEvent) => {
      if (
        e.key === '/' &&
        !open &&
        document.activeElement?.tagName !== 'INPUT' &&
        document.activeElement?.tagName !== 'TEXTAREA'
      ) {
        e.preventDefault();
        setOpen(true);
      }
      if (e.key === 'Escape' && open) {
        handleOpenChange(false);
      }
    };
    window.addEventListener('keydown', onKey);
    return () => window.removeEventListener('keydown', onKey);
     
  }, [open, setOpen]);

  useEffect(() => {
    if (open) {
      const t = setTimeout(() => inputRef.current?.focus(), 50);
      return () => clearTimeout(t);
    }
  }, [open]);

  const results = useMemo(() => {
    if (!query.trim()) return [];
    const q = query.toLowerCase();
    return products
      .filter(
        (p) =>
          p.name.toLowerCase().includes(q) ||
          p.description.toLowerCase().includes(q) ||
          p.color?.toLowerCase().includes(q) ||
          p.category.toLowerCase().includes(q)
      )
      .slice(0, 8);
  }, [query]);

  const matchingCategories = useMemo(() => {
    if (!query.trim()) return [];
    const q = query.toLowerCase();
    return categories
      .filter(
        (c) =>
          c.name.toLowerCase().includes(q) ||
          c.description.toLowerCase().includes(q)
      )
      .slice(0, 3);
  }, [query]);

  const suggestions = ['Papel Kraft', 'Color Plus', 'Laminado Ouro', 'Adesivos', 'Grampeador'];

  const goToProduct = (slug: string) => {
    handleOpenChange(false);
    navigate({ type: 'product', slug });
  };

  const goToCategory = (slug: string) => {
    handleOpenChange(false);
    navigate({ type: 'category', slug });
  };

  return (
    <Dialog open={open} onOpenChange={handleOpenChange}>
      <DialogContent className="p-0 max-w-2xl top-[15%] translate-y-0 gap-0 overflow-hidden">
        <DialogHeader className="px-0 py-0">
          <DialogTitle className="sr-only">Buscar produtos</DialogTitle>
        </DialogHeader>
        <div className="flex items-center gap-3 px-4 py-3 border-b border-border">
          <Search className="h-5 w-5 text-muted-foreground" />
          <input
            ref={inputRef}
            type="text"
            value={query}
            onChange={(e) => setQuery(e.target.value)}
            placeholder="Buscar papéis, adesivos, acessórios..."
            className="flex-1 bg-transparent text-base outline-none placeholder:text-muted-foreground"
          />
          <button
            onClick={() => handleOpenChange(false)}
            className="p-1.5 hover:bg-muted rounded-md"
            aria-label="Fechar"
          >
            <X className="h-4 w-4" />
          </button>
        </div>

        <div className="max-h-[60vh] overflow-y-auto">
          {!query.trim() && (
            <div className="p-4">
              <div className="mb-4">
                <p className="text-xs uppercase tracking-wider text-muted-foreground mb-2">
                  Buscas populares
                </p>
                <div className="flex flex-wrap gap-2">
                  {suggestions.map((s) => (
                    <button
                      key={s}
                      onClick={() => setQuery(s)}
                      className="px-3 py-1.5 text-sm bg-muted hover:bg-secondary/30 rounded-full transition border border-border"
                    >
                      {s}
                    </button>
                  ))}
                </div>
              </div>
              <div>
                <p className="text-xs uppercase tracking-wider text-muted-foreground mb-2 flex items-center gap-1">
                  <TrendingUp className="h-3 w-3" />
                  Mais procurados
                </p>
                <ul className="space-y-1">
                  {products.slice(0, 4).map((p) => (
                    <li key={p.id}>
                      <button
                        onClick={() => goToProduct(p.slug)}
                        className="w-full flex items-center gap-3 p-2 rounded-lg hover:bg-muted transition text-left"
                      >
                        { }
                        <img
                          src={p.image}
                          alt={p.name}
                          className="h-12 w-12 rounded-md object-cover border border-border"
                        />
                        <div className="flex-1 min-w-0">
                          <p className="text-sm font-medium line-clamp-1">
                            {p.name}
                          </p>
                          <p className="text-xs text-muted-foreground">
                            {formatPrice(p.price)}
                          </p>
                        </div>
                        <ArrowRight className="h-4 w-4 text-muted-foreground" />
                      </button>
                    </li>
                  ))}
                </ul>
              </div>
            </div>
          )}

          {query.trim() && matchingCategories.length > 0 && (
            <div className="p-4 border-b border-border">
              <p className="text-xs uppercase tracking-wider text-muted-foreground mb-2">
                Categorias
              </p>
              <ul className="space-y-1">
                {matchingCategories.map((c) => (
                  <li key={c.slug}>
                    <button
                      onClick={() => goToCategory(c.slug)}
                      className="w-full flex items-center justify-between p-2 rounded-lg hover:bg-muted transition text-left"
                    >
                      <span className="text-sm font-medium">{c.name}</span>
                      <ArrowRight className="h-4 w-4 text-muted-foreground" />
                    </button>
                  </li>
                ))}
              </ul>
            </div>
          )}

          {query.trim() && (
            <div className="p-4">
              <p className="text-xs uppercase tracking-wider text-muted-foreground mb-2">
                {results.length > 0
                  ? `Produtos (${results.length})`
                  : 'Nenhum produto encontrado'}
              </p>
              {results.length > 0 && (
                <ul className="space-y-1">
                  {results.map((p) => (
                    <li key={p.id}>
                      <button
                        onClick={() => goToProduct(p.slug)}
                        className="w-full flex items-center gap-3 p-2 rounded-lg hover:bg-muted transition text-left"
                      >
                        { }
                        <img
                          src={p.image}
                          alt={p.name}
                          className="h-14 w-14 rounded-md object-cover border border-border"
                        />
                        <div className="flex-1 min-w-0">
                          <p className="text-sm font-medium line-clamp-1">
                            {p.name}
                          </p>
                          <div className="flex items-center gap-2">
                            <span className="text-xs text-muted-foreground">
                              {formatPrice(p.price)}
                            </span>
                            {p.color && (
                              <span className="text-[10px] text-muted-foreground">
                                • {p.color}
                              </span>
                            )}
                          </div>
                        </div>
                        <ArrowRight className="h-4 w-4 text-muted-foreground" />
                      </button>
                    </li>
                  ))}
                </ul>
              )}
              {results.length === 0 && matchingCategories.length === 0 && (
                <div className="text-center py-8 text-sm text-muted-foreground">
                  Tente buscar por &quot;colorido&quot;, &quot;laminado&quot;,
                  &quot;adesivo&quot; ou &quot;acessório&quot;.
                </div>
              )}
            </div>
          )}
        </div>
      </DialogContent>
    </Dialog>
  );
}
```

---

### 15. `src/components/store/quick-view-dialog.tsx`
*238 linhas*

```tsx
'use client';

import { useState } from 'react';
import { X, Heart, ShoppingBag, Minus, Plus, Check, Truck, ShieldCheck, RotateCcw } from 'lucide-react';
import { useStore } from '@/lib/store';
import { formatPrice, calculateInstallment } from '@/lib/products';
import {
  Dialog,
  DialogContent,
} from '@/components/ui/dialog';
import { toast } from 'sonner';
import { cn } from '@/lib/utils';

export function QuickViewDialog() {
  const product = useStore((s) => s.quickViewProduct);
  const setProduct = useStore((s) => s.setQuickViewProduct);
  const addToCart = useStore((s) => s.addToCart);
  const navigate = useStore((s) => s.navigate);
  const toggleWishlist = useStore((s) => s.toggleWishlist);
  const isWishlisted = useStore((s) =>
    product ? s.isWishlisted(product.id) : false
  );

  const [qty, setQty] = useState(1);
  const [tab, setTab] = useState<'description' | 'specs'>('description');

  const open = !!product;

  const handleClose = () => {
    setProduct(null);
    setQty(1);
    setTab('description');
  };

  if (!product) return null;

  const handleAddToCart = () => {
    addToCart(product, qty);
    toast.success(`${qty}x ${product.name} adicionado ao carrinho`);
    handleClose();
  };

  const handleWishlist = () => {
    toggleWishlist(product.id);
    toast.success(
      isWishlisted
        ? 'Removido da lista de desejos'
        : 'Adicionado à lista de desejos'
    );
  };

  const goToProduct = () => {
    const slug = product.slug;
    handleClose();
    navigate({ type: 'product', slug });
  };

  return (
    <Dialog open={open} onOpenChange={(o) => !o && handleClose()}>
      <DialogContent className="max-w-4xl p-0 overflow-hidden">
        <button
          onClick={handleClose}
          className="absolute top-3 right-3 z-10 h-9 w-9 rounded-full bg-card/80 backdrop-blur hover:bg-card border border-border flex items-center justify-center"
          aria-label="Fechar"
        >
          <X className="h-4 w-4" />
        </button>

        <div className="grid md:grid-cols-2 max-h-[85vh] overflow-y-auto">
          {/* Image */}
          <div className="relative aspect-square bg-muted">
            { }
            <img
              src={product.image}
              alt={product.name}
              className="h-full w-full object-cover"
            />
            <div className="absolute top-3 left-3 flex flex-col gap-1">
              {product.isNew && (
                <span className="px-2 py-0.5 text-[10px] uppercase font-bold tracking-wider bg-primary text-primary-foreground rounded">
                  Novo
                </span>
              )}
              {product.isSale && (
                <span className="px-2 py-0.5 text-[10px] uppercase font-bold tracking-wider bg-accent text-accent-foreground rounded">
                  Oferta
                </span>
              )}
            </div>
          </div>

          {/* Content */}
          <div className="p-5 md:p-6 flex flex-col">
            {product.color && (
              <span className="text-xs uppercase tracking-wider text-muted-foreground mb-1">
                Cor: {product.color}
              </span>
            )}
            <h2
              className="text-xl md:text-2xl font-bold mb-2"
              style={{ fontFamily: 'var(--font-serif)' }}
            >
              {product.name}
            </h2>

            <div className="flex items-center gap-2 mb-3">
              <span className="text-2xl font-bold text-foreground">
                {formatPrice(product.price)}
              </span>
              <span className="text-sm text-accent font-medium">
                ou {formatPrice(product.pixPrice)} no Pix
              </span>
            </div>
            <p className="text-xs text-muted-foreground mb-4">
              12x de {calculateInstallment(product.price)} sem juros
            </p>

            {/* Tabs */}
            <div className="flex gap-1 border-b border-border mb-3">
              <button
                onClick={() => setTab('description')}
                className={cn(
                  'px-3 py-2 text-sm font-medium border-b-2 -mb-px transition',
                  tab === 'description'
                    ? 'border-primary text-primary'
                    : 'border-transparent text-muted-foreground hover:text-foreground'
                )}
              >
                Descrição
              </button>
              <button
                onClick={() => setTab('specs')}
                className={cn(
                  'px-3 py-2 text-sm font-medium border-b-2 -mb-px transition',
                  tab === 'specs'
                    ? 'border-primary text-primary'
                    : 'border-transparent text-muted-foreground hover:text-foreground'
                )}
              >
                Detalhes
              </button>
            </div>
            <div className="text-sm text-muted-foreground mb-4 max-h-32 overflow-y-auto pr-2">
              {tab === 'description' ? (
                <p className="leading-relaxed">{product.description}</p>
              ) : (
                <ul className="space-y-1">
                  <li>
                    <strong>SKU:</strong> {product.id}
                  </li>
                  <li>
                    <strong>Categoria:</strong>{' '}
                    {product.category.replace(/-/g, ' ')}
                  </li>
                  {product.color && (
                    <li>
                      <strong>Cor:</strong> {product.color}
                    </li>
                  )}
                  <li>
                    <strong>Disponibilidade:</strong>{' '}
                    {product.inStock ? 'Em estoque' : 'Esgotado'}
                  </li>
                  <li>
                    <strong>Avaliação:</strong> {product.rating.toFixed(1)} / 5
                    ({product.reviews} avaliações)
                  </li>
                </ul>
              )}
            </div>

            {/* Quantity + add to cart */}
            <div className="flex items-center gap-2 mb-3 mt-auto">
              <div className="flex items-center gap-1 border border-border rounded-lg bg-card">
                <button
                  onClick={() => setQty(Math.max(1, qty - 1))}
                  className="h-10 w-10 flex items-center justify-center hover:bg-muted rounded-l-lg"
                  aria-label="Diminuir"
                >
                  <Minus className="h-4 w-4" />
                </button>
                <span className="w-10 text-center text-sm font-medium">{qty}</span>
                <button
                  onClick={() => setQty(qty + 1)}
                  className="h-10 w-10 flex items-center justify-center hover:bg-muted rounded-r-lg"
                  aria-label="Aumentar"
                >
                  <Plus className="h-4 w-4" />
                </button>
              </div>
              <button
                onClick={handleAddToCart}
                className="flex-1 h-10 bg-primary text-primary-foreground rounded-lg font-semibold hover:bg-primary/90 transition flex items-center justify-center gap-2"
              >
                <ShoppingBag className="h-4 w-4" />
                Adicionar — {formatPrice(product.price * qty)}
              </button>
              <button
                onClick={handleWishlist}
                className={cn(
                  'h-10 w-10 border border-border rounded-lg flex items-center justify-center hover:bg-muted transition',
                  isWishlisted && 'bg-accent text-accent-foreground border-accent'
                )}
                aria-label="Lista de desejos"
              >
                <Heart className={cn('h-4 w-4', isWishlisted && 'fill-current')} />
              </button>
            </div>

            <button
              onClick={goToProduct}
              className="text-sm text-primary hover:underline mb-4 self-start"
            >
              Ver página completa →
            </button>

            {/* Trust badges */}
            <div className="grid grid-cols-3 gap-2 text-[10px] text-muted-foreground pt-3 border-t border-border">
              <div className="flex flex-col items-center text-center gap-1">
                <Truck className="h-4 w-4 text-primary" />
                <span>Envio para todo Brasil</span>
              </div>
              <div className="flex flex-col items-center text-center gap-1">
                <RotateCcw className="h-4 w-4 text-primary" />
                <span>7 dias para troca</span>
              </div>
              <div className="flex flex-col items-center text-center gap-1">
                <ShieldCheck className="h-4 w-4 text-primary" />
                <span>Compra protegida</span>
              </div>
            </div>
          </div>
        </div>
      </DialogContent>
    </Dialog>
  );
}
```

---

### 16. `src/components/store/stationery-icons.tsx`
*245 linhas*

```tsx
'use client';

import type { CSSProperties } from 'react';

/**
 * Animated stationery SVG icons.
 * Each icon has its own subtle animation defined in globals.css.
 * All icons inherit currentColor for tinting.
 */

type IconName =
  | 'scissors'
  | 'pencil'
  | 'paper'
  | 'clip'
  | 'ruler'
  | 'stamp'
  | 'pen'
  | 'notebook'
  | 'envelope'
  | 'paint';

interface IconProps {
  name: IconName;
  className?: string;
  style?: CSSProperties;
}

export function StationeryIcon({ name, className = '', style }: IconProps) {
  const common = {
    className: `stationery-icon stationery-${name} ${className}`,
    style,
    viewBox: '0 0 64 64',
    fill: 'none',
    xmlns: 'http://www.w3.org/2000/svg',
    'aria-hidden': true,
  } as const;

  switch (name) {
    case 'scissors':
      return (
        <svg {...common}>
          <circle cx="14" cy="46" r="7" stroke="currentColor" strokeWidth="2.5" />
          <circle cx="14" cy="18" r="7" stroke="currentColor" strokeWidth="2.5" />
          <path d="M19 22 L52 44" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round" />
          <path d="M19 42 L52 20" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round" />
          <circle cx="32" cy="32" r="2" fill="currentColor" />
        </svg>
      );
    case 'pencil':
      return (
        <svg {...common}>
          <path
            d="M14 50 L14 42 L42 14 L50 22 L22 50 Z"
            stroke="currentColor"
            strokeWidth="2.5"
            strokeLinejoin="round"
          />
          <path d="M38 18 L46 26" stroke="currentColor" strokeWidth="2.5" />
          <path d="M14 50 L18 46" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round" />
        </svg>
      );
    case 'paper':
      return (
        <svg {...common}>
          <path
            d="M16 8 L40 8 L52 20 L52 56 L16 56 Z"
            stroke="currentColor"
            strokeWidth="2.5"
            strokeLinejoin="round"
          />
          <path d="M40 8 L40 20 L52 20" stroke="currentColor" strokeWidth="2.5" strokeLinejoin="round" />
          <path d="M22 28 L46 28" stroke="currentColor" strokeWidth="2" strokeLinecap="round" />
          <path d="M22 36 L46 36" stroke="currentColor" strokeWidth="2" strokeLinecap="round" />
          <path d="M22 44 L38 44" stroke="currentColor" strokeWidth="2" strokeLinecap="round" />
        </svg>
      );
    case 'clip':
      return (
        <svg {...common}>
          <path
            d="M24 56 L24 24 C24 18 28 14 32 14 C36 14 40 18 40 24 L40 44"
            stroke="currentColor"
            strokeWidth="2.5"
            strokeLinecap="round"
          />
          <path
            d="M32 24 L32 48"
            stroke="currentColor"
            strokeWidth="2.5"
            strokeLinecap="round"
          />
        </svg>
      );
    case 'ruler':
      return (
        <svg {...common}>
          <rect
            x="6"
            y="26"
            width="52"
            height="12"
            rx="1"
            stroke="currentColor"
            strokeWidth="2.5"
          />
          <path d="M14 26 L14 32" stroke="currentColor" strokeWidth="2" />
          <path d="M22 26 L22 30" stroke="currentColor" strokeWidth="2" />
          <path d="M30 26 L30 32" stroke="currentColor" strokeWidth="2" />
          <path d="M38 26 L38 30" stroke="currentColor" strokeWidth="2" />
          <path d="M46 26 L46 32" stroke="currentColor" strokeWidth="2" />
        </svg>
      );
    case 'stamp':
      return (
        <svg {...common}>
          <rect x="20" y="14" width="24" height="20" rx="2" stroke="currentColor" strokeWidth="2.5" />
          <path d="M14 44 L50 44 L50 50 L14 50 Z" stroke="currentColor" strokeWidth="2.5" strokeLinejoin="round" />
          <path d="M28 34 L28 44" stroke="currentColor" strokeWidth="2.5" />
          <path d="M36 34 L36 44" stroke="currentColor" strokeWidth="2.5" />
        </svg>
      );
    case 'pen':
      return (
        <svg {...common}>
          <path
            d="M40 10 L54 24 L24 54 L10 54 L10 40 Z"
            stroke="currentColor"
            strokeWidth="2.5"
            strokeLinejoin="round"
          />
          <path d="M36 14 L50 28" stroke="currentColor" strokeWidth="2.5" />
          <path d="M10 54 L20 44" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round" />
        </svg>
      );
    case 'notebook':
      return (
        <svg {...common}>
          <rect x="16" y="10" width="32" height="44" rx="2" stroke="currentColor" strokeWidth="2.5" />
          <path d="M22 10 L22 54" stroke="currentColor" strokeWidth="2.5" />
          <path d="M28 22 L42 22" stroke="currentColor" strokeWidth="2" strokeLinecap="round" />
          <path d="M28 30 L42 30" stroke="currentColor" strokeWidth="2" strokeLinecap="round" />
          <path d="M28 38 L38 38" stroke="currentColor" strokeWidth="2" strokeLinecap="round" />
        </svg>
      );
    case 'envelope':
      return (
        <svg {...common}>
          <rect x="8" y="16" width="48" height="32" rx="2" stroke="currentColor" strokeWidth="2.5" />
          <path d="M8 18 L32 38 L56 18" stroke="currentColor" strokeWidth="2.5" strokeLinejoin="round" />
        </svg>
      );
    case 'paint':
      return (
        <svg {...common}>
          <path
            d="M32 8 C20 8 14 16 14 24 C14 30 18 32 20 36 L20 44 L44 44 L44 36 C46 32 50 30 50 24 C50 16 44 8 32 8 Z"
            stroke="currentColor"
            strokeWidth="2.5"
            strokeLinejoin="round"
          />
          <path d="M22 48 L42 48" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round" />
          <path d="M24 52 L40 52" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round" />
          <path d="M28 56 L36 56" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round" />
        </svg>
      );
    default:
      return null;
  }
}

/**
 * Floating background icons — decorative SVGs scattered behind content.
 * Use absolute-positioned inside a relative container.
 */
interface FloatingIconProps {
  name: IconName;
  className?: string;
  style?: CSSProperties;
  size?: number;
}

export function FloatingStationeryIcon({
  name,
  className = '',
  style,
  size = 64,
}: FloatingIconProps) {
  return (
    <div
      className={`pointer-events-none absolute opacity-20 text-current ${className}`}
      style={{ width: size, height: size, ...style }}
    >
      <StationeryIcon name={name} className="w-full h-full" />
    </div>
  );
}

/**
 * Decorative icon strip — used between sections.
 */
const allIcons: IconName[] = [
  'scissors',
  'pencil',
  'paper',
  'clip',
  'ruler',
  'stamp',
  'pen',
  'notebook',
  'envelope',
  'paint',
];

export function StationeryIconStrip() {
  return (
    <div className="py-6 border-y border-border bg-muted/30 overflow-hidden">
      <div className="flex animate-marquee gap-12 w-max">
        {[...allIcons, ...allIcons].map((icon, i) => (
          <div
            key={i}
            className="flex items-center gap-3 text-muted-foreground/60"
          >
            <div className="h-8 w-8">
              <StationeryIcon name={icon} className="w-full h-full" />
            </div>
            <span className="text-sm uppercase tracking-wider font-medium">
              {icon === 'paper' && 'Papéis especiais'}
              {icon === 'scissors' && 'Corte preciso'}
              {icon === 'pencil' && 'Lápis & grafites'}
              {icon === 'clip' && 'Organização'}
              {icon === 'ruler' && 'Medição exata'}
              {icon === 'stamp' && 'Carimbos'}
              {icon === 'pen' && 'Canetas'}
              {icon === 'notebook' && 'Cadernos'}
              {icon === 'envelope' && 'Convites'}
              {icon === 'paint' && 'Arte & tinta'}
            </span>
          </div>
        ))}
      </div>
    </div>
  );
}
```

---

### 17. `src/components/store/whatsapp-float.tsx`
*55 linhas*

```tsx
'use client';

import { useState, useEffect, useSyncExternalStore } from 'react';
import { MessageCircle, X } from 'lucide-react';
import { storeInfo } from '@/lib/products';

// useSyncExternalStore to safely detect client-side rendering without hydration mismatch
const emptySubscribe = () => () => {};
const getSnapshot = () => true;
const getServerSnapshot = () => false;

export function WhatsAppFloat() {
  const [showLabel, setShowLabel] = useState(false);
  const mounted = useSyncExternalStore(emptySubscribe, getSnapshot, getServerSnapshot);

  useEffect(() => {
    const t = setTimeout(() => setShowLabel(true), 2500);
    return () => clearTimeout(t);
  }, []);

  if (!mounted) return null;

  const href = `https://wa.me/${storeInfo.whatsapp}?text=${encodeURIComponent(
    'Olá! Vim pelo site da Escrisam Papéis e gostaria de mais informações.'
  )}`;

  return (
    <div className="fixed bottom-4 right-4 z-40 flex items-end gap-2">
      {showLabel && (
        <div className="hidden sm:flex items-center gap-2 bg-card border border-border shadow-lg rounded-full pl-3 pr-1 py-1 mb-1 animate-in fade-in slide-in-from-right-4 duration-300">
          <span className="text-sm text-foreground">
            Precisa de ajuda? Fale conosco!
          </span>
          <button
            onClick={() => setShowLabel(false)}
            className="h-6 w-6 rounded-full hover:bg-muted flex items-center justify-center"
            aria-label="Fechar"
          >
            <X className="h-3 w-3" />
          </button>
        </div>
      )}
      <a
        href={href}
        target="_blank"
        rel="noopener noreferrer"
        className="h-14 w-14 rounded-full bg-[#25D366] text-white shadow-xl hover:scale-110 transition flex items-center justify-center"
        aria-label="Falar no WhatsApp"
      >
        <MessageCircle className="h-7 w-7 fill-white" />
      </a>
    </div>
  );
}
```

---

### 18. `src/components/store/views/home-view.tsx`
*214 linhas*

```tsx
'use client';

import { HeroSlider } from '../hero-slider';
import { CategoryGrid } from '../category-grid';
import { ProductCarousel } from '../product-carousel';
import { getNewProducts, getSaleProducts, products } from '@/lib/products';
import { Sparkles, Truck, Tag, ShieldCheck, ArrowRight } from 'lucide-react';
import { useStore } from '@/lib/store';
import { StationeryIconStrip, StationeryIcon, FloatingStationeryIcon } from '../stationery-icons';

export function HomeView() {
  const navigate = useStore((s) => s.navigate);
  const newProducts = getNewProducts();
  const saleProducts = getSaleProducts();
  const featuredProducts = products.filter(
    (p) => p.rating >= 4.7 && p.reviews >= 20
  );

  return (
    <div>
      <HeroSlider />

      <StationeryIconStrip />

      <CategoryGrid />

      <ProductCarousel
        title="Lançamentos"
        subtitle="Novidades que acabaram de chegar para o seu projeto"
        badge="Novidades"
        products={newProducts}
      />

      {/* Promo banner */}
      <section className="py-8">
        <div className="mx-auto max-w-7xl px-4">
          <div className="relative rounded-3xl overflow-hidden bg-gradient-to-br from-[#F97316] via-[#EA580C] to-[#7C2D12] p-8 md:p-12">
            <div className="absolute inset-0 opacity-20">
              <svg width="100%" height="100%" xmlns="http://www.w3.org/2000/svg">
                <defs>
                  <pattern id="hero-promo" x="0" y="0" width="60" height="60" patternUnits="userSpaceOnUse">
                    <path d="M0,30 Q15,15 30,30 T60,30" stroke="white" fill="none" strokeWidth="0.5" />
                  </pattern>
                </defs>
                <rect width="100%" height="100%" fill="url(#hero-promo)" />
              </svg>
            </div>

            {/* Floating stationery icons */}
            <FloatingStationeryIcon name="stamp" size={80} className="text-white top-6 right-[8%] opacity-25" />
            <FloatingStationeryIcon name="notebook" size={56} className="text-white bottom-8 right-[22%] opacity-20" />
            <div className="relative flex flex-col md:flex-row items-center justify-between gap-6 text-white">
              <div className="max-w-md">
                <span className="inline-block px-2.5 py-1 text-[10px] uppercase tracking-wider font-bold bg-white/20 backdrop-blur rounded mb-3">
                  Campanha da semana
                </span>
                <h3
                  className="text-3xl md:text-4xl font-bold mb-2"
                  style={{ fontFamily: 'var(--font-serif)' }}
                >
                  Kit Criativo com 15% OFF
                </h3>
                <p className="text-white/90">
                  Monte seu kit com 5 papéis Color Plus e ganhe desconto
                  progressivo. Perfeito para começar seu próximo projeto.
                </p>
              </div>
              <button
                onClick={() => navigate({ type: 'category', slug: 'kits' })}
                className="px-6 py-3 bg-white text-foreground rounded-full font-semibold hover:bg-white/90 transition flex items-center gap-2 whitespace-nowrap"
              >
                Montar meu kit
                <ArrowRight className="h-4 w-4" />
              </button>
            </div>
          </div>
        </div>
      </section>

      <ProductCarousel
        title="Ofertas especiais"
        subtitle="Produtos selecionados com preços reduzidos por tempo limitado"
        badge="Ofertas"
        accentColor="accent"
        products={saleProducts}
      />

      {/* Featured editorial section */}
      <section className="py-12 md:py-16">
        <div className="mx-auto max-w-7xl px-4">
          <div className="grid md:grid-cols-2 gap-8 items-center">
            <div className="order-2 md:order-1">
              <span className="inline-block text-xs uppercase tracking-[0.25em] text-accent font-medium mb-2">
                Sobre a Escrisam
              </span>
              <h2
                className="text-3xl md:text-4xl font-bold mb-4 leading-tight"
                style={{ fontFamily: 'var(--font-serif)' }}
              >
                Mais de 15 anos abastecendo projetos criativos em Goiás
              </h2>
              <p className="text-muted-foreground mb-4 leading-relaxed">
                A Escrisam Papéis é referência em Goiânia no fornecimento de
                papéis especiais, adesivos e acessórios para artesanato, gráfica
                e projetos criativos. Trabalhamos com marcas consolidadas como
                Color Plus, 3M, Kora e Report, garantindo qualidade em cada
                pacote que sai da nossa loja.
              </p>
              <p className="text-muted-foreground mb-6 leading-relaxed">
                Atendemos tanto clientes finais quanto profissionais, com um
                catálogo que cresce semanalmente. Se você não encontrou o papel
                que procura, fale conosco — buscamos sob demanda.
              </p>
              <div className="flex flex-wrap gap-3">
                <button
                  onClick={() => navigate({ type: 'about' })}
                  className="px-5 py-2.5 bg-primary text-primary-foreground rounded-lg font-medium hover:bg-primary/90 transition"
                >
                  Conheça nossa história
                </button>
                <button
                  onClick={() => navigate({ type: 'contact' })}
                  className="px-5 py-2.5 border border-border rounded-lg font-medium hover:bg-muted transition"
                >
                  Fale conosco
                </button>
              </div>
            </div>
            <div className="order-1 md:order-2 grid grid-cols-2 gap-3">
              {products.slice(0, 4).map((p, i) => (
                <div
                  key={p.id}
                  className={`relative rounded-2xl overflow-hidden ${
                    i % 2 === 0 ? 'translate-y-4' : ''
                  }`}
                >
                  { }
                  <img
                    src={p.image}
                    alt={p.name}
                    className="aspect-square w-full object-cover"
                  />
                </div>
              ))}
            </div>
          </div>
        </div>
      </section>

      {/* Best-rated carousel */}
      <ProductCarousel
        title="Mais amados pelos clientes"
        subtitle="Os produtos com as melhores avaliações da nossa comunidade criativa"
        badge="Top rated"
        products={featuredProducts}
      />

      {/* Final CTA */}
      <section className="py-12 md:py-16 bg-muted/30">
        <div className="mx-auto max-w-3xl px-4 text-center">
          <div className="flex items-center justify-center gap-3 md:gap-5 mb-6 text-primary">
            <div className="h-10 w-10 md:h-12 md:w-12"><StationeryIcon name="scissors" /></div>
            <div className="h-10 w-10 md:h-12 md:w-12"><StationeryIcon name="pencil" /></div>
            <div className="h-10 w-10 md:h-12 md:w-12"><StationeryIcon name="paper" /></div>
            <div className="h-10 w-10 md:h-12 md:w-12"><StationeryIcon name="paint" /></div>
            <div className="h-10 w-10 md:h-12 md:w-12"><StationeryIcon name="ruler" /></div>
          </div>
          <span className="inline-block text-xs uppercase tracking-[0.25em] text-accent font-medium mb-2">
            Por que comprar na Escrisam?
          </span>
          <h2
            className="text-3xl md:text-4xl font-bold mb-6"
            style={{ fontFamily: 'var(--font-serif)' }}
          >
            Qualidade, variedade e atendimento próximo
          </h2>
          <div className="grid sm:grid-cols-3 gap-4 mt-8">
            {[
              {
                icon: Truck,
                title: 'Envio para todo Brasil',
                desc: 'Despachamos para todos os estados com transportadoras confiáveis e rastreamento.',
              },
              {
                icon: Tag,
                title: 'Preço justo',
                desc: '5% de desconto no Pix e parcelamento em 12x sem juros no cartão.',
              },
              {
                icon: ShieldCheck,
                title: 'Compra protegida',
                desc: 'Pagamento processado pelo Mercado Pago, com proteção total ao comprador.',
              },
            ].map((item, i) => (
              <div
                key={i}
                className="p-5 bg-card border border-border rounded-xl text-left"
              >
                <div className="h-11 w-11 rounded-full bg-secondary/30 flex items-center justify-center mb-3">
                  <item.icon className="h-5 w-5 text-primary" />
                </div>
                <h4 className="font-semibold mb-1">{item.title}</h4>
                <p className="text-sm text-muted-foreground leading-relaxed">
                  {item.desc}
                </p>
              </div>
            ))}
          </div>
        </div>
      </section>
    </div>
  );
}
```

---

### 19. `src/components/store/views/category-view.tsx`
*367 linhas*

```tsx
'use client';

import { useState, useMemo } from 'react';
import { SlidersHorizontal, X, ChevronDown } from 'lucide-react';
import { useStore } from '@/lib/store';
import {
  categories,
  getProductsByCategory,
  getCategoryBySlug,
  products,
} from '@/lib/products';
import { ProductCard } from '../product-card';
import { cn } from '@/lib/utils';
import {
  Sheet,
  SheetContent,
  SheetHeader,
  SheetTitle,
  SheetTrigger,
} from '@/components/ui/sheet';

type SortOption = 'relevance' | 'price-asc' | 'price-desc' | 'rating' | 'name';

interface FilterProps {
  availableColors: string[];
  selectedColors: string[];
  toggleColor: (color: string) => void;
  priceRange: [number, number];
  setPriceRange: (range: [number, number]) => void;
  clearFilters: () => void;
}

function FilterContent({
  availableColors,
  selectedColors,
  toggleColor,
  priceRange,
  setPriceRange,
  clearFilters,
}: FilterProps) {
  return (
    <div className="space-y-6">
      {availableColors.length > 0 && (
        <div>
          <h4 className="text-sm font-semibold mb-3">Cor</h4>
          <div className="flex flex-wrap gap-2">
            {availableColors.map((c) => (
              <button
                key={c}
                onClick={() => toggleColor(c)}
                className={cn(
                  'px-3 py-1.5 text-xs rounded-full border transition',
                  selectedColors.includes(c)
                    ? 'bg-primary text-primary-foreground border-primary'
                    : 'bg-card border-border hover:border-primary'
                )}
              >
                {c}
              </button>
            ))}
          </div>
        </div>
      )}

      <div>
        <h4 className="text-sm font-semibold mb-3">Faixa de preço</h4>
        <div className="space-y-2">
          <div className="flex items-center justify-between text-xs text-muted-foreground">
            <span>R$ {priceRange[0]}</span>
            <span>R$ {priceRange[1]}+</span>
          </div>
          <input
            type="range"
            min={0}
            max={100}
            value={priceRange[1]}
            onChange={(e) =>
              setPriceRange([priceRange[0], Number(e.target.value)])
            }
            className="w-full accent-primary"
          />
          <div className="grid grid-cols-2 gap-2 mt-3">
            {[
              { label: 'Até R$ 15', range: [0, 15] as [number, number] },
              { label: 'R$ 15 - R$ 25', range: [15, 25] as [number, number] },
              { label: 'R$ 25 - R$ 50', range: [25, 50] as [number, number] },
              { label: 'Acima de R$ 50', range: [50, 100] as [number, number] },
            ].map((p) => (
              <button
                key={p.label}
                onClick={() => setPriceRange(p.range)}
                className="px-2 py-1.5 text-xs rounded border border-border hover:bg-muted transition text-left"
              >
                {p.label}
              </button>
            ))}
          </div>
        </div>
      </div>

      {(selectedColors.length > 0 || priceRange[1] < 100) && (
        <button
          onClick={clearFilters}
          className="text-xs text-accent hover:underline"
        >
          Limpar filtros
        </button>
      )}
    </div>
  );
}

export function CategoryView({ slug }: { slug: string }) {
  const navigate = useStore((s) => s.navigate);
  const category = getCategoryBySlug(slug);
  const categoryProducts = useMemo(() => getProductsByCategory(slug), [slug]);

  const [sort, setSort] = useState<SortOption>('relevance');
  const [selectedColors, setSelectedColors] = useState<string[]>([]);
  const [priceRange, setPriceRange] = useState<[number, number]>([0, 100]);
  const [showFilters, setShowFilters] = useState(false);

  const availableColors = useMemo(() => {
    const set = new Set<string>();
    categoryProducts.forEach((p) => {
      if (p.color) set.add(p.color);
    });
    return Array.from(set).sort();
  }, [categoryProducts]);

  const filtered = useMemo(() => {
    let result = [...categoryProducts];
    if (selectedColors.length > 0) {
      result = result.filter((p) => p.color && selectedColors.includes(p.color));
    }
    result = result.filter(
      (p) => p.price >= priceRange[0] && p.price <= priceRange[1]
    );
    switch (sort) {
      case 'price-asc':
        result.sort((a, b) => a.price - b.price);
        break;
      case 'price-desc':
        result.sort((a, b) => b.price - a.price);
        break;
      case 'rating':
        result.sort((a, b) => b.rating - a.rating);
        break;
      case 'name':
        result.sort((a, b) => a.name.localeCompare(b.name));
        break;
    }
    return result;
  }, [categoryProducts, selectedColors, priceRange, sort]);

  const toggleColor = (color: string) => {
    setSelectedColors((p) =>
      p.includes(color) ? p.filter((c) => c !== color) : [...p, color]
    );
  };

  const clearFilters = () => {
    setSelectedColors([]);
    setPriceRange([0, 100]);
    setSort('relevance');
  };

  if (!category) {
    return (
      <div className="mx-auto max-w-7xl px-4 py-20 text-center">
        <h1 className="text-2xl font-bold mb-2">Categoria não encontrada</h1>
        <button
          onClick={() => navigate({ type: 'home' })}
          className="text-primary hover:underline"
        >
          Voltar ao início
        </button>
      </div>
    );
  }

  const sortLabels: Record<SortOption, string> = {
    relevance: 'Mais relevantes',
    'price-asc': 'Menor preço',
    'price-desc': 'Maior preço',
    rating: 'Melhor avaliados',
    name: 'A — Z',
  };

  const filterProps: FilterProps = {
    availableColors,
    selectedColors,
    toggleColor,
    priceRange,
    setPriceRange,
    clearFilters,
  };

  return (
    <div className="mx-auto max-w-7xl px-4 py-6">
      <nav className="flex items-center gap-1.5 text-xs text-muted-foreground mb-4">
        <button onClick={() => navigate({ type: 'home' })} className="hover:text-primary">
          Início
        </button>
        <span>/</span>
        <span className="text-foreground font-medium">{category.name}</span>
      </nav>

      <div className="mb-6">
        <h1
          className="text-3xl md:text-4xl font-bold mb-2"
          style={{ fontFamily: 'var(--font-serif)' }}
        >
          {category.name}
        </h1>
        <p className="text-muted-foreground">{category.description}</p>
      </div>

      <div className="md:hidden mb-4 -mx-4 px-4 overflow-x-auto hide-scrollbar">
        <div className="flex gap-2 w-max">
          {categories
            .filter((c) => c.slug !== 'promocoes')
            .map((c) => (
              <button
                key={c.slug}
                onClick={() => navigate({ type: 'category', slug: c.slug })}
                className={cn(
                  'px-3 py-1.5 text-xs rounded-full border whitespace-nowrap',
                  c.slug === slug
                    ? 'bg-primary text-primary-foreground border-primary'
                    : 'bg-card border-border'
                )}
              >
                {c.name}
              </button>
            ))}
        </div>
      </div>

      <div className="flex gap-6">
        <aside className="hidden md:block w-64 flex-shrink-0">
          <div className="sticky top-44 space-y-6">
            <div className="flex items-center justify-between">
              <h3 className="font-semibold">Filtros</h3>
              <button
                onClick={clearFilters}
                className="text-xs text-muted-foreground hover:text-primary"
              >
                Limpar
              </button>
            </div>
            <FilterContent {...filterProps} />
          </div>
        </aside>

        <div className="flex-1 min-w-0">
          <div className="flex items-center justify-between mb-4 pb-3 border-b border-border">
            <p className="text-sm text-muted-foreground">
              {filtered.length}{' '}
              {filtered.length === 1 ? 'produto' : 'produtos'}
            </p>
            <div className="flex items-center gap-2">
              <Sheet open={showFilters} onOpenChange={setShowFilters}>
                <SheetTrigger asChild>
                  <button className="md:hidden flex items-center gap-2 px-3 py-2 text-sm border border-border rounded-lg">
                    <SlidersHorizontal className="h-4 w-4" />
                    Filtros
                    {(selectedColors.length > 0 || priceRange[1] < 100) && (
                      <span className="h-2 w-2 rounded-full bg-accent" />
                    )}
                  </button>
                </SheetTrigger>
                <SheetContent side="left" className="w-[85vw] max-w-sm">
                  <SheetHeader>
                    <SheetTitle>Filtros</SheetTitle>
                  </SheetHeader>
                  <div className="p-4">
                    <FilterContent {...filterProps} />
                  </div>
                </SheetContent>
              </Sheet>

              <div className="relative">
                <select
                  value={sort}
                  onChange={(e) => setSort(e.target.value as SortOption)}
                  className="appearance-none pl-3 pr-9 py-2 text-sm border border-border rounded-lg bg-card cursor-pointer hover:border-primary/50 transition focus:outline-none focus:ring-2 focus:ring-primary/30"
                >
                  {Object.entries(sortLabels).map(([v, l]) => (
                    <option key={v} value={v}>
                      {l}
                    </option>
                  ))}
                </select>
                <ChevronDown className="absolute right-2.5 top-1/2 -translate-y-1/2 h-4 w-4 text-muted-foreground pointer-events-none" />
              </div>
            </div>
          </div>

          {(selectedColors.length > 0 || priceRange[1] < 100) && (
            <div className="flex flex-wrap gap-2 mb-4">
              {selectedColors.map((c) => (
                <button
                  key={c}
                  onClick={() => toggleColor(c)}
                  className="flex items-center gap-1 px-2.5 py-1 text-xs bg-primary text-primary-foreground rounded-full"
                >
                  {c}
                  <X className="h-3 w-3" />
                </button>
              ))}
              {priceRange[1] < 100 && (
                <button
                  onClick={() => setPriceRange([0, 100])}
                  className="flex items-center gap-1 px-2.5 py-1 text-xs bg-primary text-primary-foreground rounded-full"
                >
                  Até R$ {priceRange[1]}
                  <X className="h-3 w-3" />
                </button>
              )}
            </div>
          )}

          {filtered.length > 0 ? (
            <div className="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3 md:gap-4">
              {filtered.map((p) => (
                <ProductCard key={p.id} product={p} />
              ))}
            </div>
          ) : (
            <div className="py-20 text-center">
              <p className="text-muted-foreground mb-3">
                Nenhum produto encontrado com os filtros selecionados.
              </p>
              <button
                onClick={clearFilters}
                className="px-4 py-2 text-sm border border-border rounded-lg hover:bg-muted transition"
              >
                Limpar filtros
              </button>
            </div>
          )}

          {filtered.length < 8 && (
            <div className="mt-12 pt-8 border-t border-border">
              <h3
                className="text-xl font-bold mb-4"
                style={{ fontFamily: 'var(--font-serif)' }}
              >
                Você também pode gostar
              </h3>
              <div className="grid grid-cols-2 md:grid-cols-4 gap-3">
                {products
                  .filter((p) => p.category !== slug)
                  .slice(0, 4)
                  .map((p) => (
                    <ProductCard key={p.id} product={p} />
                  ))}
              </div>
            </div>
          )}
        </div>
      </div>
    </div>
  );
}
```

---

### 20. `src/components/store/views/product-view.tsx`
*488 linhas*

```tsx
'use client';

import { useState } from 'react';
import {
  Heart,
  ShoppingBag,
  Minus,
  Plus,
  Check,
  Truck,
  ShieldCheck,
  RotateCcw,
  Star,
  ChevronRight,
  MessageCircle,
} from 'lucide-react';
import { useStore } from '@/lib/store';
import {
  getProductBySlug,
  formatPrice,
  calculateInstallment,
  products,
  storeInfo,
} from '@/lib/products';
import { ProductCard } from '../product-card';
import { ProductCarousel } from '../product-carousel';
import { toast } from 'sonner';
import { cn } from '@/lib/utils';

export function ProductView({ slug }: { slug: string }) {
  const product = getProductBySlug(slug);
  const navigate = useStore((s) => s.navigate);
  const addToCart = useStore((s) => s.addToCart);
  const toggleWishlist = useStore((s) => s.toggleWishlist);
  const isWishlisted = useStore((s) =>
    product ? s.isWishlisted(product.id) : false
  );

  const [qty, setQty] = useState(1);
  const [activeTab, setActiveTab] = useState<'desc' | 'specs' | 'reviews'>('desc');

  if (!product) {
    return (
      <div className="mx-auto max-w-7xl px-4 py-20 text-center">
        <h1 className="text-2xl font-bold mb-2">Produto não encontrado</h1>
        <button
          onClick={() => navigate({ type: 'home' })}
          className="text-primary hover:underline"
        >
          Voltar ao início
        </button>
      </div>
    );
  }

  const discount = Math.round(
    ((product.price - product.pixPrice) / product.price) * 100
  );

  const handleAddToCart = () => {
    addToCart(product, qty);
    toast.success(`${qty}x ${product.name} adicionado ao carrinho`);
  };

  const handleBuyNow = () => {
    addToCart(product, qty);
    navigate({ type: 'checkout' });
  };

  const handleWishlist = () => {
    toggleWishlist(product.id);
    toast.success(
      isWishlisted
        ? 'Removido da lista de desejos'
        : 'Adicionado à lista de desejos'
    );
  };

  const related = products
    .filter((p) => p.category === product.category && p.id !== product.id)
    .slice(0, 8);
  const moreProducts = products
    .filter((p) => p.category !== product.category)
    .slice(0, 8);

  const whatsappLink = `https://wa.me/${storeInfo.whatsapp}?text=${encodeURIComponent(
    `Olá! Tenho interesse no produto: ${product.name} (SKU: ${product.id})`
  )}`;

  return (
    <div className="mx-auto max-w-7xl px-4 py-6">
      {/* Breadcrumb */}
      <nav className="flex items-center gap-1.5 text-xs text-muted-foreground mb-4 flex-wrap">
        <button onClick={() => navigate({ type: 'home' })} className="hover:text-primary">
          Início
        </button>
        <ChevronRight className="h-3 w-3" />
        <button
          onClick={() => navigate({ type: 'category', slug: product.category })}
          className="hover:text-primary capitalize"
        >
          {product.category.replace(/-/g, ' ')}
        </button>
        <ChevronRight className="h-3 w-3" />
        <span className="text-foreground font-medium line-clamp-1">
          {product.name}
        </span>
      </nav>

      <div className="grid md:grid-cols-2 gap-6 lg:gap-10 mb-12">
        {/* Image */}
        <div className="md:sticky md:top-44 md:self-start">
          <div className="relative aspect-square rounded-2xl overflow-hidden bg-muted border border-border">
            { }
            <img
              src={product.image}
              alt={product.name}
              className="h-full w-full object-cover"
            />
            <div className="absolute top-3 left-3 flex flex-col gap-1">
              {product.isNew && (
                <span className="px-2.5 py-1 text-[11px] uppercase font-bold tracking-wider bg-primary text-primary-foreground rounded">
                  Novo
                </span>
              )}
              {product.isSale && (
                <span className="px-2.5 py-1 text-[11px] uppercase font-bold tracking-wider bg-accent text-accent-foreground rounded">
                  Oferta
                </span>
              )}
            </div>
            <button
              onClick={handleWishlist}
              className={cn(
                'absolute top-3 right-3 h-11 w-11 rounded-full bg-card/90 backdrop-blur border border-border flex items-center justify-center hover:scale-110 transition',
                isWishlisted && 'bg-accent text-accent-foreground border-accent'
              )}
              aria-label="Adicionar à lista de desejos"
            >
              <Heart className={cn('h-5 w-5', isWishlisted && 'fill-current')} />
            </button>
          </div>

          {/* Trust mini badges */}
          <div className="hidden md:grid grid-cols-3 gap-2 mt-3 text-xs text-muted-foreground">
            <div className="flex flex-col items-center text-center gap-1 p-2 bg-card border border-border rounded-lg">
              <Truck className="h-4 w-4 text-primary" />
              <span>Envio Brasil</span>
            </div>
            <div className="flex flex-col items-center text-center gap-1 p-2 bg-card border border-border rounded-lg">
              <RotateCcw className="h-4 w-4 text-primary" />
              <span>7 dias troca</span>
            </div>
            <div className="flex flex-col items-center text-center gap-1 p-2 bg-card border border-border rounded-lg">
              <ShieldCheck className="h-4 w-4 text-primary" />
              <span>Compra segura</span>
            </div>
          </div>
        </div>

        {/* Info */}
        <div>
          {product.color && (
            <span className="text-xs uppercase tracking-wider text-muted-foreground mb-1 block">
              Cor: {product.color}
            </span>
          )}
          <h1
            className="text-2xl md:text-3xl font-bold mb-2 leading-tight"
            style={{ fontFamily: 'var(--font-serif)' }}
          >
            {product.name}
          </h1>

          {/* Rating */}
          <div className="flex items-center gap-2 mb-4">
            <div className="flex items-center">
              {[1, 2, 3, 4, 5].map((i) => (
                <Star
                  key={i}
                  className={cn(
                    'h-4 w-4',
                    i <= Math.round(product.rating)
                      ? 'fill-accent text-accent'
                      : 'text-border'
                  )}
                />
              ))}
            </div>
            <span className="text-sm">
              {product.rating.toFixed(1)} • {product.reviews} avaliações
            </span>
          </div>

          {/* Price */}
          <div className="bg-card border border-border rounded-xl p-4 mb-4">
            <div className="flex items-baseline gap-3 flex-wrap">
              <span className="text-3xl font-bold text-foreground">
                {formatPrice(product.price)}
              </span>
              {discount > 0 && (
                <span className="text-sm bg-accent/15 text-accent font-medium px-2 py-0.5 rounded">
                  -{discount}% no Pix
                </span>
              )}
            </div>
            <p className="text-sm text-muted-foreground mt-1">
              ou{' '}
              <strong className="text-foreground">
                {formatPrice(product.pixPrice)}
              </strong>{' '}
              no Pix •{' '}
              <strong className="text-foreground">12x</strong> de{' '}
              {calculateInstallment(product.price)} sem juros
            </p>
          </div>

          {/* Short description */}
          <p className="text-sm text-muted-foreground mb-4 leading-relaxed line-clamp-3">
            {product.description}
          </p>

          {/* In stock */}
          <div className="flex items-center gap-2 text-sm text-primary mb-4">
            <Check className="h-4 w-4" />
            <span className="font-medium">Em estoque</span>
            <span className="text-muted-foreground">
              • Pronto para envio em 1-2 dias úteis
            </span>
          </div>

          {/* Quantity + actions */}
          <div className="flex items-center gap-2 mb-3">
            <div className="flex items-center gap-1 border border-border rounded-lg bg-card">
              <button
                onClick={() => setQty(Math.max(1, qty - 1))}
                className="h-12 w-12 flex items-center justify-center hover:bg-muted rounded-l-lg"
                aria-label="Diminuir"
              >
                <Minus className="h-4 w-4" />
              </button>
              <span className="w-12 text-center font-semibold">{qty}</span>
              <button
                onClick={() => setQty(qty + 1)}
                className="h-12 w-12 flex items-center justify-center hover:bg-muted rounded-r-lg"
                aria-label="Aumentar"
              >
                <Plus className="h-4 w-4" />
              </button>
            </div>
            <button
              onClick={handleAddToCart}
              className="flex-1 h-12 border-2 border-primary text-primary rounded-lg font-semibold hover:bg-primary/10 transition flex items-center justify-center gap-2"
            >
              <ShoppingBag className="h-5 w-5" />
              Adicionar
            </button>
          </div>
          <button
            onClick={handleBuyNow}
            className="w-full h-12 bg-primary text-primary-foreground rounded-lg font-semibold hover:bg-primary/90 transition mb-3"
          >
            Comprar agora — {formatPrice(product.price * qty)}
          </button>

          <a
            href={whatsappLink}
            target="_blank"
            rel="noopener noreferrer"
            className="w-full h-11 border border-border rounded-lg font-medium hover:bg-muted transition flex items-center justify-center gap-2 text-sm"
          >
            <MessageCircle className="h-4 w-4 text-[#25D366]" />
            Tirar dúvidas no WhatsApp
          </a>

          {/* Payment methods */}
          <div className="mt-5 p-4 bg-muted/40 rounded-lg">
            <p className="text-xs uppercase tracking-wider text-muted-foreground mb-2">
              Formas de pagamento
            </p>
            <div className="flex flex-wrap gap-2">
              <span className="px-3 py-1.5 text-xs font-bold bg-card border border-border rounded-md">
                PIX <span className="text-accent">-5%</span>
              </span>
              <span className="px-3 py-1.5 text-xs font-bold bg-card border border-border rounded-md">
                Cartão 12x sem juros
              </span>
              <span className="px-3 py-1.5 text-xs font-bold bg-card border border-border rounded-md flex items-center gap-1">
                <span className="h-2 w-2 rounded-full bg-accent" />
                Mercado Pago
              </span>
            </div>
          </div>
        </div>
      </div>

      {/* Tabs */}
      <div className="border-t border-border pt-8 mb-12">
        <div className="flex gap-1 border-b border-border mb-6">
          {[
            { id: 'desc', label: 'Descrição completa' },
            { id: 'specs', label: 'Especificações' },
            { id: 'reviews', label: `Avaliações (${product.reviews})` },
          ].map((t) => (
            <button
              key={t.id}
              onClick={() => setActiveTab(t.id as typeof activeTab)}
              className={cn(
                'px-4 py-3 text-sm font-medium border-b-2 -mb-px transition',
                activeTab === t.id
                  ? 'border-primary text-primary'
                  : 'border-transparent text-muted-foreground hover:text-foreground'
              )}
            >
              {t.label}
            </button>
          ))}
        </div>

        <div className="max-w-3xl">
          {activeTab === 'desc' && (
            <div className="prose prose-sm max-w-none">
              <p className="text-muted-foreground leading-relaxed">
                {product.description}
              </p>
              <h4 className="font-semibold mt-6 mb-2">Indicações de uso</h4>
              <ul className="space-y-1.5 text-sm text-muted-foreground">
                <li className="flex items-start gap-2">
                  <Check className="h-4 w-4 text-primary mt-0.5 flex-shrink-0" />
                  Projetos criativos e artesanato
                </li>
                <li className="flex items-start gap-2">
                  <Check className="h-4 w-4 text-primary mt-0.5 flex-shrink-0" />
                  Convites, cartões e materiais gráficos
                </li>
                <li className="flex items-start gap-2">
                  <Check className="h-4 w-4 text-primary mt-0.5 flex-shrink-0" />
                  Scrapbooking e encadernação criativa
                </li>
                <li className="flex items-start gap-2">
                  <Check className="h-4 w-4 text-primary mt-0.5 flex-shrink-0" />
                  Impressões domésticas e profissionais
                </li>
              </ul>
            </div>
          )}

          {activeTab === 'specs' && (
            <table className="w-full text-sm">
              <tbody>
                {[
                  ['SKU', product.id],
                  ['Categoria', product.category.replace(/-/g, ' ')],
                  ...(product.color ? [['Cor', product.color]] : []),
                  ['Formato', 'A4 (21 × 29,7 cm)'],
                  ['Disponibilidade', product.inStock ? 'Em estoque' : 'Esgotado'],
                  ['Avaliação média', `${product.rating.toFixed(1)} / 5`],
                  ['Total de avaliações', String(product.reviews)],
                ].map(([k, v]) => (
                  <tr key={k} className="border-b border-border last:border-0">
                    <td className="py-2.5 font-medium w-1/3 capitalize">{k}</td>
                    <td className="py-2.5 text-muted-foreground">{v}</td>
                  </tr>
                ))}
              </tbody>
            </table>
          )}

          {activeTab === 'reviews' && (
            <div className="space-y-4">
              <div className="flex items-center gap-6 pb-4 border-b border-border">
                <div className="text-center">
                  <p className="text-4xl font-bold">{product.rating.toFixed(1)}</p>
                  <div className="flex items-center justify-center my-1">
                    {[1, 2, 3, 4, 5].map((i) => (
                      <Star
                        key={i}
                        className={cn(
                          'h-4 w-4',
                          i <= Math.round(product.rating)
                            ? 'fill-accent text-accent'
                            : 'text-border'
                        )}
                      />
                    ))}
                  </div>
                  <p className="text-xs text-muted-foreground">
                    {product.reviews} avaliações
                  </p>
                </div>
                <div className="flex-1 space-y-1">
                  {[5, 4, 3, 2, 1].map((star) => {
                    const pct =
                      star === 5 ? 65 : star === 4 ? 25 : star === 3 ? 7 : star === 2 ? 2 : 1;
                    return (
                      <div key={star} className="flex items-center gap-2 text-xs">
                        <span className="w-3 text-muted-foreground">{star}</span>
                        <Star className="h-3 w-3 fill-accent text-accent" />
                        <div className="flex-1 h-2 bg-muted rounded-full overflow-hidden">
                          <div
                            className="h-full bg-accent rounded-full"
                            style={{ width: `${pct}%` }}
                          />
                        </div>
                        <span className="w-8 text-right text-muted-foreground">{pct}%</span>
                      </div>
                    );
                  })}
                </div>
              </div>

              {/* Sample reviews */}
              {[
                {
                  name: 'Mariana S.',
                  date: 'Há 2 semanas',
                  rating: 5,
                  comment:
                    'Papel lindo, cores fiéis à foto. Chegou rápido e bem embalado. Recomendo!',
                },
                {
                  name: 'Carlos O.',
                  date: 'Há 1 mês',
                  rating: 5,
                  comment:
                    'Comprei para fazer convites de casamento. Qualidade excelente, sem deformações na impressão.',
                },
                {
                  name: 'Patrícia L.',
                  date: 'Há 1 mês',
                  rating: 4,
                  comment:
                    'Boa gramatura, mas a cor é um pouco diferente do que aparecia na tela. Ainda assim gostei do resultado final.',
                },
              ].map((r, i) => (
                <div key={i} className="pb-4 border-b border-border last:border-0">
                  <div className="flex items-center gap-3 mb-1">
                    <div className="h-9 w-9 rounded-full bg-secondary text-secondary-foreground flex items-center justify-center text-sm font-bold">
                      {r.name[0]}
                    </div>
                    <div>
                      <p className="text-sm font-medium">{r.name}</p>
                      <div className="flex items-center gap-2">
                        <div className="flex">
                          {[1, 2, 3, 4, 5].map((s) => (
                            <Star
                              key={s}
                              className={cn(
                                'h-3 w-3',
                                s <= r.rating ? 'fill-accent text-accent' : 'text-border'
                              )}
                            />
                          ))}
                        </div>
                        <span className="text-xs text-muted-foreground">{r.date}</span>
                      </div>
                    </div>
                  </div>
                  <p className="text-sm text-muted-foreground leading-relaxed pl-12">
                    {r.comment}
                  </p>
                </div>
              ))}
            </div>
          )}
        </div>
      </div>

      {/* Related products */}
      {related.length > 0 && (
        <ProductCarousel
          title="Produtos relacionados"
          subtitle="Outros itens da mesma categoria"
          products={related}
        />
      )}

      {moreProducts.length > 0 && (
        <ProductCarousel
          title="Você também pode gostar"
          subtitle="Seleção de produtos de outras categorias"
          products={moreProducts}
        />
      )}
    </div>
  );
}
```

---

### 21. `src/components/store/views/about-view.tsx`
*268 linhas*

```tsx
'use client';

import { Heart, Truck, ShieldCheck, Users, Sparkles, MapPin, Clock, Award, ArrowRight } from 'lucide-react';
import { useStore } from '@/lib/store';
import { storeInfo, products } from '@/lib/products';
import { FloatingStationeryIcon } from '../stationery-icons';

export function AboutView() {
  const navigate = useStore((s) => s.navigate);

  return (
    <div>
      {/* Hero */}
      <section className="relative bg-gradient-to-br from-[#0C4A6E] via-[#0284C7] to-[#38BDF8] text-white">
        <div className="absolute inset-0 opacity-15">
          <svg width="100%" height="100%" xmlns="http://www.w3.org/2000/svg">
            <defs>
              <pattern id="about-pattern" x="0" y="0" width="50" height="50" patternUnits="userSpaceOnUse">
                <circle cx="25" cy="25" r="1" fill="white" />
              </pattern>
            </defs>
            <rect width="100%" height="100%" fill="url(#about-pattern)" />
          </svg>
        </div>

        {/* Floating stationery icons */}
        <FloatingStationeryIcon name="scissors" size={72} className="text-white top-12 left-[8%] opacity-30" />
        <FloatingStationeryIcon name="pencil" size={56} className="text-white bottom-16 left-[20%] opacity-25" />
        <FloatingStationeryIcon name="paper" size={64} className="text-white top-20 right-[10%] opacity-30" />
        <FloatingStationeryIcon name="clip" size={56} className="text-white bottom-20 right-[20%] opacity-25" />
        <FloatingStationeryIcon name="paint" size={80} className="text-white top-1/2 right-[5%] opacity-20" />
        <div className="relative mx-auto max-w-4xl px-4 py-16 md:py-24 text-center">
          <span className="inline-block text-xs uppercase tracking-[0.3em] mb-3 opacity-80">
            Nossa história
          </span>
          <h1
            className="text-4xl md:text-5xl font-bold mb-4"
            style={{ fontFamily: 'var(--font-serif)' }}
          >
            Escrisam Papéis
          </h1>
          <p className="text-lg md:text-xl max-w-2xl mx-auto opacity-90 leading-relaxed">
            Mais de 15 anos inspirando projetos criativos, artesanato e
            produções gráficas em Goiás e Brasil afora.
          </p>
        </div>
      </section>

      {/* Story */}
      <section className="py-12 md:py-16">
        <div className="mx-auto max-w-3xl px-4">
          <h2
            className="text-3xl font-bold mb-6 text-center"
            style={{ fontFamily: 'var(--font-serif)' }}
          >
            Do nosso balcão para a sua mesa de trabalho
          </h2>
          <div className="space-y-4 text-muted-foreground leading-relaxed">
            <p>
              A Escrisam Papéis nasceu em Goiânia com um propósito simples:
              tornar acessíveis a criadores, artesãos e profissionais os papéis
              especiais e materiais gráficos de qualidade que normalmente só
              encontramos em grandes centros. Começamos como uma pequena
              papelaria de bairro e, ao longo dos anos, fomos ampliando o
              catálogo para atender desde o cliente que precisa de 20 folhas de
              Color Plus até a gráfica que demanda resmas de offset.
            </p>
            <p>
              Hoje trabalhamos com marcas consolidadas como Color Plus, 3M,
              Kora, Report e fabricantes nacionais de papel kraft, laminado,
              perolado e vegetal. Nosso diferencial está no atendimento
              próximo: conhecemos cada linha que vendemos, indicamos gramaturas
              e acabamentos de acordo com o projeto, e buscamos sob demanda
              qualquer item que não esteja em estoque.
            </p>
            <p>
              Mais recentemente, expandimos nossas operações para o e-commerce,
              atendendo clientes em todo o Brasil. Mantemos o mesmo cuidado da
              loja física: embalagem protegida, despacho rápido em 1-2 dias
              úteis e suporte via WhatsApp para qualquer dúvida sobre produtos,
              tamanhos ou compatibilidade.
            </p>
          </div>
        </div>
      </section>

      {/* Values */}
      <section className="py-12 md:py-16 bg-muted/30">
        <div className="mx-auto max-w-7xl px-4">
          <h2
            className="text-3xl font-bold text-center mb-10"
            style={{ fontFamily: 'var(--font-serif)' }}
          >
            O que nos move
          </h2>
          <div className="grid sm:grid-cols-2 md:grid-cols-4 gap-4">
            {[
              {
                icon: Heart,
                title: 'Atendimento humano',
                desc: 'Cada cliente conversa com gente de verdade, sem robôs. Indicamos o produto certo para cada projeto.',
              },
              {
                icon: Award,
                title: 'Qualidade curada',
                desc: 'Só trabalhamos com marcas testadas. Se está no catálogo, é porque passou pela nossa mesa.',
              },
              {
                icon: Truck,
                title: 'Envio confiável',
                desc: 'Despachamos em 1-2 dias úteis com rastreamento e embalagem protegida para todo o Brasil.',
              },
              {
                icon: Sparkles,
                title: 'Curadoria criativa',
                desc: 'Renovamos o catálogo toda semana com papéis e acessórios que acompanham as tendências.',
              },
            ].map((v, i) => (
              <div
                key={i}
                className="p-6 bg-card border border-border rounded-2xl text-center"
              >
                <div className="h-14 w-14 rounded-full bg-secondary/30 flex items-center justify-center mx-auto mb-4">
                  <v.icon className="h-6 w-6 text-primary" />
                </div>
                <h3 className="font-semibold mb-2">{v.title}</h3>
                <p className="text-sm text-muted-foreground leading-relaxed">
                  {v.desc}
                </p>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Stats */}
      <section className="py-12 md:py-16">
        <div className="mx-auto max-w-4xl px-4">
          <div className="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            {[
              { value: '15+', label: 'Anos de experiência' },
              { value: '10k+', label: 'Pedidos enviados' },
              { value: '500+', label: 'Produtos no catálogo' },
              { value: '4.8', label: 'Avaliação média' },
            ].map((s, i) => (
              <div key={i}>
                <p
                  className="text-4xl md:text-5xl font-bold text-primary mb-1"
                  style={{ fontFamily: 'var(--font-serif)' }}
                >
                  {s.value}
                </p>
                <p className="text-xs uppercase tracking-wider text-muted-foreground">
                  {s.label}
                </p>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Store info */}
      <section className="py-12 md:py-16 bg-muted/30">
        <div className="mx-auto max-w-7xl px-4 grid md:grid-cols-2 gap-8 items-center">
          <div>
            <h2
              className="text-3xl font-bold mb-4"
              style={{ fontFamily: 'var(--font-serif)' }}
            >
              Visite nossa loja física
            </h2>
            <p className="text-muted-foreground mb-6 leading-relaxed">
              Estamos localizados no Setor Leste Universitário em Goiânia. Venha
              conhecer o catálogo completo, sentir a textura dos papéis e bater
              papo sobre seu próximo projeto. Atendemos de segunda a sexta, das
              8h às 18h, e sábado das 8h às 12h.
            </p>
            <ul className="space-y-3">
              <li className="flex items-start gap-3">
                <MapPin className="h-5 w-5 text-primary flex-shrink-0 mt-0.5" />
                <div>
                  <p className="font-medium">Endereço</p>
                  <p className="text-sm text-muted-foreground">
                    {storeInfo.address}
                  </p>
                </div>
              </li>
              <li className="flex items-start gap-3">
                <Clock className="h-5 w-5 text-primary flex-shrink-0 mt-0.5" />
                <div>
                  <p className="font-medium">Horário</p>
                  <p className="text-sm text-muted-foreground">
                    Seg-Sex: 8h às 18h
                    <br />
                    Sábado: 8h às 12h
                  </p>
                </div>
              </li>
              <li className="flex items-start gap-3">
                <Users className="h-5 w-5 text-primary flex-shrink-0 mt-0.5" />
                <div>
                  <p className="font-medium">Contato</p>
                  <p className="text-sm text-muted-foreground">
                    {storeInfo.phone} • {storeInfo.email}
                  </p>
                </div>
              </li>
            </ul>
            <button
              onClick={() => navigate({ type: 'contact' })}
              className="mt-6 px-5 py-2.5 bg-primary text-primary-foreground rounded-lg font-medium hover:bg-primary/90 transition inline-flex items-center gap-2"
            >
              Falar com a equipe
              <ArrowRight className="h-4 w-4" />
            </button>
          </div>
          <div className="grid grid-cols-2 gap-3">
            {products.slice(0, 4).map((p) => (
              <div
                key={p.id}
                className="rounded-2xl overflow-hidden bg-card border border-border"
              >
                { }
                <img
                  src={p.image}
                  alt={p.name}
                  className="aspect-square w-full object-cover"
                />
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* CTA */}
      <section className="py-12 md:py-16">
        <div className="mx-auto max-w-3xl px-4 text-center">
          <ShieldCheck className="h-12 w-12 text-primary mx-auto mb-4" />
          <h2
            className="text-3xl font-bold mb-3"
            style={{ fontFamily: 'var(--font-serif)' }}
          >
            Pronto para criar?
          </h2>
          <p className="text-muted-foreground mb-6">
            Explore nosso catálogo completo e encontre o papel perfeito para o
            seu próximo projeto.
          </p>
          <div className="flex flex-wrap justify-center gap-3">
            <button
              onClick={() => navigate({ type: 'category', slug: 'papel-colorido' })}
              className="px-6 py-3 bg-primary text-primary-foreground rounded-lg font-medium hover:bg-primary/90 transition"
            >
              Ver papéis coloridos
            </button>
            <button
              onClick={() => navigate({ type: 'category', slug: 'promocoes' })}
              className="px-6 py-3 border border-border rounded-lg font-medium hover:bg-muted transition"
            >
              Aproveitar ofertas
            </button>
          </div>
        </div>
      </section>
    </div>
  );
}
```

---

### 22. `src/components/store/views/contact-view.tsx`
*300 linhas*

```tsx
'use client';

import { useState } from 'react';
import { Mail, Phone, MapPin, Clock, MessageCircle, Send, Instagram, Facebook } from 'lucide-react';
import { useStore } from '@/lib/store';
import { storeInfo } from '@/lib/products';
import { toast } from 'sonner';
import { FloatingStationeryIcon } from '../stationery-icons';

export function ContactView() {
  const navigate = useStore((s) => s.navigate);
  const [form, setForm] = useState({
    name: '',
    email: '',
    subject: '',
    message: '',
  });

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    if (!form.name || !form.email || !form.message) {
      toast.error('Preencha todos os campos obrigatórios');
      return;
    }
    // Simulate submit
    toast.success('Mensagem enviada! Responderemos em até 24h.');
    setForm({ name: '', email: '', subject: '', message: '' });
  };

  const whatsappLink = `https://wa.me/${storeInfo.whatsapp}?text=${encodeURIComponent(
    'Olá! Vim pelo site da Escrisam Papéis.'
  )}`;

  return (
    <div>
      {/* Hero */}
      <section className="relative bg-gradient-to-br from-[#0C4A6E] via-[#0284C7] to-[#38BDF8] text-white overflow-hidden">
        {/* Floating stationery icons */}
        <FloatingStationeryIcon name="envelope" size={72} className="text-white top-10 left-[8%] opacity-30" />
        <FloatingStationeryIcon name="pen" size={56} className="text-white bottom-12 left-[22%] opacity-25" />
        <FloatingStationeryIcon name="paper" size={64} className="text-white top-16 right-[12%] opacity-30" />
        <FloatingStationeryIcon name="notebook" size={56} className="text-white bottom-16 right-[22%] opacity-25" />
        <div className="mx-auto max-w-4xl px-4 py-12 md:py-16 text-center relative">
          <span className="inline-block text-xs uppercase tracking-[0.3em] mb-3 opacity-80">
            Estamos aqui para ajudar
          </span>
          <h1
            className="text-3xl md:text-5xl font-bold mb-3"
            style={{ fontFamily: 'var(--font-serif)' }}
          >
            Fale com a Escrisam
          </h1>
          <p className="text-lg opacity-90 max-w-2xl mx-auto">
            Dúvidas sobre produtos, atendimento personalizado para projetos ou
            suporte pós-venda — nossa equipe responde rápido.
          </p>
        </div>
      </section>

      <div className="mx-auto max-w-7xl px-4 py-12 grid md:grid-cols-3 gap-6">
        {/* Contact methods */}
        <div className="md:col-span-1 space-y-3">
          <a
            href={whatsappLink}
            target="_blank"
            rel="noopener noreferrer"
            className="block p-5 bg-card border border-border rounded-xl hover:border-[#25D366] hover:shadow-md transition"
          >
            <div className="flex items-start gap-3">
              <div className="h-11 w-11 rounded-full bg-[#25D366]/15 flex items-center justify-center flex-shrink-0">
                <MessageCircle className="h-5 w-5 text-[#25D366]" />
              </div>
              <div>
                <h3 className="font-semibold mb-0.5">WhatsApp</h3>
                <p className="text-sm text-muted-foreground mb-1">
                  Resposta em minutos
                </p>
                <p className="text-sm font-medium text-primary">
                  {storeInfo.phone}
                </p>
              </div>
            </div>
          </a>

          <a
            href={`mailto:${storeInfo.email}`}
            className="block p-5 bg-card border border-border rounded-xl hover:border-primary hover:shadow-md transition"
          >
            <div className="flex items-start gap-3">
              <div className="h-11 w-11 rounded-full bg-primary/15 flex items-center justify-center flex-shrink-0">
                <Mail className="h-5 w-5 text-primary" />
              </div>
              <div>
                <h3 className="font-semibold mb-0.5">E-mail</h3>
                <p className="text-sm text-muted-foreground mb-1">
                  Resposta em até 24h
                </p>
                <p className="text-sm font-medium text-primary break-all">
                  {storeInfo.email}
                </p>
              </div>
            </div>
          </a>

          <a
            href={`tel:+${storeInfo.whatsapp}`}
            className="block p-5 bg-card border border-border rounded-xl hover:border-primary hover:shadow-md transition"
          >
            <div className="flex items-start gap-3">
              <div className="h-11 w-11 rounded-full bg-accent/15 flex items-center justify-center flex-shrink-0">
                <Phone className="h-5 w-5 text-accent" />
              </div>
              <div>
                <h3 className="font-semibold mb-0.5">Telefone fixo</h3>
                <p className="text-sm text-muted-foreground mb-1">
                  Seg-Sex 8h-18h, Sáb 8h-12h
                </p>
                <p className="text-sm font-medium text-primary">
                  {storeInfo.phone}
                </p>
              </div>
            </div>
          </a>

          <div className="p-5 bg-card border border-border rounded-xl">
            <div className="flex items-start gap-3">
              <div className="h-11 w-11 rounded-full bg-secondary/40 flex items-center justify-center flex-shrink-0">
                <MapPin className="h-5 w-5 text-foreground" />
              </div>
              <div className="flex-1">
                <h3 className="font-semibold mb-0.5">Endereço</h3>
                <p className="text-sm text-muted-foreground">
                  {storeInfo.address}
                </p>
                <a
                  href={`https://maps.google.com/?q=${encodeURIComponent(storeInfo.address)}`}
                  target="_blank"
                  rel="noopener noreferrer"
                  className="text-xs text-primary hover:underline mt-2 inline-block"
                >
                  Ver no Google Maps →
                </a>
              </div>
            </div>
          </div>

          <div className="p-5 bg-card border border-border rounded-xl">
            <div className="flex items-start gap-3">
              <div className="h-11 w-11 rounded-full bg-secondary/40 flex items-center justify-center flex-shrink-0">
                <Clock className="h-5 w-5 text-foreground" />
              </div>
              <div>
                <h3 className="font-semibold mb-0.5">Horário de atendimento</h3>
                <ul className="text-sm text-muted-foreground space-y-0.5 mt-1">
                  <li>Segunda a sexta: 8h às 18h</li>
                  <li>Sábado: 8h às 12h</li>
                  <li>Domingo: fechado</li>
                </ul>
              </div>
            </div>
          </div>

          <div className="flex gap-3">
            <a
              href={storeInfo.social.instagram}
              target="_blank"
              rel="noopener noreferrer"
              className="flex-1 p-4 bg-card border border-border rounded-xl hover:border-primary hover:shadow-md transition flex items-center justify-center gap-2 text-sm font-medium"
            >
              <Instagram className="h-4 w-4 text-primary" />
              Instagram
            </a>
            <a
              href={storeInfo.social.facebook}
              target="_blank"
              rel="noopener noreferrer"
              className="flex-1 p-4 bg-card border border-border rounded-xl hover:border-primary hover:shadow-md transition flex items-center justify-center gap-2 text-sm font-medium"
            >
              <Facebook className="h-4 w-4 text-primary" />
              Facebook
            </a>
          </div>
        </div>

        {/* Form */}
        <div className="md:col-span-2">
          <div className="bg-card border border-border rounded-2xl p-6 md:p-8">
            <h2
              className="text-2xl font-bold mb-2"
              style={{ fontFamily: 'var(--font-serif)' }}
            >
              Envie sua mensagem
            </h2>
            <p className="text-sm text-muted-foreground mb-6">
              Preencha o formulário e responderemos em até 24 horas úteis.
              Campos marcados com * são obrigatórios.
            </p>
            <form onSubmit={handleSubmit} className="space-y-4">
              <div className="grid sm:grid-cols-2 gap-4">
                <div>
                  <label className="text-sm font-medium mb-1.5 block">
                    Nome *
                  </label>
                  <input
                    type="text"
                    value={form.name}
                    onChange={(e) => setForm({ ...form, name: e.target.value })}
                    placeholder="Seu nome completo"
                    className="w-full px-3.5 py-2.5 bg-background border border-border rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-primary/30 focus:border-primary"
                    required
                  />
                </div>
                <div>
                  <label className="text-sm font-medium mb-1.5 block">
                    E-mail *
                  </label>
                  <input
                    type="email"
                    value={form.email}
                    onChange={(e) => setForm({ ...form, email: e.target.value })}
                    placeholder="voce@email.com"
                    className="w-full px-3.5 py-2.5 bg-background border border-border rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-primary/30 focus:border-primary"
                    required
                  />
                </div>
              </div>
              <div>
                <label className="text-sm font-medium mb-1.5 block">
                  Assunto
                </label>
                <select
                  value={form.subject}
                  onChange={(e) => setForm({ ...form, subject: e.target.value })}
                  className="w-full px-3.5 py-2.5 bg-background border border-border rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-primary/30 focus:border-primary"
                >
                  <option value="">Selecione um assunto...</option>
                  <option value="produto">Dúvida sobre produto</option>
                  <option value="pedido">Acompanhamento de pedido</option>
                  <option value="atacado">Compra no atacado</option>
                  <option value="parceria">Parceria / fornecimento</option>
                  <option value="outro">Outro assunto</option>
                </select>
              </div>
              <div>
                <label className="text-sm font-medium mb-1.5 block">
                  Mensagem *
                </label>
                <textarea
                  value={form.message}
                  onChange={(e) => setForm({ ...form, message: e.target.value })}
                  placeholder="Conte-nos como podemos ajudar..."
                  rows={6}
                  className="w-full px-3.5 py-2.5 bg-background border border-border rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-primary/30 focus:border-primary resize-none"
                  required
                />
              </div>
              <div className="flex items-start gap-2 text-xs text-muted-foreground">
                <input type="checkbox" required className="mt-0.5 accent-primary" />
                <span>
                  Aceito o tratamento dos meus dados conforme a Política de
                  Privacidade da Escrisam Papéis (LGPD).
                </span>
              </div>
              <button
                type="submit"
                className="w-full sm:w-auto px-6 py-3 bg-primary text-primary-foreground rounded-lg font-semibold hover:bg-primary/90 transition flex items-center justify-center gap-2"
              >
                <Send className="h-4 w-4" />
                Enviar mensagem
              </button>
            </form>
          </div>

          {/* Quick links */}
          <div className="mt-6 grid sm:grid-cols-2 gap-3">
            <button
              onClick={() => navigate({ type: 'about' })}
              className="p-4 bg-muted/40 border border-border rounded-xl text-left hover:bg-muted transition"
            >
              <h4 className="font-semibold text-sm mb-0.5">Sobre a Escrisam</h4>
              <p className="text-xs text-muted-foreground">
                Conheça nossa história e missão
              </p>
            </button>
            <button
              onClick={() => navigate({ type: 'category', slug: 'promocoes' })}
              className="p-4 bg-muted/40 border border-border rounded-xl text-left hover:bg-muted transition"
            >
              <h4 className="font-semibold text-sm mb-0.5">Ver ofertas</h4>
              <p className="text-xs text-muted-foreground">
                Promoções ativas e descontos
              </p>
            </button>
          </div>
        </div>
      </div>
    </div>
  );
}
```

---

### 23. `src/components/store/views/checkout-view.tsx`
*652 linhas*

```tsx
'use client';

import { useState } from 'react';
import {
  ArrowRight,
  ArrowLeft,
  Check,
  CreditCard,
  QrCode,
  ShieldCheck,
  Truck,
  Lock,
  ShoppingBag,
  Package,
} from 'lucide-react';
import { useStore } from '@/lib/store';
import { formatPrice, storeInfo } from '@/lib/products';
import { cn } from '@/lib/utils';
import { toast } from 'sonner';

type Step = 'info' | 'shipping' | 'payment' | 'confirmation';

export function CheckoutView() {
  const navigate = useStore((s) => s.navigate);
  const cart = useStore((s) => s.cart);
  const total = useStore((s) => s.cartTotal());
  const clearCart = useStore((s) => s.clearCart);

  const [step, setStep] = useState<Step>('info');
  const [payment, setPayment] = useState<'pix' | 'card' | 'mercadopago'>('pix');
  const [form, setForm] = useState({
    name: '',
    email: '',
    phone: '',
    cep: '',
    address: '',
    number: '',
    complement: '',
    district: '',
    city: '',
    state: 'GO',
    shippingMethod: 'pac',
  });

  const subtotal = total;
  const shipping = subtotal > 100 ? 0 : 15.9;
  const pixDiscount = payment === 'pix' ? subtotal * 0.05 : 0;
  const finalTotal = subtotal + shipping - pixDiscount;

  if (cart.length === 0 && step !== 'confirmation') {
    return (
      <div className="mx-auto max-w-2xl px-4 py-20 text-center">
        <div className="h-20 w-20 rounded-full bg-muted flex items-center justify-center mx-auto mb-4">
          <ShoppingBag className="h-10 w-10 text-muted-foreground" />
        </div>
        <h1 className="text-2xl font-bold mb-2">Seu carrinho está vazio</h1>
        <p className="text-muted-foreground mb-6">
          Adicione produtos antes de finalizar a compra.
        </p>
        <button
          onClick={() => navigate({ type: 'home' })}
          className="px-5 py-2.5 bg-primary text-primary-foreground rounded-lg font-medium hover:bg-primary/90 transition inline-flex items-center gap-2"
        >
          Voltar para a loja
          <ArrowRight className="h-4 w-4" />
        </button>
      </div>
    );
  }

  const steps: { id: Step; label: string }[] = [
    { id: 'info', label: 'Seus dados' },
    { id: 'shipping', label: 'Entrega' },
    { id: 'payment', label: 'Pagamento' },
    { id: 'confirmation', label: 'Confirmação' },
  ];

  const currentStepIdx = steps.findIndex((s) => s.id === step);

  const handleNext = () => {
    if (step === 'info') {
      if (!form.name || !form.email || !form.phone) {
        toast.error('Preencha seus dados de contato');
        return;
      }
      setStep('shipping');
    } else if (step === 'shipping') {
      if (!form.cep || !form.address || !form.city) {
        toast.error('Preencha o endereço de entrega');
        return;
      }
      setStep('payment');
    } else if (step === 'payment') {
      setStep('confirmation');
      setTimeout(() => clearCart(), 500);
    }
    window.scrollTo({ top: 0, behavior: 'smooth' });
  };

  const handleBack = () => {
    if (step === 'shipping') setStep('info');
    else if (step === 'payment') setStep('shipping');
    window.scrollTo({ top: 0, behavior: 'smooth' });
  };

  if (step === 'confirmation') {
    return (
      <div className="mx-auto max-w-2xl px-4 py-12 text-center">
        <div className="h-20 w-20 rounded-full bg-primary/15 flex items-center justify-center mx-auto mb-4">
          <Check className="h-10 w-10 text-primary" />
        </div>
        <h1
          className="text-3xl font-bold mb-2"
          style={{ fontFamily: 'var(--font-serif)' }}
        >
          Pedido confirmado!
        </h1>
        <p className="text-muted-foreground mb-2">
          Enviamos os detalhes para <strong>{form.email || 'seu e-mail'}</strong>.
        </p>
        <p className="text-sm text-muted-foreground mb-6">
          Número do pedido: <strong className="text-foreground">#ESC{Math.floor(Math.random() * 90000 + 10000)}</strong>
        </p>

        <div className="bg-card border border-border rounded-xl p-5 mb-6 text-left">
          <div className="flex items-center gap-3 mb-4 pb-4 border-b border-border">
            <Package className="h-6 w-6 text-primary" />
            <div>
              <p className="font-semibold">O que acontece agora?</p>
              <p className="text-sm text-muted-foreground">
                Acompanhe seu pedido pelo e-mail
              </p>
            </div>
          </div>
          <ol className="space-y-3 text-sm">
            <li className="flex gap-3">
              <span className="h-6 w-6 rounded-full bg-primary text-primary-foreground text-xs font-bold flex items-center justify-center flex-shrink-0">
                1
              </span>
              <span>
                <strong>Confirmação do pagamento</strong> — Em até 1 hora você
                receberá a confirmação no e-mail.
              </span>
            </li>
            <li className="flex gap-3">
              <span className="h-6 w-6 rounded-full bg-primary text-primary-foreground text-xs font-bold flex items-center justify-center flex-shrink-0">
                2
              </span>
              <span>
                <strong>Separação do pedido</strong> — Em 1-2 dias úteis
                embalamos e despachamos seus papéis.
              </span>
            </li>
            <li className="flex gap-3">
              <span className="h-6 w-6 rounded-full bg-primary text-primary-foreground text-xs font-bold flex items-center justify-center flex-shrink-0">
                3
              </span>
              <span>
                <strong>Envio com rastreamento</strong> — Você recebe o código
                de rastreio por e-mail e WhatsApp.
              </span>
            </li>
          </ol>
        </div>

        <button
          onClick={() => navigate({ type: 'home' })}
          className="px-6 py-3 bg-primary text-primary-foreground rounded-lg font-medium hover:bg-primary/90 transition"
        >
          Voltar para a loja
        </button>
      </div>
    );
  }

  return (
    <div className="mx-auto max-w-6xl px-4 py-6">
      <h1
        className="text-3xl font-bold mb-6"
        style={{ fontFamily: 'var(--font-serif)' }}
      >
        Finalizar compra
      </h1>

      {/* Steps */}
      <div className="flex items-center mb-8 overflow-x-auto hide-scrollbar">
        {steps.map((s, i) => (
          <div key={s.id} className="flex items-center flex-shrink-0">
            <div className="flex items-center gap-2">
              <div
                className={cn(
                  'h-8 w-8 rounded-full flex items-center justify-center text-xs font-bold border-2 transition',
                  i < currentStepIdx
                    ? 'bg-primary border-primary text-primary-foreground'
                    : i === currentStepIdx
                    ? 'border-primary text-primary'
                    : 'border-border text-muted-foreground'
                )}
              >
                {i < currentStepIdx ? <Check className="h-4 w-4" /> : i + 1}
              </div>
              <span
                className={cn(
                  'text-sm font-medium whitespace-nowrap',
                  i === currentStepIdx ? 'text-foreground' : 'text-muted-foreground'
                )}
              >
                {s.label}
              </span>
            </div>
            {i < steps.length - 1 && (
              <div
                className={cn(
                  'w-8 md:w-16 h-px mx-2 md:mx-3',
                  i < currentStepIdx ? 'bg-primary' : 'bg-border'
                )}
              />
            )}
          </div>
        ))}
      </div>

      <div className="grid lg:grid-cols-3 gap-6">
        {/* Main */}
        <div className="lg:col-span-2">
          {step === 'info' && (
            <div className="bg-card border border-border rounded-xl p-5 md:p-6">
              <h2 className="text-xl font-bold mb-4">Seus dados</h2>
              <div className="grid sm:grid-cols-2 gap-4">
                <div className="sm:col-span-2">
                  <label className="text-sm font-medium mb-1.5 block">
                    Nome completo *
                  </label>
                  <input
                    type="text"
                    value={form.name}
                    onChange={(e) => setForm({ ...form, name: e.target.value })}
                    placeholder="Como no documento"
                    className="w-full px-3.5 py-2.5 bg-background border border-border rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-primary/30 focus:border-primary"
                  />
                </div>
                <div>
                  <label className="text-sm font-medium mb-1.5 block">
                    E-mail *
                  </label>
                  <input
                    type="email"
                    value={form.email}
                    onChange={(e) => setForm({ ...form, email: e.target.value })}
                    placeholder="voce@email.com"
                    className="w-full px-3.5 py-2.5 bg-background border border-border rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-primary/30 focus:border-primary"
                  />
                </div>
                <div>
                  <label className="text-sm font-medium mb-1.5 block">
                    Telefone *
                  </label>
                  <input
                    type="tel"
                    value={form.phone}
                    onChange={(e) => setForm({ ...form, phone: e.target.value })}
                    placeholder="(62) 99999-9999"
                    className="w-full px-3.5 py-2.5 bg-background border border-border rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-primary/30 focus:border-primary"
                  />
                </div>
              </div>
            </div>
          )}

          {step === 'shipping' && (
            <div className="bg-card border border-border rounded-xl p-5 md:p-6">
              <h2 className="text-xl font-bold mb-4">Endereço de entrega</h2>
              <div className="grid sm:grid-cols-2 gap-4">
                <div>
                  <label className="text-sm font-medium mb-1.5 block">CEP *</label>
                  <input
                    type="text"
                    value={form.cep}
                    onChange={(e) => setForm({ ...form, cep: e.target.value })}
                    placeholder="00000-000"
                    className="w-full px-3.5 py-2.5 bg-background border border-border rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-primary/30 focus:border-primary"
                  />
                </div>
                <div className="sm:col-span-2">
                  <label className="text-sm font-medium mb-1.5 block">
                    Endereço *
                  </label>
                  <input
                    type="text"
                    value={form.address}
                    onChange={(e) => setForm({ ...form, address: e.target.value })}
                    placeholder="Rua, avenida..."
                    className="w-full px-3.5 py-2.5 bg-background border border-border rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-primary/30 focus:border-primary"
                  />
                </div>
                <div>
                  <label className="text-sm font-medium mb-1.5 block">Número *</label>
                  <input
                    type="text"
                    value={form.number}
                    onChange={(e) => setForm({ ...form, number: e.target.value })}
                    placeholder="123"
                    className="w-full px-3.5 py-2.5 bg-background border border-border rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-primary/30 focus:border-primary"
                  />
                </div>
                <div>
                  <label className="text-sm font-medium mb-1.5 block">
                    Complemento
                  </label>
                  <input
                    type="text"
                    value={form.complement}
                    onChange={(e) => setForm({ ...form, complement: e.target.value })}
                    placeholder="Apto, sala..."
                    className="w-full px-3.5 py-2.5 bg-background border border-border rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-primary/30 focus:border-primary"
                  />
                </div>
                <div>
                  <label className="text-sm font-medium mb-1.5 block">Bairro *</label>
                  <input
                    type="text"
                    value={form.district}
                    onChange={(e) => setForm({ ...form, district: e.target.value })}
                    placeholder="Setor Leste Universitário"
                    className="w-full px-3.5 py-2.5 bg-background border border-border rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-primary/30 focus:border-primary"
                  />
                </div>
                <div className="grid grid-cols-3 gap-2">
                  <div className="col-span-2">
                    <label className="text-sm font-medium mb-1.5 block">Cidade *</label>
                    <input
                      type="text"
                      value={form.city}
                      onChange={(e) => setForm({ ...form, city: e.target.value })}
                      placeholder="Goiânia"
                      className="w-full px-3.5 py-2.5 bg-background border border-border rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-primary/30 focus:border-primary"
                    />
                  </div>
                  <div>
                    <label className="text-sm font-medium mb-1.5 block">UF *</label>
                    <input
                      type="text"
                      value={form.state}
                      maxLength={2}
                      onChange={(e) =>
                        setForm({ ...form, state: e.target.value.toUpperCase() })
                      }
                      className="w-full px-3.5 py-2.5 bg-background border border-border rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-primary/30 focus:border-primary"
                    />
                  </div>
                </div>
              </div>

              {/* Shipping methods */}
              <h3 className="font-semibold mt-6 mb-3">Forma de envio</h3>
              <div className="space-y-2">
                {[
                  { id: 'pac', label: 'PAC', desc: '5-10 dias úteis', price: shipping },
                  { id: 'sedex', label: 'SEDEX', desc: '2-4 dias úteis', price: shipping + 15 },
                  { id: 'retirada', label: 'Retirada na loja', desc: 'Grátis, em até 24h', price: 0 },
                ].map((m) => (
                  <button
                    key={m.id}
                    onClick={() => setForm({ ...form, shippingMethod: m.id })}
                    className={cn(
                      'w-full p-3 border rounded-lg flex items-center gap-3 transition text-left',
                      form.shippingMethod === m.id
                        ? 'border-primary bg-primary/5'
                        : 'border-border hover:bg-muted'
                    )}
                  >
                    <div
                      className={cn(
                        'h-5 w-5 rounded-full border-2 flex items-center justify-center',
                        form.shippingMethod === m.id ? 'border-primary' : 'border-border'
                      )}
                    >
                      {form.shippingMethod === m.id && (
                        <div className="h-2.5 w-2.5 rounded-full bg-primary" />
                      )}
                    </div>
                    <Truck className="h-5 w-5 text-muted-foreground" />
                    <div className="flex-1">
                      <p className="font-medium text-sm">{m.label}</p>
                      <p className="text-xs text-muted-foreground">{m.desc}</p>
                    </div>
                    <span className="font-semibold text-sm">
                      {m.price === 0 ? 'Grátis' : formatPrice(m.price)}
                    </span>
                  </button>
                ))}
              </div>
            </div>
          )}

          {step === 'payment' && (
            <div className="bg-card border border-border rounded-xl p-5 md:p-6">
              <h2 className="text-xl font-bold mb-4">Forma de pagamento</h2>
              <div className="space-y-2">
                <button
                  onClick={() => setPayment('pix')}
                  className={cn(
                    'w-full p-4 border rounded-lg flex items-center gap-3 transition text-left',
                    payment === 'pix'
                      ? 'border-primary bg-primary/5'
                      : 'border-border hover:bg-muted'
                  )}
                >
                  <div
                    className={cn(
                      'h-5 w-5 rounded-full border-2 flex items-center justify-center',
                      payment === 'pix' ? 'border-primary' : 'border-border'
                    )}
                  >
                    {payment === 'pix' && (
                      <div className="h-2.5 w-2.5 rounded-full bg-primary" />
                    )}
                  </div>
                  <QrCode className="h-5 w-5 text-primary" />
                  <div className="flex-1">
                    <p className="font-medium flex items-center gap-2">
                      PIX
                      <span className="text-xs px-2 py-0.5 bg-accent text-accent-foreground rounded">
                        5% off
                      </span>
                    </p>
                    <p className="text-xs text-muted-foreground">
                      Aprovação imediata — pague com QR Code ou copia e cola
                    </p>
                  </div>
                  <span className="font-semibold text-sm">
                    {formatPrice(subtotal * 0.95)}
                  </span>
                </button>

                <button
                  onClick={() => setPayment('card')}
                  className={cn(
                    'w-full p-4 border rounded-lg flex items-center gap-3 transition text-left',
                    payment === 'card'
                      ? 'border-primary bg-primary/5'
                      : 'border-border hover:bg-muted'
                  )}
                >
                  <div
                    className={cn(
                      'h-5 w-5 rounded-full border-2 flex items-center justify-center',
                      payment === 'card' ? 'border-primary' : 'border-border'
                    )}
                  >
                    {payment === 'card' && (
                      <div className="h-2.5 w-2.5 rounded-full bg-primary" />
                    )}
                  </div>
                  <CreditCard className="h-5 w-5 text-primary" />
                  <div className="flex-1">
                    <p className="font-medium">Cartão de crédito</p>
                    <p className="text-xs text-muted-foreground">
                      Em até 12x sem juros • Visa, Master, Elo, Amex
                    </p>
                  </div>
                </button>

                <button
                  onClick={() => setPayment('mercadopago')}
                  className={cn(
                    'w-full p-4 border rounded-lg flex items-center gap-3 transition text-left',
                    payment === 'mercadopago'
                      ? 'border-primary bg-primary/5'
                      : 'border-border hover:bg-muted'
                  )}
                >
                  <div
                    className={cn(
                      'h-5 w-5 rounded-full border-2 flex items-center justify-center',
                      payment === 'mercadopago' ? 'border-primary' : 'border-border'
                    )}
                  >
                    {payment === 'mercadopago' && (
                      <div className="h-2.5 w-2.5 rounded-full bg-primary" />
                    )}
                  </div>
                  <div className="h-7 w-7 rounded-full bg-accent flex items-center justify-center">
                    <span className="text-[10px] font-bold text-accent-foreground">MP</span>
                  </div>
                  <div className="flex-1">
                    <p className="font-medium">Mercado Pago</p>
                    <p className="text-xs text-muted-foreground">
                      Saldo, cartão ou boleto via carteira digital
                    </p>
                  </div>
                </button>
              </div>

              {payment === 'card' && (
                <div className="mt-4 p-4 bg-muted/40 rounded-lg space-y-3">
                  <div>
                    <label className="text-xs font-medium mb-1 block">
                      Número do cartão
                    </label>
                    <input
                      type="text"
                      placeholder="0000 0000 0000 0000"
                      className="w-full px-3 py-2 bg-card border border-border rounded text-sm"
                    />
                  </div>
                  <div className="grid grid-cols-3 gap-2">
                    <div className="col-span-2">
                      <label className="text-xs font-medium mb-1 block">Validade</label>
                      <input
                        type="text"
                        placeholder="MM/AA"
                        className="w-full px-3 py-2 bg-card border border-border rounded text-sm"
                      />
                    </div>
                    <div>
                      <label className="text-xs font-medium mb-1 block">CVV</label>
                      <input
                        type="text"
                        placeholder="123"
                        className="w-full px-3 py-2 bg-card border border-border rounded text-sm"
                      />
                    </div>
                  </div>
                  <div>
                    <label className="text-xs font-medium mb-1 block">Parcelas</label>
                    <select className="w-full px-3 py-2 bg-card border border-border rounded text-sm">
                      {[1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12].map((i) => (
                        <option key={i}>
                          {i}x de {formatPrice(finalTotal / i)} sem juros
                        </option>
                      ))}
                    </select>
                  </div>
                </div>
              )}

              <div className="mt-4 flex items-center justify-center gap-2 text-xs text-muted-foreground">
                <Lock className="h-3 w-3" />
                Pagamento processado em ambiente seguro pelo Mercado Pago
              </div>
            </div>
          )}

          {/* Nav buttons */}
          <div className="flex items-center justify-between mt-6">
            {step !== 'info' ? (
              <button
                onClick={handleBack}
                className="px-4 py-2.5 text-sm font-medium text-muted-foreground hover:text-foreground transition flex items-center gap-2"
              >
                <ArrowLeft className="h-4 w-4" />
                Voltar
              </button>
            ) : (
              <div />
            )}
            <button
              onClick={handleNext}
              className="px-6 py-3 bg-primary text-primary-foreground rounded-lg font-semibold hover:bg-primary/90 transition flex items-center gap-2"
            >
              {step === 'payment' ? 'Confirmar pedido' : 'Continuar'}
              <ArrowRight className="h-4 w-4" />
            </button>
          </div>
        </div>

        {/* Order summary */}
        <aside className="lg:col-span-1">
          <div className="bg-card border border-border rounded-xl p-5 sticky top-44">
            <h3 className="font-semibold mb-4">Resumo do pedido</h3>
            <ul className="space-y-3 max-h-72 overflow-y-auto mb-4">
              {cart.map((item) => (
                <li key={item.product.id} className="flex gap-2">
                  { }
                  <img
                    src={item.product.image}
                    alt={item.product.name}
                    className="h-14 w-14 rounded-md object-cover border border-border flex-shrink-0"
                  />
                  <div className="flex-1 min-w-0">
                    <p className="text-xs font-medium line-clamp-2">
                      {item.product.name}
                    </p>
                    <p className="text-xs text-muted-foreground mt-0.5">
                      Qtd: {item.quantity}
                    </p>
                  </div>
                  <span className="text-xs font-semibold whitespace-nowrap">
                    {formatPrice(item.product.price * item.quantity)}
                  </span>
                </li>
              ))}
            </ul>

            <div className="space-y-1.5 text-sm border-t border-border pt-4">
              <div className="flex justify-between">
                <span className="text-muted-foreground">Subtotal</span>
                <span>{formatPrice(subtotal)}</span>
              </div>
              <div className="flex justify-between">
                <span className="text-muted-foreground">Frete</span>
                <span>
                  {shipping === 0 ? (
                    <span className="text-primary font-medium">Grátis</span>
                  ) : (
                    formatPrice(shipping)
                  )}
                </span>
              </div>
              {pixDiscount > 0 && (
                <div className="flex justify-between text-accent">
                  <span>Desconto Pix (-5%)</span>
                  <span>- {formatPrice(pixDiscount)}</span>
                </div>
              )}
            </div>
            <div className="border-t border-border mt-3 pt-3 flex justify-between items-baseline">
              <span className="font-semibold">Total</span>
              <div className="text-right">
                <p className="text-2xl font-bold text-primary">
                  {formatPrice(finalTotal)}
                </p>
                {payment === 'pix' && (
                  <p className="text-[11px] text-muted-foreground">
                    ou {formatPrice(subtotal + shipping)} em 12x
                  </p>
                )}
              </div>
            </div>

            <div className="mt-4 pt-4 border-t border-border space-y-2 text-xs text-muted-foreground">
              <div className="flex items-center gap-2">
                <ShieldCheck className="h-3.5 w-3.5 text-primary" />
                Compra 100% protegida
              </div>
              <div className="flex items-center gap-2">
                <Truck className="h-3.5 w-3.5 text-primary" />
                Envio em 1-2 dias úteis
              </div>
              <div className="flex items-center gap-2">
                <Lock className="h-3.5 w-3.5 text-primary" />
                Dados criptografados
              </div>
            </div>
          </div>
        </aside>
      </div>
    </div>
  );
}
```

---

### 24. `src/components/store/views/wishlist-view.tsx`
*99 linhas*

```tsx
'use client';

import { Heart, ShoppingBag, ArrowRight, Trash2 } from 'lucide-react';
import { useStore } from '@/lib/store';
import { products, formatPrice } from '@/lib/products';
import { ProductCard } from '../product-card';
import { toast } from 'sonner';

export function WishlistView() {
  const navigate = useStore((s) => s.navigate);
  const wishlist = useStore((s) => s.wishlist);
  const toggleWishlist = useStore((s) => s.toggleWishlist);
  const addToCart = useStore((s) => s.addToCart);

  const wishlistProducts = products.filter((p) => wishlist.includes(p.id));

  const handleAddAllToCart = () => {
    wishlistProducts.forEach((p) => addToCart(p, 1));
    toast.success(`${wishlistProducts.length} produtos adicionados ao carrinho`);
  };

  const handleClear = () => {
    wishlistProducts.forEach((p) => toggleWishlist(p.id));
    toast.success('Lista de desejos esvaziada');
  };

  return (
    <div className="mx-auto max-w-7xl px-4 py-8">
      <div className="flex items-center gap-3 mb-6">
        <div className="h-12 w-12 rounded-full bg-accent/15 flex items-center justify-center">
          <Heart className="h-6 w-6 text-accent fill-current" />
        </div>
        <div>
          <h1
            className="text-3xl font-bold"
            style={{ fontFamily: 'var(--font-serif)' }}
          >
            Sua lista de desejos
          </h1>
          <p className="text-sm text-muted-foreground">
            {wishlistProducts.length}{' '}
            {wishlistProducts.length === 1
              ? 'produto salvo'
              : 'produtos salvos'}{' '}
            para comprar depois
          </p>
        </div>
      </div>

      {wishlistProducts.length === 0 ? (
        <div className="py-20 text-center bg-card border border-border rounded-2xl">
          <div className="h-20 w-20 rounded-full bg-muted flex items-center justify-center mx-auto mb-4">
            <Heart className="h-10 w-10 text-muted-foreground" />
          </div>
          <h2 className="text-xl font-bold mb-1">
            Sua lista de desejos está vazia
          </h2>
          <p className="text-sm text-muted-foreground mb-6 max-w-md mx-auto">
            Clique no coração nos produtos que você quer salvar para comprar
            depois. Eles aparecerão aqui.
          </p>
          <button
            onClick={() => navigate({ type: 'home' })}
            className="px-5 py-2.5 bg-primary text-primary-foreground rounded-lg font-medium hover:bg-primary/90 transition inline-flex items-center gap-2"
          >
            Explorar produtos
            <ArrowRight className="h-4 w-4" />
          </button>
        </div>
      ) : (
        <>
          <div className="flex flex-wrap items-center justify-between gap-3 mb-6">
            <button
              onClick={handleClear}
              className="text-sm text-muted-foreground hover:text-destructive transition flex items-center gap-1.5"
            >
              <Trash2 className="h-4 w-4" />
              Limpar lista
            </button>
            <button
              onClick={handleAddAllToCart}
              className="px-4 py-2 bg-primary text-primary-foreground rounded-lg text-sm font-medium hover:bg-primary/90 transition flex items-center gap-2"
            >
              <ShoppingBag className="h-4 w-4" />
              Adicionar tudo ao carrinho
            </button>
          </div>

          <div className="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3 md:gap-4">
            {wishlistProducts.map((p) => (
              <ProductCard key={p.id} product={p} />
            ))}
          </div>
        </>
      )}
    </div>
  );
}
```

---

### 25. `package.json`
*95 linhas*

```json
{
  "name": "nextjs_tailwind_shadcn_ts",
  "version": "0.2.1",
  "private": true,
  "scripts": {
    "dev": "next dev -p 3000 2>&1 | tee dev.log",
    "build": "next build && cp -r .next/static .next/standalone/.next/ && cp -r public .next/standalone/",
    "start": "NODE_ENV=production bun .next/standalone/server.js 2>&1 | tee server.log",
    "lint": "eslint .",
    "db:push": "prisma db push --accept-data-loss",
    "db:generate": "prisma generate",
    "db:migrate": "prisma migrate dev",
    "db:reset": "prisma migrate reset"
  },
  "dependencies": {
    "@dnd-kit/core": "^6.3.1",
    "@dnd-kit/sortable": "^10.0.0",
    "@dnd-kit/utilities": "^3.2.2",
    "@hookform/resolvers": "^5.1.1",
    "@mdxeditor/editor": "^3.39.1",
    "@prisma/client": "^6.11.1",
    "@radix-ui/react-accordion": "^1.2.11",
    "@radix-ui/react-alert-dialog": "^1.1.14",
    "@radix-ui/react-aspect-ratio": "^1.1.7",
    "@radix-ui/react-avatar": "^1.1.10",
    "@radix-ui/react-checkbox": "^1.3.2",
    "@radix-ui/react-collapsible": "^1.1.11",
    "@radix-ui/react-context-menu": "^2.2.15",
    "@radix-ui/react-dialog": "^1.1.14",
    "@radix-ui/react-dropdown-menu": "^2.1.15",
    "@radix-ui/react-hover-card": "^1.1.14",
    "@radix-ui/react-label": "^2.1.7",
    "@radix-ui/react-menubar": "^1.1.15",
    "@radix-ui/react-navigation-menu": "^1.2.13",
    "@radix-ui/react-popover": "^1.1.14",
    "@radix-ui/react-progress": "^1.1.7",
    "@radix-ui/react-radio-group": "^1.3.7",
    "@radix-ui/react-scroll-area": "^1.2.9",
    "@radix-ui/react-select": "^2.2.5",
    "@radix-ui/react-separator": "^1.1.7",
    "@radix-ui/react-slider": "^1.3.5",
    "@radix-ui/react-slot": "^1.2.3",
    "@radix-ui/react-switch": "^1.2.5",
    "@radix-ui/react-tabs": "^1.1.12",
    "@radix-ui/react-toast": "^1.2.14",
    "@radix-ui/react-toggle": "^1.1.9",
    "@radix-ui/react-toggle-group": "^1.1.10",
    "@radix-ui/react-tooltip": "^1.2.7",
    "@reactuses/core": "^6.0.5",
    "@tanstack/react-query": "^5.82.0",
    "@tanstack/react-table": "^8.21.3",
    "class-variance-authority": "^0.7.1",
    "clsx": "^2.1.1",
    "cmdk": "^1.1.1",
    "date-fns": "^4.1.0",
    "embla-carousel-react": "^8.6.0",
    "framer-motion": "^12.23.2",
    "input-otp": "^1.4.2",
    "lucide-react": "^0.525.0",
    "next": "^16.1.1",
    "next-auth": "^4.24.11",
    "next-intl": "^4.3.4",
    "next-themes": "^0.4.6",
    "prisma": "^6.11.1",
    "react": "^19.0.0",
    "react-day-picker": "^9.8.0",
    "react-dom": "^19.0.0",
    "react-hook-form": "^7.60.0",
    "react-markdown": "^10.1.0",
    "react-resizable-panels": "^3.0.3",
    "react-syntax-highlighter": "^15.6.1",
    "recharts": "^2.15.4",
    "sharp": "^0.34.3",
    "sonner": "^2.0.6",
    "tailwind-merge": "^3.3.1",
    "tailwindcss-animate": "^1.0.7",
    "uuid": "^11.1.0",
    "vaul": "^1.1.2",
    "z-ai-web-dev-sdk": "^0.0.18",
    "zod": "^4.0.2",
    "zustand": "^5.0.6"
  },
  "devDependencies": {
    "@tailwindcss/postcss": "^4",
    "@types/react": "^19",
    "@types/react-dom": "^19",
    "bun-types": "^1.3.4",
    "eslint": "^9",
    "eslint-config-next": "^16.1.1",
    "tailwindcss": "^4",
    "tw-animate-css": "^1.3.5",
    "typescript": "^5"
  }
}
```

---

### 26. `next.config.ts`
*13 linhas*

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  output: "standalone",
  /* config options here */
  typescript: {
    ignoreBuildErrors: true,
  },
  reactStrictMode: false,
};

export default nextConfig;
```

---

### 27. `tsconfig.json`
*43 linhas*

```json
{
  "compilerOptions": {
    "target": "ES2017",
    "lib": [
      "dom",
      "dom.iterable",
      "esnext"
    ],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "noImplicitAny": false,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "react-jsx",
    "incremental": true,
    "plugins": [
      {
        "name": "next"
      }
    ],
    "paths": {
      "@/*": [
        "./src/*"
      ]
    }
  },
  "include": [
    "next-env.d.ts",
    "**/*.ts",
    "**/*.tsx",
    ".next/types/**/*.ts",
    ".next/dev/types/**/*.ts"
  ],
  "exclude": [
    "node_modules"
  ]
}
```

---

### 28. `tailwind.config.ts`
*65 linhas*

```ts
import type { Config } from "tailwindcss";
import tailwindcssAnimate from "tailwindcss-animate";

const config: Config = {
    darkMode: "class",
    content: [
    "./pages/**/*.{js,ts,jsx,tsx,mdx}",
    "./components/**/*.{js,ts,jsx,tsx,mdx}",
    "./app/**/*.{js,ts,jsx,tsx,mdx}",
  ],
  theme: {
  	extend: {
  		colors: {
  			background: 'hsl(var(--background))',
  			foreground: 'hsl(var(--foreground))',
  			card: {
  				DEFAULT: 'hsl(var(--card))',
  				foreground: 'hsl(var(--card-foreground))'
  			},
  			popover: {
  				DEFAULT: 'hsl(var(--popover))',
  				foreground: 'hsl(var(--popover-foreground))'
  			},
  			primary: {
  				DEFAULT: 'hsl(var(--primary))',
  				foreground: 'hsl(var(--primary-foreground))'
  			},
  			secondary: {
  				DEFAULT: 'hsl(var(--secondary))',
  				foreground: 'hsl(var(--secondary-foreground))'
  			},
  			muted: {
  				DEFAULT: 'hsl(var(--muted))',
  				foreground: 'hsl(var(--muted-foreground))'
  			},
  			accent: {
  				DEFAULT: 'hsl(var(--accent))',
  				foreground: 'hsl(var(--accent-foreground))'
  			},
  			destructive: {
  				DEFAULT: 'hsl(var(--destructive))',
  				foreground: 'hsl(var(--destructive-foreground))'
  			},
  			border: 'hsl(var(--border))',
  			input: 'hsl(var(--input))',
  			ring: 'hsl(var(--ring))',
  			chart: {
  				'1': 'hsl(var(--chart-1))',
  				'2': 'hsl(var(--chart-2))',
  				'3': 'hsl(var(--chart-3))',
  				'4': 'hsl(var(--chart-4))',
  				'5': 'hsl(var(--chart-5))'
  			}
  		},
  		borderRadius: {
  			lg: 'var(--radius)',
  			md: 'calc(var(--radius) - 2px)',
  			sm: 'calc(var(--radius) - 4px)'
  		}
  	}
  },
  plugins: [tailwindcssAnimate],
};
export default config;
```

---

### 29. `postcss.config.mjs`
*6 linhas*

```javascript
const config = {
  plugins: ["@tailwindcss/postcss"],
};

export default config;
```

---

### 30. `components.json`
*21 linhas*

```json
{
  "$schema": "https://ui.shadcn.com/schema.json",
  "style": "new-york",
  "rsc": true,
  "tsx": true,
  "tailwind": {
    "config": "",
    "css": "src/app/globals.css",
    "baseColor": "neutral",
    "cssVariables": true,
    "prefix": ""
  },
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils",
    "ui": "@/components/ui",
    "lib": "@/lib",
    "hooks": "@/hooks"
  },
  "iconLibrary": "lucide"
}
```

---

## Componentes shadcn/ui necessários

Esses componentes são gerados pelo CLI `npx shadcn@latest add` e não estão incluídos aqui pois são padrão:

```bash
npx shadcn@latest add accordion alert alert-dialog aspect-ratio avatar badge breadcrumb button calendar card carousel chart checkbox collapsible command context-menu dialog drawer dropdown-menu form hover-card input input-otp label menubar navigation-menu pagination popover progress radio-group resizable scroll-area select separator sheet sidebar skeleton slider sonner switch table tabs textarea toast toaster toggle toggle-group tooltip
```

## Hooks
- `src/hooks/use-mobile.ts` — detectar viewport mobile (gerado pelo shadcn)
- `src/hooks/use-toast.ts` — hook de toast (gerado pelo shadcn)

## Dependências principais (package.json)
```
- next@16, react@19, react-dom@19
- typescript@5, tailwindcss@4
- @radix-ui/* (componentes primitivos)
- zustand@5, framer-motion@12, lucide-react@0.525
- next-themes, sonner, class-variance-authority
- @prisma/client (caso queira adicionar DB)
```

---

*Fim do bundle — 30 arquivos incluídos.*