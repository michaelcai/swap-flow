# 🌊 SwapFlow - DEX Aggregator

> A modern decentralized exchange (DEX) aggregator built with Next.js 15, featuring intelligent routing and multi-chain support

![SwapFlow](https://img.shields.io/badge/SwapFlow-DEX%20Aggregator-blue?style=for-the-badge&logo=ethereum)
![Next.js](https://img.shields.io/badge/Next.js-15-black?style=flat-square&logo=next.js)
![React](https://img.shields.io/badge/React-19-blue?style=flat-square&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue?style=flat-square&logo=typescript)
![Tailwind](https://img.shields.io/badge/Tailwind-CSS-38B2AC?style=flat-square&logo=tailwind-css)

## 🎯 Overview

SwapFlow is a feature-complete DEX aggregator frontend application, similar to 1inch and Paraswap. Users can compare token swap prices across multiple decentralized exchanges and execute trades through the optimal route with the best rates.

**Live Demo**: [https://swapflow-demo.vercel.app](https://swapflow-demo.vercel.app)

### ✨ Key Features

- 🔄 **Smart Route Aggregation** - Compare prices across Uniswap, SushiSwap, Curve, and more
- 🦊 **Multi-Wallet Support** - MetaMask, WalletConnect, Coinbase Wallet integration
- ⛓️ **Multi-Chain Compatible** - Ethereum, Arbitrum, Optimism, Polygon support
- 📊 **Real-time Price Charts** - Candlestick charts with multiple timeframes
- 📱 **Responsive Design** - Seamless experience across desktop and mobile
- 🌙 **Dark Mode** - Modern UI/UX with theme switching
- ⚡ **Performance Optimized** - Code splitting, lazy loading, virtual scrolling
- 🧪 **Comprehensive Testing** - Unit tests, E2E tests, Storybook documentation

## 🛠️ Tech Stack

### Frontend Framework
- **Next.js 15** - App Router architecture
- **TypeScript** - Type safety throughout
- **React 19** - Latest features and optimizations

### Styling & UI
- **Tailwind CSS** - Utility-first CSS framework
- **shadcn/ui** - Modern component library
- **Framer Motion** - Animations and interactions
- **Lucide React** - Beautiful icon library

### State Management
- **Zustand** - Lightweight state management
- **TanStack Query** - Server state management
- **React Hook Form** - Form handling and validation

### Web3 Integration
- **Wagmi** - React Hooks for Ethereum
- **Viem** - TypeScript Ethereum library
- **RainbowKit** - Wallet connection UI

### Development Tools
- **Turbopack** - Lightning-fast bundler
- **ESLint + Prettier** - Code formatting and linting
- **Husky + lint-staged** - Git hooks
- **Jest + Testing Library** - Unit testing
- **Playwright** - End-to-end testing

## 🚀 Quick Start

### Prerequisites
- Node.js 18 or higher
- npm 8 or higher
- Git

### Installation

```bash
# Clone the repository
git clone https://github.com/your-username/swapflow.git
cd swapflow

# Install dependencies
npm install

# Initialize shadcn/ui
npx shadcn-ui@latest init
npx shadcn-ui@latest add button card input dialog select badge alert
```

### Environment Setup

```bash
# Copy environment template
cp .env.example .env.local
```

Edit `.env.local` with your configuration:

```env
NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID=your_project_id
NEXT_PUBLIC_API_BASE_URL=https://api.example.com
NEXT_PUBLIC_CHAIN_ID=1
NEXT_PUBLIC_ENABLE_TESTNET=false
```

### Development

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Start production server
npm run start
```

Open [http://localhost:3000](http://localhost:3000) to view the application.

## 📁 Project Structure

```
src/
├── app/                    # Next.js App Router
│   ├── layout.tsx          # Root layout
│   ├── page.tsx            # Home page
│   ├── globals.css         # Global styles
│   └── providers.tsx       # Global providers
├── components/             # Component library
│   ├── ui/                 # shadcn/ui base components
│   │   ├── button.tsx
│   │   ├── card.tsx
│   │   ├── input.tsx
│   │   └── ...
│   ├── features/           # Business components
│   │   ├── TradePanel/     # Trading panel
│   │   ├── TokenSelector/  # Token selector
│   │   ├── PriceChart/     # Price chart
│   │   ├── WalletConnector/# Wallet connector
│   │   └── RouteDisplay/   # Route display
│   └── layout/             # Layout components
│       ├── Header/
│       ├── Navigation/
│       └── Footer/
├── hooks/                  # Custom hooks
│   ├── useQuotes.ts        # Price aggregation
│   ├── useSwap.ts          # Trade execution
│   ├── useTokens.ts        # Token data
│   └── useBalance.ts       # Balance queries
├── store/                  # State management
│   ├── tradeStore.ts       # Trade state
│   ├── userStore.ts        # User state
│   └── uiStore.ts          # UI state
├── services/               # API services
│   ├── priceService.ts     # Price aggregation service
│   ├── tokenService.ts     # Token data service
│   └── swapService.ts      # Swap service
├── utils/                  # Utility functions
│   ├── format.ts           # Formatting utilities
│   ├── validation.ts       # Validation utilities
│   └── constants.ts        # Constants
├── types/                  # TypeScript types
│   ├── token.ts
│   ├── trade.ts
│   └── api.ts
└── config/                 # Configuration files
    ├── wagmi.ts            # Web3 configuration
    ├── chains.ts           # Chain configuration
    └── tokens.ts           # Token configuration
```

## 🎨 Core Features

### 1. Intelligent Trade Aggregation
- **Multi-DEX Price Comparison** - Fetch quotes from Uniswap, SushiSwap, Curve simultaneously
- **Optimal Route Selection** - Automatically choose the path with maximum output
- **Gas Fee Estimation** - Display estimated gas costs and execution time
- **Slippage Protection** - User-configurable maximum slippage tolerance

### 2. Wallet Integration
- **Multi-Wallet Support** - MetaMask, WalletConnect, Coinbase Wallet
- **Network Switching** - Automatic prompts for supported network switching
- **Balance Monitoring** - Real-time token balance display
- **Transaction Tracking** - Full transaction lifecycle from submission to confirmation

### 3. Real-time Data
- **Price Charts** - Candlestick charts with token price movements
- **Multiple Timeframes** - Support for 1H, 4H, 1D, 1W periods
- **Auto Refresh** - Price data updates every 30 seconds
- **WebSocket Support** - Real-time price streaming (optional)

### 4. User Experience
- **Responsive Design** - Perfect adaptation for desktop, tablet, and mobile
- **Theme Support** - Light/dark mode with smooth transitions
- **Loading States** - Elegant loading animations and skeleton screens
- **Error Handling** - User-friendly error messages and retry mechanisms

## 🧪 Testing

### Unit Tests
```bash
# Run all tests
npm run test

# Watch mode
npm run test:watch

# Coverage report
npm run test:coverage
```

### End-to-End Tests
```bash
# Run E2E tests
npm run test:e2e

# Debug mode
npm run test:e2e:debug

# Run specific test file
npm run test:e2e -- trade-flow.spec.ts
```

### Component Documentation
```bash
# Start Storybook
npm run storybook

# Build Storybook
npm run build-storybook
```

## 📊 Performance Metrics

### Target Metrics
- **Lighthouse Score**: >90
- **First Contentful Paint**: <2 seconds
- **Bundle Size**: Initial bundle <1MB
- **Test Coverage**: >80%
- **Core Web Vitals**: All green

### Optimization Strategies
- **Code Splitting** - Route-based and component-based splitting
- **Image Optimization** - WebP format with lazy loading
- **Caching Strategy** - TanStack Query + Service Worker
- **Bundle Analysis** - Regular analysis with webpack-bundle-analyzer
- **Tree Shaking** - Eliminate unused code
- **Preloading** - Critical resources preloading

## 🚀 Deployment

### Vercel (Recommended)
1. Connect your GitHub repository to Vercel
2. Configure environment variables
3. Deploy automatically on push

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/your-username/swapflow)

### Docker
```bash
# Build the image
docker build -t swapflow .

# Run the container
docker run -p 3000:3000 swapflow
```

### Environment Variables

| Variable | Description | Required |
|----------|-------------|---------|
| `NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID` | WalletConnect project ID | Yes |
| `NEXT_PUBLIC_API_BASE_URL` | API base URL | Yes |
| `NEXT_PUBLIC_CHAIN_ID` | Default chain ID | No |
| `NEXT_PUBLIC_ENABLE_TESTNET` | Enable testnet support | No |
| `NEXT_PUBLIC_ANALYTICS_ID` | Analytics tracking ID | No |

## 📈 Project Highlights

### Technical Excellence
- **Modern Architecture** - Next.js 15 App Router with React 19
- **Type Safety** - Full TypeScript coverage with strict mode
- **Performance First** - Code splitting, lazy loading, virtual scrolling
- **State Management** - Zustand + TanStack Query best practices
- **Web3 Integration** - Modern Wagmi + Viem stack

### Engineering Practices
- **Code Quality** - ESLint, Prettier, Husky pre-commit hooks
- **Comprehensive Testing** - Unit, integration, and E2E tests
- **CI/CD Pipeline** - Automated testing and deployment
- **Accessibility** - WCAG 2.1 AA compliance
- **Documentation** - Storybook component library

### Business Value
- **User Experience** - Intuitive and responsive interface
- **Feature Complete** - End-to-end trading workflow
- **High Performance** - Fast loading and smooth animations
- **Security Focused** - Transaction validation and error handling
- **Extensible** - Easy to add new DEX protocols and features

## 🤝 Contributing

We welcome contributions to SwapFlow! Please read our [Contributing Guide](CONTRIBUTING.md) for details.

### Development Workflow
1. Fork the repository and create a feature branch
2. Make your changes and ensure tests pass
3. Create a Pull Request with a clear description
4. Address any review feedback

### Code Standards
- Use TypeScript strict mode
- Follow ESLint and Prettier configuration
- Write meaningful commit messages (conventional commits)
- Maintain test coverage above 80%
- Add Storybook stories for new components

### Reporting Issues
Please use the [issue tracker](https://github.com/your-username/swapflow/issues) to report bugs or request features.

## 📄 License

This project is licensed under the [MIT License](LICENSE) - see the LICENSE file for details.

## 🙏 Acknowledgments

- [Next.js](https://nextjs.org/) - React framework
- [shadcn/ui](https://ui.shadcn.com/) - Beautiful component library
- [Wagmi](https://wagmi.sh/) - React Hooks for Ethereum
- [RainbowKit](https://www.rainbowkit.com/) - Wallet connection UI
- [TanStack Query](https://tanstack.com/query) - Data fetching library
- [Framer Motion](https://www.framer.com/motion/) - Animation library

## 🔗 Links

- **Live Demo**: [https://swapflow-demo.vercel.app](https://swapflow-demo.vercel.app)
- **Documentation**: [https://docs.swapflow.dev](https://docs.swapflow.dev)
- **Storybook**: [https://storybook.swapflow.dev](https://storybook.swapflow.dev)
- **API Reference**: [https://api.swapflow.dev](https://api.swapflow.dev)

## 🌟 Star History

[![Star History Chart](https://api.star-history.com/svg?repos=your-username/swapflow&type=Date)](https://star-history.com/#your-username/swapflow&Date)

---

**Built with ❤️ by the SwapFlow team**

If you find this project helpful, please consider giving it a ⭐ on GitHub!
