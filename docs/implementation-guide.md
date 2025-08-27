# 🛠️ DEX聚合器实现指南

## 🚀 项目初始化

### 1. 项目创建和配置

```bash
# 创建Next.js项目
npx create-next-app@latest dex-aggregator --typescript --tailwind --eslint --app

cd dex-aggregator

# 安装核心依赖
npm install zustand @tanstack/react-query wagmi viem @rainbow-me/rainbowkit
npm install framer-motion chart.js react-chartjs-2 date-fns
npm install lucide-react class-variance-authority clsx tailwind-merge

# 安装shadcn/ui
npx shadcn-ui@latest init
npx shadcn-ui@latest add button card input dialog select badge alert

# 安装开发依赖
npm install -D @types/node husky lint-staged prettier eslint-config-prettier
npm install -D jest @testing-library/react @testing-library/jest-dom
npm install -D @playwright/test storybook
```

### 2. 项目结构创建

```bash
# 创建目录结构
mkdir -p src/{components/{ui,features,layout},hooks,store,services,utils,types,constants}
mkdir -p src/components/ui/{Button,Modal,Input,Card,Loading}
mkdir -p src/components/features/{TradePanel,WalletConnector,PriceChart,TokenSelector}
mkdir -p src/components/layout/{Header,Navigation,Footer}
```

### 3. 配置文件设置

**tailwind.config.js**:
```javascript
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    './src/pages/**/*.{js,ts,jsx,tsx,mdx}',
    './src/components/**/*.{js,ts,jsx,tsx,mdx}',
    './src/app/**/*.{js,ts,jsx,tsx,mdx}',
  ],
  darkMode: 'class',
  theme: {
    extend: {
      colors: {
        primary: {
          50: '#eff6ff',
          500: '#3b82f6',
          600: '#2563eb',
          700: '#1d4ed8',
          900: '#1e3a8a',
        },
        success: {
          500: '#10b981',
          600: '#059669',
        },
        danger: {
          500: '#ef4444',
          600: '#dc2626',
        }
      },
      animation: {
        'spin-slow': 'spin 3s linear infinite',
        'pulse-fast': 'pulse 1s cubic-bezier(0.4, 0, 0.6, 1) infinite',
      }
    },
  },
  plugins: [],
}
```

## 🎯 核心功能实现

### 1. 状态管理设置

**src/store/tradeStore.ts**:
```typescript
import { create } from 'zustand';
import { devtools, persist } from 'zustand/middleware';
import { Token, TradeRoute } from '@/types';

interface TradeState {
  // 交易状态
  fromToken: Token | null;
  toToken: Token | null;
  fromAmount: string;
  toAmount: string;
  slippage: number;
  routes: TradeRoute[];
  selectedRoute: TradeRoute | null;
  isLoading: boolean;
  
  // 操作方法
  setFromToken: (token: Token | null) => void;
  setToToken: (token: Token | null) => void;
  setFromAmount: (amount: string) => void;
  setToAmount: (amount: string) => void;
  setSlippage: (slippage: number) => void;
  setRoutes: (routes: TradeRoute[]) => void;
  setSelectedRoute: (route: TradeRoute | null) => void;
  setIsLoading: (loading: boolean) => void;
  swapTokens: () => void;
  reset: () => void;
}

export const useTradeStore = create<TradeState>()(
  devtools(
    persist(
      (set, get) => ({
        // 初始状态
        fromToken: null,
        toToken: null,
        fromAmount: '',
        toAmount: '',
        slippage: 0.5,
        routes: [],
        selectedRoute: null,
        isLoading: false,
        
        // 操作方法
        setFromToken: (token) => set({ fromToken: token }),
        setToToken: (token) => set({ toToken: token }),
        setFromAmount: (amount) => set({ fromAmount: amount }),
        setToAmount: (amount) => set({ toAmount: amount }),
        setSlippage: (slippage) => set({ slippage }),
        setRoutes: (routes) => set({ routes }),
        setSelectedRoute: (route) => set({ selectedRoute: route }),
        setIsLoading: (loading) => set({ isLoading: loading }),
        
        swapTokens: () => {
          const { fromToken, toToken, fromAmount, toAmount } = get();
          set({
            fromToken: toToken,
            toToken: fromToken,
            fromAmount: toAmount,
            toAmount: fromAmount,
          });
        },
        
        reset: () => set({
          fromToken: null,
          toToken: null,
          fromAmount: '',
          toAmount: '',
          routes: [],
          selectedRoute: null,
          isLoading: false,
        }),
      }),
      {
        name: 'trade-store',
        partialize: (state) => ({
          slippage: state.slippage,
          fromToken: state.fromToken,
          toToken: state.toToken,
        }),
      }
    )
  )
);
```

### 2. Web3集成配置

**src/providers/Web3Provider.tsx**:
```typescript
'use client';

import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { WagmiProvider } from 'wagmi';
import { RainbowKitProvider } from '@rainbow-me/rainbowkit';
import { config } from '@/config/wagmi';
import '@rainbow-me/rainbowkit/styles.css';

const queryClient = new QueryClient();

export function Web3Provider({ children }: { children: React.ReactNode }) {
  return (
    <WagmiProvider config={config}>
      <QueryClientProvider client={queryClient}>
        <RainbowKitProvider>
          {children}
        </RainbowKitProvider>
      </QueryClientProvider>
    </WagmiProvider>
  );
}
```

**src/config/wagmi.ts**:
```typescript
import { getDefaultConfig } from '@rainbow-me/rainbowkit';
import { mainnet, polygon, optimism, arbitrum } from 'wagmi/chains';

export const config = getDefaultConfig({
  appName: 'DEX Aggregator',
  projectId: process.env.NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID!,
  chains: [mainnet, polygon, optimism, arbitrum],
  ssr: true,
});
```

### 3. 基础UI组件

**shadcn/ui配置完成后，直接使用组件**:
```typescript
// src/components/ui组件已通过shadcn生成，无需手动创建
import { Button } from "@/components/ui/button"
import { Card } from "@/components/ui/card"
import { Input } from "@/components/ui/input"
import { Dialog } from "@/components/ui/dialog"
import { Select } from "@/components/ui/select"
import { Badge } from "@/components/ui/badge"
import { Alert } from "@/components/ui/alert"

// 如需自定义，可扩展shadcn组件
import { cn } from "@/lib/utils"
import { Loader2 } from "lucide-react"

// 带loading状态的Button扩展
export const LoadingButton = React.forwardRef<
  React.ElementRef<typeof Button>,
  React.ComponentPropsWithoutRef<typeof Button> & {
    loading?: boolean;
  }
>(({ loading, children, disabled, ...props }, ref) => {
  return (
    <Button ref={ref} disabled={loading || disabled} {...props}>
      {loading && <Loader2 className="mr-2 h-4 w-4 animate-spin" />}
      {children}
    </Button>
  );
});
```

### 4. TokenSelector组件实现

**src/components/features/TokenSelector/TokenSelector.tsx**:
```typescript
'use client';

import React, { useState, useMemo } from 'react';
import { Button } from "@/components/ui/button";
import { Card, CardContent } from "@/components/ui/card";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Dialog, DialogContent, DialogHeader, DialogTitle, DialogTrigger } from "@/components/ui/dialog";
import { Badge } from "@/components/ui/badge";
import { Search, ChevronDown } from 'lucide-react';
import { Token } from '@/types';
import { useTokens } from '@/hooks/useTokens';
import { useTokenBalance } from '@/hooks/useTokenBalance';
import { formatBalance } from '@/utils/format';

interface TokenSelectorProps {
  selectedToken: Token | null;
  onTokenSelect: (token: Token) => void;
  disabled?: boolean;
  label?: string;
}

export const TokenSelector: React.FC<TokenSelectorProps> = ({
  selectedToken,
  onTokenSelect,
  disabled = false,
  label,
}) => {
  const [isOpen, setIsOpen] = useState(false);
  const [searchQuery, setSearchQuery] = useState('');
  
  const { data: tokens = [], isLoading } = useTokens();
  const { data: balance } = useTokenBalance(selectedToken?.address);
  
  const filteredTokens = useMemo(() => {
    if (!searchQuery) return tokens;
    
    const query = searchQuery.toLowerCase();
    return tokens.filter(token => 
      token.name.toLowerCase().includes(query) ||
      token.symbol.toLowerCase().includes(query) ||
      token.address.toLowerCase().includes(query)
    );
  }, [tokens, searchQuery]);
  
  const popularTokens = useMemo(() => 
    tokens.filter(token => token.isPopular).slice(0, 4),
    [tokens]
  );

  return (
    <div className="space-y-2">
      {label && <Label>{label}</Label>}
      
      <Dialog open={isOpen} onOpenChange={setIsOpen}>
        <DialogTrigger asChild>
          <Button
            variant="outline"
            disabled={disabled}
            className="w-full h-16 justify-between px-4"
          >
            {selectedToken ? (
              <div className="flex items-center gap-3">
                <img
                  src={selectedToken.logoURI}
                  alt={selectedToken.name}
                  className="w-8 h-8 rounded-full"
                  onError={(e) => {
                    e.currentTarget.src = '/images/token-placeholder.png';
                  }}
                />
                <div className="text-left">
                  <div className="font-semibold">{selectedToken.symbol}</div>
                  <div className="text-sm text-muted-foreground">
                    {selectedToken.name}
                  </div>
                </div>
              </div>
            ) : (
              <span className="text-muted-foreground">选择代币</span>
            )}
            <ChevronDown className="w-4 h-4" />
          </Button>
        </DialogTrigger>
        
        {selectedToken && balance && (
          <div className="text-sm text-muted-foreground">
            余额: {formatBalance(balance, selectedToken.decimals)} {selectedToken.symbol}
          </div>
        )}

        <DialogContent className="max-w-md">
          <DialogHeader>
            <DialogTitle>选择代币</DialogTitle>
          </DialogHeader>
          
          <div className="space-y-4">
            {/* 搜索框 */}
            <div className="relative">
              <Search className="absolute left-3 top-1/2 transform -translate-y-1/2 w-4 h-4 text-muted-foreground" />
              <Input
                placeholder="搜索代币名称或粘贴地址"
                value={searchQuery}
                onChange={(e) => setSearchQuery(e.target.value)}
                className="pl-10"
              />
            </div>
              
            {/* 常用代币 */}
            {!searchQuery && popularTokens.length > 0 && (
              <div>
                <div className="text-sm font-medium mb-3">常用代币</div>
                <div className="grid grid-cols-4 gap-2">
                  {popularTokens.map((token) => (
                    <Button
                      key={token.address}
                      variant="ghost"
                      onClick={() => {
                        onTokenSelect(token);
                        setIsOpen(false);
                        setSearchQuery('');
                      }}
                      className="flex flex-col h-auto p-3"
                    >
                      <img
                        src={token.logoURI}
                        alt={token.name}
                        className="w-8 h-8 rounded-full mb-1"
                      />
                      <span className="text-xs font-medium">
                        {token.symbol}
                      </span>
                    </Button>
                  ))}
                </div>
              </div>
            )}
            
            {/* 代币列表 */}
            <div className="space-y-1 max-h-80 overflow-y-auto">
              {isLoading ? (
                <div className="text-center py-8">
                  <div className="animate-spin w-6 h-6 border-2 border-primary border-t-transparent rounded-full mx-auto"></div>
                  <div className="text-muted-foreground mt-2">加载中...</div>
                </div>
              ) : filteredTokens.length === 0 ? (
                <div className="text-center py-8 text-muted-foreground">
                  {searchQuery ? '未找到匹配的代币' : '暂无代币数据'}
                </div>
              ) : (
                filteredTokens.map((token) => (
                  <TokenListItem
                    key={token.address}
                    token={token}
                    onClick={() => {
                      onTokenSelect(token);
                      setIsOpen(false);
                      setSearchQuery('');
                    }}
                  />
                ))
              )}
            </div>
          </div>
        </DialogContent>
      </Dialog>
    </div>
  );
};

const TokenListItem: React.FC<{
  token: Token;
  onClick: () => void;
}> = ({ token, onClick }) => {
  const { data: balance } = useTokenBalance(token.address);
  
  return (
    <Button
      variant="ghost"
      onClick={onClick}
      className="w-full h-auto p-3 justify-between"
    >
      <div className="flex items-center gap-3">
        <img
          src={token.logoURI}
          alt={token.name}
          className="w-10 h-10 rounded-full"
        />
        <div className="text-left">
          <div className="font-semibold">{token.symbol}</div>
          <div className="text-sm text-muted-foreground">
            {token.name}
          </div>
        </div>
      </div>
      
      {balance && (
        <div className="text-right">
          <div className="font-medium">
            {formatBalance(balance, token.decimals)}
          </div>
          <div className="text-sm text-muted-foreground">
            余额
          </div>
        </div>
      )}
    </Button>
  );
};
```

### 5. 价格数据服务

**src/services/priceService.ts**:
```typescript
import { TradeRoute, Token, PriceData } from '@/types';

class PriceService {
  private baseURL = process.env.NEXT_PUBLIC_API_BASE_URL || 'https://api.example.com';
  
  async getQuotes(params: {
    fromToken: string;
    toToken: string;
    amount: string;
    slippage: number;
  }): Promise<TradeRoute[]> {
    try {
      // 并行获取多个DEX的报价
      const [uniswapQuote, sushiswapQuote, curveQuote] = await Promise.all([
        this.getUniswapQuote(params),
        this.getSushiswapQuote(params),
        this.getCurveQuote(params),
      ]);
      
      const routes = [uniswapQuote, sushiswapQuote, curveQuote]
        .filter(route => route !== null)
        .sort((a, b) => parseFloat(b.outputAmount) - parseFloat(a.outputAmount));
      
      return routes;
    } catch (error) {
      console.error('获取报价失败:', error);
      throw new Error('无法获取交易报价');
    }
  }
  
  private async getUniswapQuote(params: any): Promise<TradeRoute> {
    // 模拟API调用
    await new Promise(resolve => setTimeout(resolve, 1000));
    
    return {
      protocol: 'Uniswap V3',
      protocolIcon: '/images/uniswap-logo.png',
      outputAmount: (parseFloat(params.amount) * 2486.5).toString(),
      gasEstimate: '0.008',
      estimatedTime: 30,
      fee: '0.3%',
      route: [params.fromToken, params.toToken],
      priceImpact: '0.12%',
    };
  }
  
  private async getSushiswapQuote(params: any): Promise<TradeRoute> {
    await new Promise(resolve => setTimeout(resolve, 1200));
    
    return {
      protocol: 'SushiSwap',
      protocolIcon: '/images/sushiswap-logo.png',
      outputAmount: (parseFloat(params.amount) * 2485.2).toString(),
      gasEstimate: '0.012',
      estimatedTime: 45,
      fee: '0.25%',
      route: [params.fromToken, params.toToken],
      priceImpact: '0.15%',
    };
  }
  
  private async getCurveQuote(params: any): Promise<TradeRoute> {
    await new Promise(resolve => setTimeout(resolve, 800));
    
    return {
      protocol: 'Curve Finance',
      protocolIcon: '/images/curve-logo.png',
      outputAmount: (parseFloat(params.amount) * 2484.8).toString(),
      gasEstimate: '0.006',
      estimatedTime: 60,
      fee: '0.04%',
      route: [params.fromToken, params.toToken],
      priceImpact: '0.08%',
    };
  }
  
  async getTokenPrices(tokens: string[]): Promise<PriceData[]> {
    const response = await fetch(`${this.baseURL}/prices`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ tokens }),
    });
    
    if (!response.ok) {
      throw new Error('获取价格数据失败');
    }
    
    return response.json();
  }
  
  async getHistoricalPrices(
    token: string, 
    period: '1H' | '4H' | '1D' | '1W'
  ): Promise<any[]> {
    const response = await fetch(
      `${this.baseURL}/historical-prices?token=${token}&period=${period}`
    );
    
    if (!response.ok) {
      throw new Error('获取历史价格失败');
    }
    
    return response.json();
  }
}

export const priceService = new PriceService();
```

### 6. React Query Hooks

**src/hooks/useQuotes.ts**:
```typescript
import { useQuery } from '@tanstack/react-query';
import { priceService } from '@/services/priceService';
import { useTradeStore } from '@/store/tradeStore';

export const useQuotes = () => {
  const { fromToken, toToken, fromAmount, slippage } = useTradeStore();
  
  return useQuery({
    queryKey: ['quotes', fromToken?.address, toToken?.address, fromAmount, slippage],
    queryFn: () => {
      if (!fromToken || !toToken || !fromAmount || parseFloat(fromAmount) <= 0) {
        return Promise.resolve([]);
      }
      
      return priceService.getQuotes({
        fromToken: fromToken.address,
        toToken: toToken.address,
        amount: fromAmount,
        slippage,
      });
    },
    enabled: !!(fromToken && toToken && fromAmount && parseFloat(fromAmount) > 0),
    refetchInterval: 30000, // 30秒刷新一次
    staleTime: 10000, // 10秒内数据被认为是新鲜的
    retry: 3,
    retryDelay: attemptIndex => Math.min(1000 * 2 ** attemptIndex, 30000),
  });
};
```

### 7. 交易执行Hook

**src/hooks/useSwap.ts**:
```typescript
import { useMutation } from '@tanstack/react-query';
import { useWriteContract, useWaitForTransactionReceipt } from 'wagmi';
import { parseUnits } from 'viem';
import { useTradeStore } from '@/store/tradeStore';
import { toast } from 'react-hot-toast';

export const useSwap = () => {
  const { fromToken, toToken, fromAmount, selectedRoute } = useTradeStore();
  
  const { writeContract, data: hash, isPending } = useWriteContract();
  
  const { isLoading: isConfirming, isSuccess } = useWaitForTransactionReceipt({
    hash,
  });
  
  const swapMutation = useMutation({
    mutationFn: async () => {
      if (!fromToken || !toToken || !fromAmount || !selectedRoute) {
        throw new Error('交易参数不完整');
      }
      
      const amount = parseUnits(fromAmount, fromToken.decimals);
      
      // 根据选择的路径调用相应的合约
      const contractCall = getContractCallForRoute(selectedRoute, {
        fromToken: fromToken.address,
        toToken: toToken.address,
        amount,
      });
      
      return writeContract(contractCall);
    },
    
    onSuccess: () => {
      toast.success('交易已提交，等待确认...');
    },
    
    onError: (error) => {
      console.error('交易失败:', error);
      toast.error(error.message || '交易失败');
    },
  });
  
  // 监听交易确认
  React.useEffect(() => {
    if (isSuccess) {
      toast.success('交易成功完成！');
      // 重置交易状态或刷新余额
    }
  }, [isSuccess]);
  
  return {
    swap: swapMutation.mutate,
    isLoading: isPending || isConfirming || swapMutation.isPending,
    isSuccess,
    hash,
  };
};

function getContractCallForRoute(route: any, params: any) {
  // 根据不同的协议返回不同的合约调用参数
  switch (route.protocol) {
    case 'Uniswap V3':
      return {
        address: '0x...', // Uniswap Router 地址
        abi: uniswapV3RouterABI,
        functionName: 'exactInputSingle',
        args: [params],
      };
    
    case 'SushiSwap':
      return {
        address: '0x...', // SushiSwap Router 地址
        abi: sushiswapRouterABI,
        functionName: 'swapExactTokensForTokens',
        args: [params],
      };
    
    default:
      throw new Error(`不支持的协议: ${route.protocol}`);
  }
}
```

### 8. 主交易面板组件

**src/components/features/TradePanel/TradePanel.tsx**:
```typescript
'use client';

import React, { useEffect } from 'react';
import { ArrowUpDown } from 'lucide-react';
import { Button } from "@/components/ui/button";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Alert, AlertDescription } from "@/components/ui/alert";
import { Badge } from "@/components/ui/badge";
import { TokenSelector } from '@/components/features/TokenSelector';
import { AmountInput } from '@/components/features/AmountInput';
import { SlippageSettings } from '@/components/features/SlippageSettings';
import { RouteDisplay } from '@/components/features/RouteDisplay';
import { useTradeStore } from '@/store/tradeStore';
import { useQuotes } from '@/hooks/useQuotes';
import { useSwap } from '@/hooks/useSwap';
import { useAccount } from 'wagmi';
import { ConnectButton } from '@rainbow-me/rainbowkit';

export const TradePanel: React.FC = () => {
  const {
    fromToken,
    toToken,
    fromAmount,
    toAmount,
    slippage,
    selectedRoute,
    setFromToken,
    setToToken,
    setFromAmount,
    setToAmount,
    setRoutes,
    setSelectedRoute,
    swapTokens,
  } = useTradeStore();
  
  const { isConnected } = useAccount();
  const { data: routes = [], isLoading: isLoadingQuotes } = useQuotes();
  const { swap, isLoading: isSwapping } = useSwap();
  
  // 更新路径数据
  useEffect(() => {
    setRoutes(routes);
    if (routes.length > 0 && !selectedRoute) {
      setSelectedRoute(routes[0]); // 默认选择最优路径
    }
  }, [routes, selectedRoute, setRoutes, setSelectedRoute]);
  
  // 根据选择的路径更新输出金额
  useEffect(() => {
    if (selectedRoute) {
      setToAmount(selectedRoute.outputAmount);
    }
  }, [selectedRoute, setToAmount]);
  
  const canTrade = isConnected && fromToken && toToken && fromAmount && selectedRoute;
  
  return (
    <Card className="w-full max-w-md mx-auto">
      <CardHeader>
        <CardTitle>代币交易</CardTitle>
      </CardHeader>
      <CardContent className="space-y-4">
        {/* 卖出代币 */}
        <div className="space-y-3">
          <TokenSelector
            selectedToken={fromToken}
            onTokenSelect={setFromToken}
            label="卖出"
          />
          
          <AmountInput
            value={fromAmount}
            onChange={setFromAmount}
            token={fromToken}
            placeholder="0.0"
          />
        </div>
        
        {/* 交换按钮 */}
        <div className="flex justify-center">
          <Button
            variant="outline"
            size="icon"
            onClick={swapTokens}
            className="rounded-full"
          >
            <ArrowUpDown className="w-4 h-4" />
          </Button>
        </div>
        
        {/* 买入代币 */}
        <div className="space-y-3">
          <TokenSelector
            selectedToken={toToken}
            onTokenSelect={setToToken}
            label="买入"
          />
          
          <AmountInput
            value={toAmount}
            onChange={() => {}} // 只读
            token={toToken}
            placeholder="0.0"
            readOnly
          />
        </div>
        
        {/* 滑点设置 */}
        <SlippageSettings />
        
        {/* 路径显示 */}
        {routes.length > 0 && (
          <RouteDisplay
            routes={routes}
            selectedRoute={selectedRoute}
            onSelectRoute={setSelectedRoute}
            isLoading={isLoadingQuotes}
          />
        )}
        
        {/* 交易按钮 */}
        {!isConnected ? (
          <ConnectButton.Custom>
            {({ openConnectModal }) => (
              <Button
                onClick={openConnectModal}
                className="w-full"
                size="lg"
              >
                连接钱包
              </Button>
            )}
          </ConnectButton.Custom>
        ) : (
          <Button
            onClick={() => swap()}
            disabled={!canTrade}
            className="w-full"
            size="lg"
          >
            {isSwapping ? '交易中...' : '交易'}
          </Button>
        )}
        
        {/* 交易详情 */}
        {selectedRoute && (
          <Card className="bg-muted/50">
            <CardContent className="pt-4">
              <div className="space-y-2 text-sm">
                <div className="flex justify-between">
                  <span className="text-muted-foreground">Gas费估算</span>
                  <Badge variant="secondary">${selectedRoute.gasEstimate}</Badge>
                </div>
                <div className="flex justify-between">
                  <span className="text-muted-foreground">预计时间</span>
                  <Badge variant="secondary">{selectedRoute.estimatedTime}秒</Badge>
                </div>
                <div className="flex justify-between">
                  <span className="text-muted-foreground">价格影响</span>
                  <Badge variant="outline" className="text-green-600">
                    {selectedRoute.priceImpact}
                  </Badge>
                </div>
                <div className="flex justify-between">
                  <span className="text-muted-foreground">最大滑点</span>
                  <Badge variant="outline">{slippage}%</Badge>
                </div>
              </div>
            </CardContent>
          </Card>
        )}
      </CardContent>
    </Card>
  );
};
```

## 📱 移动端优化

### 1. 响应式布局

**src/components/layout/MobileLayout.tsx**:
```typescript
'use client';

import React from 'react';
import { useMediaQuery } from '@/hooks/useMediaQuery';
import { BottomSheet } from '@/components/ui/BottomSheet';
import { TradePanel } from '@/components/features/TradePanel';

export const MobileLayout: React.FC<{ children: React.ReactNode }> = ({ children }) => {
  const isMobile = useMediaQuery('(max-width: 768px)');
  const [isTradePanelOpen, setIsTradePanelOpen] = React.useState(false);
  
  if (!isMobile) {
    return <>{children}</>;
  }
  
  return (
    <div className="min-h-screen bg-gray-50 dark:bg-gray-900">
      {/* 主内容区域 */}
      <div className="pb-20">
        {children}
      </div>
      
      {/* 底部交易按钮 */}
      <div className="fixed bottom-0 left-0 right-0 p-4 bg-white dark:bg-gray-900 border-t border-gray-200 dark:border-gray-700">
        <button
          onClick={() => setIsTradePanelOpen(true)}
          className="w-full bg-primary-600 text-white py-4 rounded-xl font-semibold text-lg"
        >
          开始交易
        </button>
      </div>
      
      {/* 底部抽屉交易面板 */}
      <BottomSheet
        isOpen={isTradePanelOpen}
        onClose={() => setIsTradePanelOpen(false)}
        title="代币交易"
      >
        <TradePanel />
      </BottomSheet>
    </div>
  );
};
```

### 2. 触摸手势支持

**src/hooks/useSwipeGesture.ts**:
```typescript
import { useRef, useEffect } from 'react';

interface SwipeGestureConfig {
  onSwipeLeft?: () => void;
  onSwipeRight?: () => void;
  onSwipeUp?: () => void;
  onSwipeDown?: () => void;
  threshold?: number;
}

export const useSwipeGesture = (config: SwipeGestureConfig) => {
  const ref = useRef<HTMLElement>(null);
  const startPos = useRef({ x: 0, y: 0 });
  const { threshold = 50 } = config;
  
  useEffect(() => {
    const element = ref.current;
    if (!element) return;
    
    const handleTouchStart = (e: TouchEvent) => {
      const touch = e.touches[0];
      startPos.current = { x: touch.clientX, y: touch.clientY };
    };
    
    const handleTouchEnd = (e: TouchEvent) => {
      const touch = e.changedTouches[0];
      const deltaX = touch.clientX - startPos.current.x;
      const deltaY = touch.clientY - startPos.current.y;
      
      if (Math.abs(deltaX) > Math.abs(deltaY)) {
        // 水平滑动
        if (Math.abs(deltaX) > threshold) {
          if (deltaX > 0) {
            config.onSwipeRight?.();
          } else {
            config.onSwipeLeft?.();
          }
        }
      } else {
        // 垂直滑动
        if (Math.abs(deltaY) > threshold) {
          if (deltaY > 0) {
            config.onSwipeDown?.();
          } else {
            config.onSwipeUp?.();
          }
        }
      }
    };
    
    element.addEventListener('touchstart', handleTouchStart);
    element.addEventListener('touchend', handleTouchEnd);
    
    return () => {
      element.removeEventListener('touchstart', handleTouchStart);
      element.removeEventListener('touchend', handleTouchEnd);
    };
  }, [config, threshold]);
  
  return ref;
};
```

## 🧪 测试实现

### 1. 单元测试

**src/components/ui/Button/Button.test.tsx**:
```typescript
import { render, screen, fireEvent } from '@testing-library/react';
import { Button } from './Button';

describe('Button Component', () => {
  it('renders correctly', () => {
    render(<Button>Click me</Button>);
    expect(screen.getByRole('button')).toBeInTheDocument();
    expect(screen.getByText('Click me')).toBeInTheDocument();
  });
  
  it('handles click events', () => {
    const handleClick = jest.fn();
    render(<Button onClick={handleClick}>Click me</Button>);
    
    fireEvent.click(screen.getByRole('button'));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });
  
  it('shows loading state', () => {
    render(<Button loading>Loading</Button>);
    expect(screen.getByRole('button')).toBeDisabled();
    expect(screen.getByText('Loading')).toBeInTheDocument();
  });
  
  it('applies variant styles correctly', () => {
    render(<Button variant="danger">Delete</Button>);
    const button = screen.getByRole('button');
    expect(button).toHaveClass('bg-danger-600');
  });
});
```

### 2. E2E测试

**tests/e2e/trade-flow.spec.ts**:
```typescript
import { test, expect } from '@playwright/test';

test.describe('Trade Flow', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/');
  });
  
  test('should complete a token swap', async ({ page }) => {
    // 连接钱包
    await page.click('[data-testid="connect-wallet"]');
    await page.click('[data-testid="metamask-option"]');
    
    // 等待钱包连接
    await expect(page.locator('[data-testid="wallet-connected"]')).toBeVisible();
    
    // 选择卖出代币
    await page.click('[data-testid="from-token-selector"]');
    await page.fill('[data-testid="token-search"]', 'ETH');
    await page.click('[data-testid="token-ETH"]');
    
    // 输入金额
    await page.fill('[data-testid="from-amount-input"]', '1.0');
    
    // 选择买入代币
    await page.click('[data-testid="to-token-selector"]');
    await page.click('[data-testid="token-USDC"]');
    
    // 等待报价加载
    await expect(page.locator('[data-testid="routes-loaded"]')).toBeVisible();
    
    // 执行交易
    await page.click('[data-testid="swap-button"]');
    await page.click('[data-testid="confirm-swap"]');
    
    // 验证交易成功
    await expect(page.locator('[data-testid="transaction-success"]')).toBeVisible();
  });
});
```

## 🚀 部署配置

### 1. Vercel部署

**vercel.json**:
```json
{
  "framework": "nextjs",
  "buildCommand": "npm run build",
  "devCommand": "npm run dev",
  "installCommand": "npm install",
  "env": {
    "NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID": "@walletconnect_project_id",
    "NEXT_PUBLIC_API_BASE_URL": "@api_base_url"
  },
  "build": {
    "env": {
      "NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID": "@walletconnect_project_id",
      "NEXT_PUBLIC_API_BASE_URL": "@api_base_url"
    }
  }
}
```

### 2. Docker配置

**Dockerfile**:
```dockerfile
FROM node:18-alpine AS base

# Install dependencies
FROM base AS deps
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm ci

# Build the app
FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

# Production image
FROM base AS runner
WORKDIR /app

ENV NODE_ENV production

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000

ENV PORT 3000

CMD ["node", "server.js"]
```

这个详细的实现指南为你提供了：

1. **完整的项目架构**和文件结构
2. **核心功能的具体代码实现**
3. **现代化的工程实践**（TypeScript、Tailwind、测试等）
4. **性能优化策略**和响应式设计
5. **部署和CI/CD配置**

按照这个指南实现项目，你将获得一个高质量的前端作品，展示你的全栈工程能力！

<function_calls>
<invoke name="todo_write">
<parameter name="merge">true
