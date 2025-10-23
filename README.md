# Nacos Customer Service ⚡

[![Java](https://img.shields.io/badge/Java-21-orange.svg)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.4-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-2023.0.1-blue.svg)](https://spring.io/projects/spring-cloud)
[![Spring Cloud Alibaba](https://img.shields.io/badge/Spring%20Cloud%20Alibaba-2021.0.5.0-red.svg)](https://github.com/alibaba/spring-cloud-alibaba)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 專案介紹

這是一個基於 Spring Cloud Alibaba Nacos 的微服務客戶端示範專案，展示了如何使用 Nacos 作為服務註冊與發現中心。專案實現了一個咖啡訂購系統的客戶端服務，能夠自動發現並調用 waiter-service 服務。

### 核心功能
- **服務註冊**：自動向 Nacos 註冊中心註冊服務
- **服務發現**：動態發現並調用 waiter-service 服務
- **負載均衡**：使用 Spring Cloud LoadBalancer 實現服務調用負載均衡
- **HTTP 客戶端**：自定義 HttpClient 配置，優化連線管理

### 解決的問題
- 微服務架構中的服務發現與註冊
- 服務間通訊的負載均衡
- HTTP 客戶端的效能優化

### 目標使用者
- 微服務架構開發者
- Spring Cloud 學習者
- 需要服務發現解決方案的開發團隊

> 💡 **為什麼選擇 Nacos？**
> - 阿里巴巴開源，中文文檔豐富
> - 支援服務發現、配置管理、服務管理
> - 提供完整的 Web 控制台
> - 支援動態 DNS 服務

### 🎯 專案特色

- **自動服務註冊**：應用啟動時自動向 Nacos 註冊
- **動態服務發現**：實時發現可用的 waiter-service 實例
- **自定義 HTTP 客戶端**：優化的連線池和超時設定
- **完整的錯誤處理**：包含 JSON 反序列化和服務調用錯誤處理

## 技術棧

### 核心框架
- **Spring Boot 3.2.4** - 應用程式框架
- **Spring Cloud 2023.0.1** - 微服務框架
- **Spring Cloud Alibaba 2021.0.5.0** - 阿里巴巴微服務組件
- **Nacos** - 服務註冊與發現中心

### 開發工具與輔助
- **Apache HttpClient 5.x** - HTTP 客戶端
- **Lombok** - 減少樣板程式碼
- **Joda Money** - 貨幣處理
- **Jackson** - JSON 序列化/反序列化

## 專案結構

```
nacos-customer-service/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── tw/fengqing/spring/springbucks/customer/
│   │   │       ├── CustomerServiceApplication.java    # 主應用程式類別
│   │   │       ├── CustomerRunner.java                # 應用程式啟動執行器
│   │   │       ├── model/                             # 資料模型
│   │   │       │   ├── Coffee.java                    # 咖啡實體類別
│   │   │       │   ├── CoffeeOrder.java               # 訂單實體類別
│   │   │       │   ├── NewOrderRequest.java           # 新訂單請求類別
│   │   │       │   └── OrderState.java                # 訂單狀態列舉
│   │   │       └── support/                           # 支援類別
│   │   │           ├── CustomConnectionKeepAliveStrategy.java  # 自定義連線保持策略
│   │   │           ├── MoneyDeserializer.java         # 貨幣反序列化器
│   │   │           └── MoneySerializer.java           # 貨幣序列化器
│   │   └── resources/
│   │       ├── application.properties                 # 應用程式配置
│   │       └── bootstrap.properties                   # 啟動配置
│   └── test/
├── pom.xml                                            # Maven 配置
└── README.md                                          # 專案說明文件
```

## 快速開始

### 前置需求
- **Java 21** 或更高版本
- **Maven 3.6+** 或更高版本
- **Docker** (用於啟動 Nacos 服務)
- **Nacos 服務** (可通過 Docker 快速啟動)

### 安裝與執行

1. **啟動 Nacos 服務：**
```bash
# 使用 Docker 啟動 Nacos
docker run --name nacos-standalone \
  -e MODE=standalone \
  -p 8848:8848 \
  -p 9848:9848 \
  -d nacos/nacos-server:v2.3.0
```

2. **克隆此倉庫：**
```bash
git clone <repository-url>
cd nacos-customer-service
```

3. **編譯專案：**
```bash
mvn clean compile
```

4. **執行應用程式：**
```bash
mvn spring-boot:run
```

或者使用 JAR 檔案：
```bash
mvn clean package -DskipTests
java -jar target/customer-service-0.0.1-SNAPSHOT.jar
```

## 進階說明

### 環境變數
```properties
# Nacos 服務註冊中心地址
spring.cloud.nacos.discovery.server-addr=127.0.0.1:8848

# 應用程式名稱
spring.application.name=customer-service

# 服務端口 (0 表示隨機端口)
server.port=0

# 健康檢查詳細資訊
management.endpoint.health.show-details=always
```

### 設定檔說明
```properties
# application.properties 主要設定
spring.cloud.nacos.discovery.server-addr=127.0.0.1:8848
spring.cloud.nacos.discovery.namespace=public
spring.cloud.nacos.discovery.group=DEFAULT_GROUP

# Spring Cloud LoadBalancer 配置
spring.cloud.loadbalancer.ribbon.enabled=false
spring.cloud.loadbalancer.cache.enabled=true
spring.cloud.loadbalancer.cache.ttl=35s
```

### 重要程式碼區塊說明

#### 1. 自定義 HttpClient 配置
```java
@Bean
public HttpComponentsClientHttpRequestFactory requestFactory() {
    // 建立連線池管理器，設定最大連線數和每路由最大連線數
    PoolingHttpClientConnectionManager connectionManager =
            new PoolingHttpClientConnectionManager();
    connectionManager.setMaxTotal(200);           // 最大總連線數
    connectionManager.setDefaultMaxPerRoute(20);  // 每路由最大連線數

    // 建立自定義 HttpClient，設定連線管理、閒置連線清理等
    HttpClient httpClient = HttpClients.custom()
            .setConnectionManager(connectionManager)
            .evictIdleConnections(TimeValue.ofSeconds(30))  // 30秒後清理閒置連線
            .disableAutomaticRetries()                      // 停用自動重試
            .build();

    return new HttpComponentsClientHttpRequestFactory(httpClient);
}
```

#### 2. 負載均衡 RestTemplate 配置
```java
@LoadBalanced  // 啟用負載均衡功能
@Bean
public RestTemplate restTemplate(RestTemplateBuilder builder) {
    return builder
            .setConnectTimeout(Duration.ofMillis(100))  // 連線超時 100ms
            .setReadTimeout(Duration.ofMillis(500))     // 讀取超時 500ms
            .build();
}
```

#### 3. 服務調用邏輯
```java
private void readMenu() {
    // 使用 ParameterizedTypeReference 處理泛型類型
    ParameterizedTypeReference<List<Coffee>> ptr =
            new ParameterizedTypeReference<List<Coffee>>() {};
    
    // 透過 RestTemplate 調用 waiter-service 的 /coffee/ 端點
    ResponseEntity<List<Coffee>> list = restTemplate
            .exchange("http://waiter-service/coffee/", HttpMethod.GET, null, ptr);
    
    // 輸出咖啡選單
    list.getBody().forEach(c -> log.info("Coffee: {}", c));
}
```

## 參考資源

- [Nacos 官方文件](https://nacos.io/zh-cn/docs/what-is-nacos.html)
- [Spring Cloud Alibaba 官方文件](https://github.com/alibaba/spring-cloud-alibaba)
- [Spring Cloud 官方文件](https://spring.io/projects/spring-cloud)
- [Apache HttpClient 5.x 文件](https://hc.apache.org/httpcomponents-client-5.2.x/)

## 注意事項與最佳實踐

### ⚠️ 重要提醒

| 項目 | 說明 | 建議做法 |
|------|------|----------|
| 服務發現 | Nacos 服務可用性 | 設定適當的重試機制和超時時間 |
| 負載均衡 | 服務實例健康檢查 | 定期檢查服務實例狀態 |
| HTTP 客戶端 | 連線池管理 | 根據實際需求調整連線池大小 |
| JSON 序列化 | 貨幣類型處理 | 使用自定義序列化器處理特殊類型 |

### 🔒 最佳實踐指南

- **服務註冊**：確保應用程式啟動時正確註冊到 Nacos
- **服務發現**：實作適當的錯誤處理和重試機制
- **連線管理**：定期監控 HTTP 客戶端的連線池狀態
- **配置管理**：使用環境變數管理敏感配置資訊

### 常見問題排解

#### 1. 服務發現失敗
```bash
# 檢查 Nacos 服務是否正常運行
curl http://localhost:8848/nacos/v1/ns/instance/list?serviceName=customer-service
```

#### 2. 連線超時
```properties
# 調整連線超時設定
spring.cloud.loadbalancer.cache.ttl=60s
```

#### 3. JSON 反序列化錯誤
確保 `MoneyDeserializer` 和 `MoneySerializer` 正確配置，並使用正確的貨幣單位。

## 授權說明

本專案採用 MIT 授權條款，詳見 LICENSE 檔案。

## 關於我們

我們主要專注在敏捷專案管理、物聯網（IoT）應用開發和領域驅動設計（DDD）。喜歡把先進技術和實務經驗結合，打造好用又靈活的軟體解決方案。

## 聯繫我們

- **FB 粉絲頁**：[風清雲談 | Facebook](https://www.facebook.com/profile.php?id=61576838896062)
- **LinkedIn**：[linkedin.com/in/chu-kuo-lung](https://www.linkedin.com/in/chu-kuo-lung)
- **YouTube 頻道**：[雲談風清 - YouTube](https://www.youtube.com/channel/UCXDqLTdCMiCJ1j8xGRfwEig)
- **風清雲談 部落格**：[風清雲談](https://blog.fengqing.tw/)
- **電子郵件**：[fengqing.tw@gmail.com](mailto:fengqing.tw@gmail.com)

---

**📅 最後更新：2025-08-15**  
**👨‍💻 維護者：風清雲談團隊**



