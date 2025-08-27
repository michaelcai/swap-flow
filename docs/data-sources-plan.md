# 📊 DEX聚合器数据来源方案

## 🎯 数据架构概览

### 数据分层设计

```typescript
// 数据源层级
interface DataArchitecture {
  // 第一层：实时数据源
  realTimeData: {
    priceFeeds: string[];        // 价格数据源
    dexAPIs: string[];          // DEX API接口
    rpcNodes: string[];         // 区块链RPC节点
  };
  
  // 第二层：数据聚合
  aggregationLayer: {
    priceAggregator: Service;   // 价格聚合服务
    routeOptimizer: Service;    // 路径优化服务
    gasOracle: Service;         // Gas价格预言机
  };
  
  // 第三层：缓存层
  cacheLayer: {
    redis: RedisConfig;         // 实时缓存
    localStorage: BrowserCache; // 浏览器缓存
    cdnCache: CDNConfig;        // CDN缓存
  };
}
```

## 🔗 具体数据源配置

### 1. 价格数据源

#### CoinGecko API (免费 + 付费)
```typescript
// src/services/priceProviders/coingecko.ts
export class CoinGeckoProvider {
  private baseURL = 'https://api.coingecko.com/api/v3';
  private apiKey?: string; // Pro版本需要
  
  async getTokenPrices(tokenIds: string[]): Promise<PriceData[]> {
    const response = await fetch(
      `${this.baseURL}/simple/price?ids=${tokenIds.join(',')}&vs_currencies=usd&include_24hr_change=true`,
      {
        headers: this.apiKey ? { 'x-cg-pro-api-key': this.apiKey } : {}
      }
    );
    
    return this.transformResponse(await response.json());
  }
  
  async getHistoricalPrices(tokenId: string, days: number): Promise<ChartData[]> {
    const response = await fetch(
      `${this.baseURL}/coins/${tokenId}/market_chart?vs_currency=usd&days=${days}`
    );
    
    const data = await response.json();
    return data.prices.map(([timestamp, price]: [number, number]) => ({
      timestamp,
      price,
      volume: data.total_volumes.find(([t]: [number, number]) => t === timestamp)?.[1] || 0
    }));
  }
}
```

#### CoinMarketCap API (付费，更稳定)
```typescript
// src/services/priceProviders/coinmarketcap.ts
export class CoinMarketCapProvider {
  private baseURL = 'https://pro-api.coinmarketcap.com/v1';
  private apiKey: string;
  
  constructor(apiKey: string) {
    this.apiKey = apiKey;
  }
  
  async getTokenPrices(symbols: string[]): Promise<PriceData[]> {
    const response = await fetch(
      `${this.baseURL}/cryptocurrency/quotes/latest?symbol=${symbols.join(',')}`,
      {
        headers: {
          'X-CMC_PRO_API_KEY': this.apiKey,
          'Accept': 'application/json'
        }
      }
    );
    
    return this.transformResponse(await response.json());
  }
}
```

### 2. DEX路径数据源

#### 1inch API (最全面的聚合器)
```typescript
// src/services/dexProviders/oneinch.ts
export class OneInchProvider {
  private baseURL = 'https://api.1inch.dev/swap/v5.2';
  private apiKey: string;
  
  constructor(apiKey: string) {
    this.apiKey = apiKey;
  }
  
  async getQuote(params: QuoteParams): Promise<TradeRoute> {
    const searchParams = new URLSearchParams({
      src: params.fromToken,
      dst: params.toToken,
      amount: params.amount,
      includeProtocols: 'true',
      includeGas: 'true'
    });
    
    const response = await fetch(
      `${this.baseURL}/${params.chainId}/quote?${searchParams}`,
      {
        headers: {
          'Authorization': `Bearer ${this.apiKey}`
        }
      }
    );
    
    const data = await response.json();
    return this.transformToTradeRoute(data);
  }
  
  async getSwapTransaction(params: SwapParams): Promise<TransactionData> {
    const response = await fetch(
      `${this.baseURL}/${params.chainId}/swap`,
      {
        method: 'POST',
        headers: {
          'Authorization': `Bearer ${this.apiKey}`,
          'Content-Type': 'application/json'
        },
        body: JSON.stringify(params)
      }
    );
    
    return response.json();
  }
}
```

#### Paraswap API (另一个优秀的聚合器)
```typescript
// src/services/dexProviders/paraswap.ts
export class ParaswapProvider {
  private baseURL = 'https://apiv5.paraswap.io';
  
  async getQuote(params: QuoteParams): Promise<TradeRoute> {
    const response = await fetch(
      `${this.baseURL}/prices?srcToken=${params.fromToken}&destToken=${params.toToken}&amount=${params.amount}&srcDecimals=${params.fromDecimals}&destDecimals=${params.toDecimals}&network=${params.chainId}`
    );
    
    const data = await response.json();
    return this.transformToTradeRoute(data);
  }
}
```

#### 直接DEX API集成
```typescript
// src/services/dexProviders/uniswap.ts
export class UniswapProvider {
  private subgraphURL = 'https://api.thegraph.com/subgraphs/name/uniswap/uniswap-v3';
  
  async getPoolData(token0: string, token1: string): Promise<PoolData> {
    const query = `
      query GetPool($token0: String!, $token1: String!) {
        pools(
          where: {
            token0: $token0,
            token1: $token1
          }
          orderBy: totalValueLockedUSD
          orderDirection: desc
          first: 1
        ) {
          id
          feeTier
          sqrtPrice
          liquidity
          token0Price
          token1Price
          volumeUSD
        }
      }
    `;
    
    const response = await fetch(this.subgraphURL, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ query, variables: { token0, token1 } })
    });
    
    return response.json();
  }
}
```

### 3. 代币列表数据源

#### 官方代币列表
```typescript
// src/services/tokenProviders/tokenLists.ts
export class TokenListProvider {
  private tokenLists = {
    uniswap: 'https://tokens.uniswap.org',
    coingecko: 'https://tokens.coingecko.com/uniswap/all.json',
    compound: 'https://raw.githubusercontent.com/compound-finance/token-list/master/compound.tokenlist.json'
  };
  
  async getTokenList(source: keyof typeof this.tokenLists): Promise<Token[]> {
    const response = await fetch(this.tokenLists[source]);
    const data = await response.json();
    
    return data.tokens.map(this.transformToken);
  }
  
  async getAggregatedTokenList(): Promise<Token[]> {
    const lists = await Promise.all([
      this.getTokenList('uniswap'),
      this.getTokenList('coingecko'),
      this.getTokenList('compound')
    ]);
    
    // 去重并合并
    return this.deduplicateTokens(lists.flat());
  }
}
```

### 4. 区块链数据源

#### RPC节点配置
```typescript
// src/config/rpcConfig.ts
export const RPC_CONFIG = {
  mainnet: {
    primary: process.env.NEXT_PUBLIC_ALCHEMY_MAINNET_URL,
    fallbacks: [
      process.env.NEXT_PUBLIC_INFURA_MAINNET_URL,
      'https://eth-mainnet.public.blastapi.io',
      'https://ethereum.publicnode.com'
    ]
  },
  polygon: {
    primary: process.env.NEXT_PUBLIC_ALCHEMY_POLYGON_URL,
    fallbacks: [
      'https://polygon-rpc.com',
      'https://rpc-mainnet.matic.network'
    ]
  },
  arbitrum: {
    primary: process.env.NEXT_PUBLIC_ALCHEMY_ARBITRUM_URL,
    fallbacks: [
      'https://arb1.arbitrum.io/rpc',
      'https://arbitrum.public.blastapi.io'
    ]
  }
};

// RPC轮询和故障转移
export class RPCManager {
  private currentIndex = 0;
  
  async makeRequest(chainId: number, method: string, params: any[]) {
    const config = this.getRPCConfig(chainId);
    const urls = [config.primary, ...config.fallbacks];
    
    for (let i = 0; i < urls.length; i++) {
      try {
        const response = await fetch(urls[i], {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({
            jsonrpc: '2.0',
            method,
            params,
            id: Date.now()
          })
        });
        
        if (response.ok) {
          return await response.json();
        }
      } catch (error) {
        console.warn(`RPC ${urls[i]} failed:`, error);
        continue;
      }
    }
    
    throw new Error('All RPC endpoints failed');
  }
}
```

## 🔄 数据聚合服务

### 中央数据管理器
```typescript
// src/services/dataManager.ts
export class DataManager {
  private priceProviders: PriceProvider[];
  private dexProviders: DEXProvider[];
  private cache: CacheManager;
  
  constructor() {
    this.priceProviders = [
      new CoinGeckoProvider(),
      new CoinMarketCapProvider(process.env.CMC_API_KEY!),
    ];
    
    this.dexProviders = [
      new OneInchProvider(process.env.ONEINCH_API_KEY!),
      new ParaswapProvider(),
      new UniswapProvider(),
    ];
    
    this.cache = new CacheManager();
  }
  
  async getAggregatedQuotes(params: QuoteParams): Promise<TradeRoute[]> {
    const cacheKey = this.generateCacheKey(params);
    
    // 检查缓存
    const cached = await this.cache.get(cacheKey);
    if (cached && !this.isCacheExpired(cached)) {
      return cached.data;
    }
    
    // 并行获取所有报价
    const quotePromises = this.dexProviders.map(provider => 
      provider.getQuote(params).catch(error => {
        console.warn(`Provider ${provider.name} failed:`, error);
        return null;
      })
    );
    
    const quotes = (await Promise.all(quotePromises))
      .filter(quote => quote !== null)
      .sort((a, b) => parseFloat(b.outputAmount) - parseFloat(a.outputAmount));
    
    // 缓存结果
    await this.cache.set(cacheKey, {
      data: quotes,
      timestamp: Date.now(),
      ttl: 30000 // 30秒
    });
    
    return quotes;
  }
  
  async getTokenPrices(tokens: string[]): Promise<PriceData[]> {
    // 尝试多个价格源，取平均值或最可靠的
    const priceResults = await Promise.allSettled(
      this.priceProviders.map(provider => provider.getTokenPrices(tokens))
    );
    
    // 合并和验证价格数据
    return this.mergePriceData(priceResults);
  }
}
```

### 实时数据更新
```typescript
// src/services/realTimeUpdater.ts
export class RealTimeUpdater {
  private websocketConnections: Map<string, WebSocket> = new Map();
  private eventEmitter = new EventTarget();
  
  connectToPriceFeeds() {
    // CoinGecko WebSocket (Pro版本)
    this.connectToCoinGeckoWS();
    
    // Binance WebSocket (免费，但只有部分代币)
    this.connectToBinanceWS();
  }
  
  private connectToCoinGeckoWS() {
    const ws = new WebSocket('wss://streaming.coingecko.com/ws');
    
    ws.onopen = () => {
      ws.send(JSON.stringify({
        type: 'subscribe',
        channels: ['price_updates'],
        coins: ['ethereum', 'bitcoin', 'usd-coin']
      }));
    };
    
    ws.onmessage = (event) => {
      const data = JSON.parse(event.data);
      this.eventEmitter.dispatchEvent(
        new CustomEvent('priceUpdate', { detail: data })
      );
    };
    
    this.websocketConnections.set('coingecko', ws);
  }
  
  subscribeToPriceUpdates(callback: (data: PriceUpdate) => void) {
    this.eventEmitter.addEventListener('priceUpdate', (event: any) => {
      callback(event.detail);
    });
  }
}
```

## 💾 数据缓存策略

### 多层缓存架构
```typescript
// src/services/cacheManager.ts
export class CacheManager {
  private memoryCache = new Map<string, CacheItem>();
  private maxMemorySize = 100; // 最多缓存100个项目
  
  async get(key: string): Promise<CacheItem | null> {
    // 1. 检查内存缓存
    const memoryItem = this.memoryCache.get(key);
    if (memoryItem && !this.isExpired(memoryItem)) {
      return memoryItem;
    }
    
    // 2. 检查localStorage
    const localItem = this.getFromLocalStorage(key);
    if (localItem && !this.isExpired(localItem)) {
      // 回写到内存缓存
      this.memoryCache.set(key, localItem);
      return localItem;
    }
    
    return null;
  }
  
  async set(key: string, data: any, ttl: number) {
    const item: CacheItem = {
      data,
      timestamp: Date.now(),
      ttl
    };
    
    // 存储到内存
    this.setMemoryCache(key, item);
    
    // 存储到localStorage (持久化)
    this.setLocalStorage(key, item);
  }
  
  private setMemoryCache(key: string, item: CacheItem) {
    if (this.memoryCache.size >= this.maxMemorySize) {
      // LRU淘汰策略
      const firstKey = this.memoryCache.keys().next().value;
      this.memoryCache.delete(firstKey);
    }
    
    this.memoryCache.set(key, item);
  }
}
```

## 🚀 开发环境数据Mock

### Mock数据服务
```typescript
// src/services/mockDataService.ts
export class MockDataService {
  private static instance: MockDataService;
  
  static getInstance() {
    if (!this.instance) {
      this.instance = new MockDataService();
    }
    return this.instance;
  }
  
  async getMockQuotes(params: QuoteParams): Promise<TradeRoute[]> {
    // 模拟网络延迟
    await new Promise(resolve => setTimeout(resolve, 1000 + Math.random() * 1000));
    
    const baseAmount = parseFloat(params.amount);
    const mockRoutes: TradeRoute[] = [
      {
        protocol: 'Uniswap V3',
        protocolIcon: '/icons/uniswap.png',
        outputAmount: (baseAmount * 2486.5 * (1 + Math.random() * 0.01)).toFixed(6),
        gasEstimate: (0.008 + Math.random() * 0.004).toFixed(6),
        estimatedTime: 30 + Math.floor(Math.random() * 20),
        fee: '0.3%',
        route: [params.fromToken, params.toToken],
        priceImpact: (0.1 + Math.random() * 0.2).toFixed(2) + '%',
      },
      {
        protocol: 'SushiSwap',
        protocolIcon: '/icons/sushiswap.png',
        outputAmount: (baseAmount * 2485.2 * (1 + Math.random() * 0.01)).toFixed(6),
        gasEstimate: (0.012 + Math.random() * 0.005).toFixed(6),
        estimatedTime: 45 + Math.floor(Math.random() * 30),
        fee: '0.25%',
        route: [params.fromToken, params.toToken],
        priceImpact: (0.15 + Math.random() * 0.25).toFixed(2) + '%',
      },
      {
        protocol: 'Curve Finance',
        protocolIcon: '/icons/curve.png',
        outputAmount: (baseAmount * 2484.8 * (1 + Math.random() * 0.01)).toFixed(6),
        gasEstimate: (0.006 + Math.random() * 0.003).toFixed(6),
        estimatedTime: 60 + Math.floor(Math.random() * 40),
        fee: '0.04%',
        route: [params.fromToken, params.toToken],
        priceImpact: (0.08 + Math.random() * 0.15).toFixed(2) + '%',
      }
    ];
    
    return mockRoutes.sort((a, b) => parseFloat(b.outputAmount) - parseFloat(a.outputAmount));
  }
  
  generateMockChartData(period: string): ChartData[] {
    const points = period === '1H' ? 60 : period === '4H' ? 240 : period === '1D' ? 1440 : 10080;
    const basePrice = 2486.5;
    const data: ChartData[] = [];
    
    let currentPrice = basePrice;
    const now = Date.now();
    
    for (let i = 0; i < points; i++) {
      const timestamp = now - (points - i) * 60000; // 每分钟一个点
      const change = (Math.random() - 0.5) * 20; // ±10的随机变化
      currentPrice += change;
      
      data.push({
        timestamp,
        price: currentPrice,
        volume: Math.random() * 1000000,
        high: currentPrice + Math.random() * 10,
        low: currentPrice - Math.random() * 10,
        open: i === 0 ? basePrice : data[i-1].price,
        close: currentPrice
      });
    }
    
    return data;
  }
}
```

## 🔧 环境配置

### 环境变量配置
```typescript
// .env.local
# 价格数据源
NEXT_PUBLIC_COINGECKO_API_KEY=your_coingecko_api_key
NEXT_PUBLIC_CMC_API_KEY=your_coinmarketcap_api_key

# DEX聚合器
NEXT_PUBLIC_ONEINCH_API_KEY=your_1inch_api_key
NEXT_PUBLIC_PARASWAP_API_URL=https://apiv5.paraswap.io

# 区块链RPC
NEXT_PUBLIC_ALCHEMY_MAINNET_URL=https://eth-mainnet.g.alchemy.com/v2/your_key
NEXT_PUBLIC_ALCHEMY_POLYGON_URL=https://polygon-mainnet.g.alchemy.com/v2/your_key
NEXT_PUBLIC_ALCHEMY_ARBITRUM_URL=https://arb-mainnet.g.alchemy.com/v2/your_key

# 开发模式
NEXT_PUBLIC_USE_MOCK_DATA=true # 开发时使用mock数据
```

### 数据源选择配置
```typescript
// src/config/dataConfig.ts
export const DATA_CONFIG = {
  development: {
    useMockData: true,
    priceUpdateInterval: 5000, // 5秒更新
    cacheStrategy: 'memory-only'
  },
  
  production: {
    useMockData: false,
    priceUpdateInterval: 30000, // 30秒更新
    cacheStrategy: 'multi-layer',
    
    dataSources: {
      prices: ['coingecko', 'coinmarketcap'],
      dex: ['oneinch', 'paraswap'],
      fallbackToMock: true // API失败时回退到mock
    }
  }
};
```

## 📊 数据来源总结

### 免费方案 (适合开发和展示)
- **价格数据**: CoinGecko免费API + Binance WebSocket
- **DEX数据**: Paraswap API + Uniswap Subgraph
- **代币列表**: 官方开源代币列表
- **RPC**: 公共RPC节点

### 付费方案 (适合生产环境)
- **价格数据**: CoinGecko Pro + CoinMarketCap Pro
- **DEX数据**: 1inch API + Paraswap Pro
- **区块链数据**: Alchemy + Infura
- **实时数据**: WebSocket订阅

### 混合方案 (推荐用于项目演示)
- **主要数据**: 免费API + Mock数据
- **实时更新**: 模拟WebSocket
- **缓存优化**: 多层缓存减少API调用
- **故障转移**: API失败时使用本地Mock

这样的数据架构既能保证项目的完整性，又能控制开发成本，同时为生产环境预留了升级空间！
