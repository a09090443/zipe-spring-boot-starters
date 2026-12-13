---
id: architecture
title: 架構與開發指南
sidebar_position: 5
---

# 架構與開發指南

本文件面向需要維護、擴充或深入理解 `logon-spring-boot-starter` 的開發人員，涵蓋完整的套件結構、核心類別設計、請求協作流程、自動配置原理，以及實作擴充時的步驟與陷阱。

---

## 1. 模組定位與設計理念

### 定位

`logon-spring-boot-starter` 是一個 **Spring Boot Auto-Configuration 模組**，目的是讓業務系統只需引入依賴並撰寫少量 YAML，即可獲得完整的表單登入、LDAP 驗證或自訂驗證能力，無需手動配置 `SecurityFilterChain`。

### 設計理念

| 理念 | 說明 |
|---|---|
| **開箱即用** | 引入依賴後，模組無條件啟動 Spring Security 過濾鏈，預設開啟基本表單登入（BASIC 模式） |
| **策略模式切換驗證** | 透過 `security.verification-type`（`basic` / `ldap` / `custom`）在不修改程式碼的前提下切換驗證機制 |
| **骨架 + 擴充** | `CommonLoginProcess` 提供統一的 `authenticate()` 骨架（含 ADMIN 動態密碼），子類別只需覆寫 `verifyNormalUser()` |
| **回呼介面分離** | 登入稽核邏輯透過 `CustomLogonLogRecord` 介面解耦，業務專案自行實作，不污染 Starter 核心 |
| **Bean 覆寫友善** | 所有 `@Bean` 方法（含 `filterChain`）均標註 `@ConditionalOnMissingBean`，業務專案只要宣告同型別 Bean 即可覆寫任何預設實作，**不再依賴 `spring.main.allow-bean-definition-overriding`** |

### 限制與取捨

- `SecurityConfiguration` 上的類別層級**無任何 `@ConditionalOnXxx` 條件**：只要引入依賴，`SecurityConfiguration` 無條件生效。但各 `@Bean` 方法皆標註 `@ConditionalOnMissingBean`，業務專案宣告同型別 Bean（含整鏈覆寫 `SecurityFilterChain`）即可取代預設實作，不會衝突。
- BASIC 模式的 `BasicUserServiceImpl` 讀取 `security.basic.users` 作為帳號來源（支援明文與 `{bcrypt}` 預雜湊密碼、各帶權限）；**未設定 `users` 時 fallback 回內建的 `admin/admin`**（hardcoded，僅適合開發測試）。生產環境請以 `security.basic.users` 設定、覆寫此 Bean，或切換至 CUSTOM 模式。
- JWT 是與 `verification-type`（憑證來源）**正交的登入後狀態策略**，由 `security.jwt.enabled` 控制，而非第四種 verification-type。啟用時採用**獨立的 `jwtSecurityFilterChain`**（`@ConditionalOnProperty(security.jwt.enabled=true)`），先行註冊使預設 `filterChain` 的 `@ConditionalOnMissingBean(SecurityFilterChain.class)` 自動退讓，兩者不會同時存在。**登入驗帳密重用 `verification-type` 的 provider 選擇邏輯**（`resolveAuthenticationProvider`），故 LDAP/CUSTOM + JWT 皆可；唯每次請求查權限用的 `UserDetailsService` 預設為 BASIC 的 `BasicUserServiceImpl`，LDAP/CUSTOM + JWT 時須覆寫之。

---

## 2. 套件結構

```
logon-spring-boot-starter/
├── pom.xml
└── src/main/
    ├── java/com/zipe/
    │   ├── Application.java                          # 模組本身的 Spring Boot 啟動入口（僅供模組獨立開發 / 測試用）
    │   ├── autoconfiguration/
    │   │   └── SecurityConfiguration.java            # @AutoConfiguration 唯一入口，配置 SecurityFilterChain、所有 Handler 與 AuthenticationProvider
    │   ├── base/service/
    │   │   └── SecurityBaseService.java              # 業務 Service 繼承的基底類別，封裝從 HttpSession 取出 SysUserVO 的邏輯
    │   ├── config/
    │   │   ├── LdapPropertyConfig.java               # @ConfigurationProperties(prefix="security.ldap")，LDAP 連線屬性
    │   │   ├── BasicUserPropertyConfig.java          # security.basic 子屬性，持有可自訂的 BASIC 使用者清單
    │   │   ├── BasicUser.java                        # 單一 BASIC 使用者（username / password / authorities）
    │   │   ├── SecurityInitializer.java              # 繼承 AbstractSecurityWebApplicationInitializer，傳統 WAR 部署時確保 Security Filter 正確初始化
    │   │   └── SecurityPropertyConfig.java           # @ConfigurationProperties(prefix="security")，所有 Security 主屬性（含巢狀 LdapPropertyConfig / BasicUserPropertyConfig）
    │   ├── enums/
    │   │   ├── UserEnum.java                         # 特殊使用者類型（SYSTEM / ADMIN），ADMIN 具動態密碼特權
    │   │   └── VerificationTypeEnum.java             # 驗證模式（BASIC / LDAP / CUSTOM），提供大小寫不敏感的 getEnum() 解析
    │   ├── exception/
    │   │   ├── LdapException.java                    # LDAP 連線失敗時拋出，繼承 AuthenticationException
    │   │   └── UserNotActivatedException.java        # 帳號未啟用時拋出，繼承 AuthenticationException（目前保留備用）
    │   ├── handler/
    │   │   ├── LoginFailureHandler.java              # 登入失敗處理器，分類日誌並回呼 CustomLogonLogRecord
    │   │   ├── LoginSuccessHandler.java              # 登入成功處理器，擷取 IP 並回呼 CustomLogonLogRecord
    │   │   └── LogoutSuccessHandler.java             # 登出成功處理器，清理 Session 並回呼 CustomLogonLogRecord
    │   ├── jwt/                                      # JWT 無狀態登入（security.jwt.enabled=true 時生效，與 verification-type 正交）
    │   │   ├── JwtProperties.java                    # @ConfigurationProperties(prefix="security.jwt")，演算法 / 金鑰 / token 設定
    │   │   ├── JwtTokenProvider.java                 # JWT 簽發與驗證核心，依 algorithm 選 HS256 / RS256
    │   │   ├── JwtAuthenticationFilter.java          # OncePerRequestFilter，解析 Bearer token 查權限寫入 SecurityContext
    │   │   ├── JwtLoginController.java               # 內建登入端點 @PostMapping(${security.jwt.login-uri})，委派 AuthenticationManager
    │   │   └── vo/
    │   │       ├── JwtLoginRequest.java              # 登入請求 DTO（username / password）
    │   │       └── JwtLoginResponse.java             # 登入回應 DTO（token / tokenType）
    │   ├── model/
    │   │   └── LdapUser.java                         # LDAP 驗證後的資料傳輸物件（userId / name / email / ldapDn / isEnabled）
    │   ├── service/
    │   │   ├── BasicUserServiceImpl.java             # 實作 UserDetailsService，讀 security.basic.users 自訂帳號，未設定時 fallback 回 admin/admin
    │   │   ├── CommonLoginProcess.java               # 抽象類別，實作 AuthenticationProvider，統一 authenticate() 並提供 ADMIN 動態密碼機制
    │   │   ├── CustomLogonLogRecord.java             # 登入稽核回呼介面，業務專案實作後由三個 Handler 呼叫
    │   │   └── LdapUserDetailsService.java           # 繼承 CommonLoginProcess，實作 verifyNormalUser()，與 AD/LDAP 互動
    │   ├── util/
    │   │   └── UserInfoUtil.java                     # 靜態工具，從 SecurityContextHolder 取出當前登入者 userId
    │   └── vo/
    │       └── SysUserVO.java                        # 儲存於 HttpSession 的使用者 VO（userId / loginTime），實作 Serializable
    └── resources/
        ├── application.yml                           # 模組內建預設屬性（LDAP 範例值與 security.* 所有屬性預設值）
        └── META-INF/spring/
            └── org.springframework.boot.autoconfigure.AutoConfiguration.imports  # 單行：com.zipe.autoconfiguration.SecurityConfiguration
```

### 套件職責摘要

| 套件 | 職責 |
|---|---|
| `autoconfiguration` | Spring Boot Auto-Configuration 的唯一對外入口 |
| `base/service` | 業務層基底，封裝 Session 存取，子類別呼叫 `fetchLoginUser()` 取得當前 VO |
| `config` | 屬性綁定（`@ConfigurationProperties`）與 WAR 容器初始化支援 |
| `enums` | 驗證模式常數與特殊使用者類型常數，供 `SecurityConfiguration` 與 `CommonLoginProcess` 參照 |
| `exception` | 自訂 `AuthenticationException` 子類別，使 Spring Security 能辨識並路由至正確的失敗處理器 |
| `handler` | 三個登入生命週期 Handler，負責日誌輸出、IP 記錄、Session 清理與稽核回呼 |
| `jwt`（含 `jwt.vo`） | JWT 無狀態登入：屬性綁定、token 簽驗、驗證過濾器、登入端點與請求 / 回應 DTO |
| `model` | LDAP 查詢結果的 POJO |
| `service` | 核心驗證邏輯：`AuthenticationProvider` 抽象骨架、LDAP 實作、BASIC fallback、稽核介面 |
| `util` | `SecurityContextHolder` 存取工具 |
| `vo` | Session 中儲存的使用者資料結構 |

---

## 3. 核心類別詳解

### 3.1 SecurityConfiguration（`autoconfiguration` 套件）

**職責：** 模組唯一的 `@AutoConfiguration` 類別，統籌配置 `SecurityFilterChain`、Handler Bean 與 `AuthenticationProvider`。

**關鍵方法：**

| 方法 | 說明 |
|---|---|
| `filterChain(HttpSecurity, BasicUserServiceImpl, LdapUserDetailsService, PasswordEncoder, SessionRegistry, LoginSuccessHandler, LoginFailureHandler, LogoutSuccessHandler)` | 標註 `@ConditionalOnMissingBean(SecurityFilterChain.class)`，可被業務專案整鏈覆寫。依 `security.login-uri` 是否有值，分派至 `customLoginConfigure()` 或 `basicLoginConfigure()`。Handler、`SessionRegistry`、`PasswordEncoder` 等相依**以方法參數注入容器 Bean**（含使用者覆寫版），不再以 `this.xxx()` 直接 new |
| `basicLoginConfigure(...)` | 使用 Spring Security 預設登入頁；Session 策略 Stateful，最多 2 個並行 Session。授權規則以 `dispatcherTypeMatchers(FORWARD, ERROR).permitAll()` 起手，**放行 `FORWARD`（JSP / view render）與 `ERROR`（錯誤頁派發）兩種 dispatcher type**，再接 `allow-uris` 放行與 `anyRequest().authenticated()`（詳見[維護注意事項](#7-維護注意事項與常見陷阱)）。登出路徑取自 `security.logout-uri`（預設 `/logout`，**不可與表單登入處理路徑 `/login` 相同**，否則 LogoutFilter 會搶先攔截登入）。Handler 與 `SessionRegistry` 由 `filterChain` 透過參數傳入 |
| `customLoginConfigure(...)` | 指定自訂 `loginPage(loginUri)`；Session 策略 STATELESS，最多 2 個並行 Session（詳見[維護注意事項](#7-維護注意事項與常見陷阱)）。授權規則同樣以 `dispatcherTypeMatchers(FORWARD, ERROR).permitAll()` 起手。登出路徑同取自 `security.logout-uri`。Handler 與 `SessionRegistry` 由 `filterChain` 透過參數傳入 |
| `authenticationProvider(HttpSecurity, BasicUserServiceImpl, LdapUserDetailsService, PasswordEncoder)` | 套用 frame-options / csrf 後，呼叫 `resolveAuthenticationProvider(...)` 取得對應 provider，以 `ProviderManager` 包成本 chain 的 `AuthenticationManager` 並透過 `http.authenticationManager(...)` **明確指定**。確保表單登入與 HTTP Basic 一致採用此 provider；避免容器存在多個 `AuthenticationProvider` Bean（如 CUSTOM provider 與 `ldapUserDetailsService`）時，Spring Boot 放棄組裝全域 `AuthenticationManager`、使 HTTP Basic 落到預設 `DaoAuthenticationProvider` |
| `resolveAuthenticationProvider(BasicUserServiceImpl, LdapUserDetailsService, PasswordEncoder)` | 依 `VerificationTypeEnum` 回傳 provider：`LDAP` 回傳 `LdapUserDetailsService`；`CUSTOM` 從 ApplicationContext 取指定 Bean；`BASIC`（預設 / null）以 `BasicUserServiceImpl` + `PasswordEncoder` 組 `DaoAuthenticationProvider`。**同時供表單登入與 JWT 的 `AuthenticationManager` 重用**，確保兩種狀態策略憑證來源一致 |
| `switchSecurity()` | `security.enable=false` 時回傳 `["/**"]`（全路徑放行）；否則回傳 `allow-uris` 切分後的陣列 |
| `passwordEncoder()` | `@Bean @ConditionalOnMissingBean`，回傳 `PasswordEncoderFactories.createDelegatingPasswordEncoder()`（委派式編碼器，依 `{id}` 前綴比對、以 BCrypt 編碼新密碼） |
| `sessionRegistry()` | `@Bean @ConditionalOnMissingBean`，回傳 `SessionRegistryImpl`，供並行 Session 控制使用 |

**注冊的 Bean 清單：**

> 下列所有 `@Bean` 方法均標註 `@ConditionalOnMissingBean`，業務專案宣告同型別 Bean 即可覆寫，無需 `spring.main.allow-bean-definition-overriding`。

| Bean 名稱 | 型別 | 覆寫條件 | 說明 |
|---|---|---|---|
| `filterChain` | `SecurityFilterChain` | `@ConditionalOnMissingBean(SecurityFilterChain.class)` | 主過濾鏈；進階使用者可宣告自己的 `SecurityFilterChain` Bean 整鏈覆寫 |
| `passwordEncoder` | `PasswordEncoder` | `@ConditionalOnMissingBean` | 委派式密碼編碼器（`DelegatingPasswordEncoder`，依 `{id}` 前綴比對、以 BCrypt 編碼新密碼，相容既有 BCrypt 雜湊）；覆寫後會經參數注入傳遞給 `basicUserServiceImpl` / `ldapUserDetailsService` 及 BASIC 模式的 `DaoAuthenticationProvider` |
| `basicUserServiceImpl` | `BasicUserServiceImpl` | `@ConditionalOnMissingBean` | BASIC 模式 UserDetailsService；以參數注入 `PasswordEncoder`，並讀取 `security.basic.users`（未設定時 fallback 回 `admin/admin`） |
| `ldapUserDetailsService` | `LdapUserDetailsService` | `@ConditionalOnMissingBean` | LDAP 模式 AuthenticationProvider（無論驗證類型均建立），以參數注入 `PasswordEncoder` |
| `sessionRegistry` | `SessionRegistry` | `@ConditionalOnMissingBean` | Session 並行控制登錄 |
| `loginSuccessHandler` | `LoginSuccessHandler` | `@ConditionalOnMissingBean` | 登入成功處理器 |
| `loginFailureHandler` | `LoginFailureHandler` | `@ConditionalOnMissingBean` | 登入失敗處理器 |
| `logoutSuccessHandler` | `LogoutSuccessHandler` | `@ConditionalOnMissingBean` | 登出成功處理器 |

**JWT 專屬 Bean（僅 `@ConditionalOnProperty(security.jwt.enabled=true)` 時建立）：**

> 下列 Bean 僅在 `security.jwt.enabled=true` 時生效（與 verification-type 正交），且皆標註 `@ConditionalOnMissingBean`，業務專案可覆寫。

| Bean 名稱 | 型別 | 條件 | 說明 |
|---|---|---|---|
| `jwtSecurityFilterChain` | `SecurityFilterChain` | `@ConditionalOnProperty(jwt.enabled)` | JWT 無狀態過濾鏈：授權規則以 `dispatcherTypeMatchers(FORWARD, ERROR).permitAll()` 起手，停用 CSRF、`STATELESS` session、401 entry point，並於 `UsernamePasswordAuthenticationFilter` 前插入 `JwtAuthenticationFilter`。**先於預設 `filterChain` 註冊，使其 `@ConditionalOnMissingBean(SecurityFilterChain.class)` 自動退讓** |
| `jwtTokenProvider` | `JwtTokenProvider` | `@ConditionalOnProperty(jwt.enabled)` + missing | token 簽發 / 驗證核心，由 Spring 觸發 `@PostConstruct init()` |
| `jwtAuthenticationFilter` | `JwtAuthenticationFilter` | `@ConditionalOnProperty(jwt.enabled)` + missing | 以具體型別注入 `BasicUserServiceImpl` 作為查權限的 `UserDetailsService`（預設；LDAP/CUSTOM + JWT 須覆寫），避免多個 `UserDetailsService` Bean 歧義 |
| `jwtAuthenticationManager` | `AuthenticationManager` | `@ConditionalOnProperty(jwt.enabled)` + missing | 以 `resolveAuthenticationProvider(...)` 依 `verification-type` 取得 provider 後組成 `ProviderManager`，登入驗帳密因此與表單登入一致（BASIC/LDAP/CUSTOM） |
| `jwtLoginController` | `JwtLoginController` | `@ConditionalOnProperty(jwt.enabled)` + missing | 內建登入端點 |

> JWT 啟用時不套用 `basicLoginConfigure` / `customLoginConfigure` 與三個登入 Handler；登入改走 `JwtLoginController`（仍依 verification-type 驗帳密），並以 `JwtAuthenticationFilter` 取代表單登入流程。

---

### 3.2 SecurityPropertyConfig 與 LdapPropertyConfig（`config` 套件）

**SecurityPropertyConfig（prefix: `security`）：**

| 屬性鍵 | 型別 | 預設值 | 說明 |
|---|---|---|---|
| `enable` | Boolean | `true` | 安全控制總開關；`false` 時全路徑放行 |
| `verification-type` | String | `basic` | 驗證模式：`basic` / `ldap` / `custom` |
| `record-log-enable` | Boolean | `false` | 是否回呼 `CustomLogonLogRecord` |
| `custom-record-log-bean` | String | 無 | `record-log-enable=true` 時必填，指定稽核 Bean 名稱 |
| `allow-uris` | String | 無 | 逗號分隔的免驗證路徑，如 `/static/**,/public/**` |
| `login-uri` | String | 無 | 自訂登入頁路徑；設定此值則採用 `customLoginConfigure` |
| `login-success-uri` | String | `/` | 登入成功後的導向路徑 |
| `login-failure-uri` | String | `/error` | 登入失敗後的導向路徑（redirect，非 forward；搭配預設登入頁設 `/login`，勿用 `/login?error`，見注意 7） |
| `custom-bean-name` | String | 無 | `verification-type=custom` 時必填，指定 AuthenticationProvider Bean 名稱 |
| `csrf-enabled` | Boolean | `true` | CSRF 保護開關 |
| `ldap` | LdapPropertyConfig | 巢狀物件 | LDAP 子設定群組 |

**LdapPropertyConfig（prefix: `security.ldap`）：**

| 屬性鍵 | 型別 | 預設值 | 說明 |
|---|---|---|---|
| `ip` | String | 無 | LDAP / AD 伺服器 IP |
| `domain` | String | 無 | 網域名稱，自動補全登入帳號（`userId@domain`） |
| `port` | String | 無 | LDAP 埠號（通常 389 或 636） |
| `dn` | String | `DC=zipe,DC=local` | 搜尋起始 DN |

---

### 3.3 CommonLoginProcess（`service` 套件，抽象類別）

**職責：** `AuthenticationProvider` 的抽象骨架，統一 `authenticate()` 入口，提供 ADMIN 特權帳號機制，子類別只需覆寫 `verifyNormalUser()`。

| 方法 | 說明 |
|---|---|
| `supports(Class<?>)` | 固定回傳 `UsernamePasswordAuthenticationToken.class` |
| `authenticate(Authentication)` | 帳號為空拋 `UsernameNotFoundException`；帳號（不分大小寫）等於 `admin` 呼叫 `verifySpecialUser()`；否則呼叫 `verifyNormalUser()` |
| `verifySpecialUser(userName, password)` | 以**當日日期**（格式 `yyyyMMdd`）作為 ADMIN 動態密碼；不符則拋 `BadCredentialsException` |
| `verifyNormalUser(loginId, password)` | **抽象方法**，子類別實作，需回傳 `UsernamePasswordAuthenticationToken` |

**繼承 `CommonLoginProcess` 即自動獲得 ADMIN 動態密碼機制**，這是設計上鼓勵的擴充方式。

---

### 3.4 LdapUserDetailsService（`service` 套件）

**職責：** 繼承 `CommonLoginProcess`，與 Active Directory / LDAP 互動完成驗證。

**`verifyNormalUser()` 執行流程：**

1. 若帳號不含 `@`，自動拼接 `@domain`（取自 `security.ldap.domain`）
2. 建立 `LdapUtil`（來自 `base-spring-boot-starter`），呼叫 `getLdapContext()` 建立 JNDI 連線
3. 呼叫 `ldapUtil.loginLdap()` 以 `sAMAccountName` 搜尋使用者並取回 `Attributes`
4. 呼叫 `convertLdapUser()` 組裝 `LdapUser` VO
5. 例外映射：`AuthenticationException` → `BadCredentialsException`；`NamingException` → `LdapException`；其他 → `BadCredentialsException`
6. `finally` 必定呼叫 `ldapUtil.closeConnection()` 釋放連線
7. 成功後去除帳號中的網域部分，透過 `buildAuthenticatedToken(userName)` 回傳 token（authorities 為非 null 的空集合使其成為已認證狀態，且 credentials 設為 null 不保留明文密碼）

---

### 3.5 Handler 類別（`handler` 套件）

**LoginSuccessHandler（繼承 `SavedRequestAwareAuthenticationSuccessHandler`）：**

- `alwaysUseDefaultTargetUrl=false`：優先還原使用者原始請求 URL，其次才導向 `login-success-uri`
- IP 取得優先順序：`X-Forwarded-For` → `Proxy-Client-IP` → `WL-Proxy-Client-IP` → `HTTP_CLIENT_IP` → `HTTP_X_FORWARDED_FOR` → `request.getRemoteAddr()`
- `record-log-enable=true` 時呼叫 `customLogonLogRecord.recordLoginSuccessLog(userId)`

**LoginFailureHandler（繼承 `SimpleUrlAuthenticationFailureHandler`）：**

- `useForward=false`：登入失敗採用 **redirect**（而非 forward）導向 `login-failure-uri`。**不可使用 forward**——Spring Security 6/7 會對 `FORWARD` 派發套用 filter chain，若 `login-failure-uri` 與表單登入處理路徑（預設 `/login`）相同，forward 會把失敗的 `POST /login` 再次送進認證 filter，重新驗證、再失敗、再 forward……無限轉發直至 `StackOverflowError`（詳見[維護注意事項](#7-維護注意事項與常見陷阱)）。redirect 以 GET 重新請求失敗頁，不再進入認證 filter，對任何 `login-failure-uri` 皆安全
- 依 `AuthenticationException` 子型別輸出對應 warn 日誌：`UsernameNotFoundException` / `DisabledException` / `BadCredentialsException` / `LdapException` / 其他
- `record-log-enable=true` 時呼叫 `customLogonLogRecord.recordFailureLog(loginId)`

**LogoutSuccessHandler（繼承 `SimpleUrlLogoutSuccessHandler`）：**

- `alwaysUseDefaultTargetUrl=true`：登出後固定導向 `login-success-uri`
- 呼叫 `destroyLoginUserInfo(request)` 從 Session 移除以帳號為 key 的屬性
- `record-log-enable=true` 時呼叫 `customLogonLogRecord.recordFailureLog()`（詳見[已知 Bug](#已知-bug)）

---

### 3.6 CustomLogonLogRecord（`service` 套件，介面）

業務專案實作此介面並宣告為 Spring Bean，名稱填入 `security.custom-record-log-bean`。

| 方法 | 觸發時機 |
|---|---|
| `recordLoginSuccessLog(String userId)` | `LoginSuccessHandler.onAuthenticationSuccess()` |
| `recordFailureLog(String userId)` | `LoginFailureHandler.onAuthenticationFailure()`；以及（設計缺陷）`LogoutSuccessHandler.onLogoutSuccess()` |
| `recordLogoutSuccessLog(String userId)` | 介面定義中存在，但**目前 `LogoutSuccessHandler` 並未呼叫此方法**（疑似 bug） |

---

### 3.7 工具類別與 VO

**UserInfoUtil（`util` 套件，靜態工具）：**

| 方法 | 說明 |
|---|---|
| `loginUserId()` | 從 `SecurityContextHolder` 取出 principal；若為 `UserDetails` 物件取 `getUsername()`，否則直接 `toString()` |

未登入時 principal 為字串 `"anonymousUser"`，呼叫端需自行判斷。

**SecurityBaseService（`base/service` 套件）：**

| 方法 | 說明 |
|---|---|
| `fetchLoginUser()` | 呼叫 `UserInfoUtil.loginUserId()`；若為 `"anonymousUser"` 回傳 `null`；否則從 Session 取出並轉型為 `SysUserVO` |

業務 Service 繼承此類別即可直接呼叫 `fetchLoginUser()`，無需重複撰寫 Session 存取邏輯。

**SysUserVO（`vo` 套件）：**

| 欄位 | 型別 | 說明 |
|---|---|---|
| `userId` | String | 登入帳號 |
| `loginTime` | String | 登入時間（字串格式，由業務端填入 Session） |

實作 `Serializable`（`serialVersionUID=1L`），儲存於 `HttpSession`。

**VerificationTypeEnum（`enums` 套件）：**

| 值 | 說明 |
|---|---|
| `BASIC` | 使用 `BasicUserServiceImpl`（DaoAuthenticationProvider + 委派式編碼器）；帳號來自 `security.basic.users`，未設定時 fallback 回 `admin/admin` |
| `LDAP` | 使用 `LdapUserDetailsService`（JNDI 連線 AD/LDAP） |
| `CUSTOM` | 使用 `security.custom-bean-name` 指定的 `AuthenticationProvider` Bean |

> JWT 並非此列舉的值，而是與 verification-type 正交的 `security.jwt.enabled` 開關；啟用後登入仍依上述 verification-type 驗帳密。

**UserEnum（`enums` 套件）：**

| 值 | name | 說明 |
|---|---|---|
| `SYSTEM` | `system` | 系統帳號 |
| `ADMIN` | `admin` | 管理者帳號，動態密碼為當日 `yyyyMMdd` |

---

## 4. 核心協作流程

### 4.1 一次完整登入請求流程

```mermaid
sequenceDiagram
    participant B as 瀏覽器
    participant F as UsernamePasswordAuthenticationFilter
    participant AM as AuthenticationManager
    participant AP as AuthenticationProvider
    participant SH as LoginSuccessHandler / LoginFailureHandler
    participant LR as CustomLogonLogRecord（業務實作）

    B->>F: POST /login (username, password)
    F->>AM: authenticate(UsernamePasswordAuthenticationToken)
    AM->>AP: authenticate()

    alt BASIC 模式
        AP->>AP: DaoAuthenticationProvider + BasicUserServiceImpl
    else LDAP 模式
        AP->>AP: CommonLoginProcess.authenticate()
        alt username == "admin"
            AP->>AP: verifySpecialUser() — 比對當日 yyyyMMdd
        else 一般帳號
            AP->>AP: LdapUserDetailsService.verifyNormalUser()
            AP->>AP: 組合 fullLoginId（自動補 @domain）
            AP->>AP: LdapUtil.getLdapContext() 建立 JNDI 連線
            AP->>AP: ldapUtil.loginLdap() 搜尋 sAMAccountName
            AP->>AP: convertLdapUser() 組裝 LdapUser
            AP->>AP: finally: ldapUtil.closeConnection()
        end
    else CUSTOM 模式
        AP->>AP: 業務 AuthenticationProvider.verifyNormalUser()
    end

    alt 認證成功
        AM->>SH: onAuthenticationSuccess()
        SH->>LR: recordLoginSuccessLog(userId)（若 recordLogEnable=true）
        SH->>B: redirect to loginSuccessUri
    else 認證失敗
        AM->>SH: onAuthenticationFailure()
        SH->>LR: recordFailureLog(userId)（若 recordLogEnable=true）
        SH->>B: redirect to loginFailureUri（302，瀏覽器以 GET 重新請求）
    end
```

### 4.2 一次完整登出流程

```
使用者 POST /logout
    │
    ▼
LogoutSuccessHandler.onLogoutSuccess()
    ├── destroyLoginUserInfo(request)
    │     ├── UserInfoUtil.loginUserId()  → 從 SecurityContextHolder 取得 userId
    │     └── session.removeAttribute(userId)  → 清除 Session 中的使用者資料
    ├── recordLogEnable=true ?
    │     └── customLogonLogRecord.recordFailureLog(userId)
    │           ← [設計缺陷：應呼叫 recordLogoutSuccessLog，詳見維護注意事項]
    └── super.onLogoutSuccess() → redirect to loginSuccessUri
```

### 4.3 業務 Service 取得當前使用者

```
業務 Service（繼承 SecurityBaseService）
    └── fetchLoginUser()
          ├── UserInfoUtil.loginUserId()
          │     └── SecurityContextHolder.getContext().getAuthentication().getPrincipal()
          ├── userId == "anonymousUser" → return null
          └── session.getAttribute(userId) as SysUserVO
```

### 4.4 跨類別依賴關係總覽

```
SecurityConfiguration
├── SecurityPropertyConfig（建構子注入）
├── LdapPropertyConfig（透過 SecurityPropertyConfig.ldap）
├── BasicUserServiceImpl ──────────────── PasswordEncoder
├── LdapUserDetailsService
│   ├── extends CommonLoginProcess
│   │         └── LdapUtil（來自 base-starter）
│   └── SecurityPropertyConfig
├── LoginSuccessHandler
│   ├── SecurityPropertyConfig
│   ├── ApplicationContextHelper → CustomLogonLogRecord（業務實作）
│   └── UserInfoUtil → SecurityContextHolder
├── LoginFailureHandler
│   ├── SecurityPropertyConfig
│   └── ApplicationContextHelper → CustomLogonLogRecord
└── LogoutSuccessHandler
    ├── SecurityPropertyConfig
    ├── ApplicationContextHelper → CustomLogonLogRecord
    └── UserInfoUtil → SecurityContextHolder
```

---

## 5. 自動配置運作原理

### 5.1 Auto-Configuration 入口

Spring Boot 4.2.x 使用 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` 作為自動配置的註冊機制（自 Spring Boot 3.x 起取代舊版 `spring.factories`，現行 4.2.x 沿用）。

本模組的註冊檔內容：

```
com.zipe.autoconfiguration.SecurityConfiguration
```

當引用方的 Spring Boot 應用程式啟動時，框架掃描 classpath 上所有 jar 包中的此檔案，找到 `SecurityConfiguration` 並加入候選清單，最終實例化並將其所有 `@Bean` 方法產生的 Bean 納入 ApplicationContext。

### 5.2 條件註解分析

`SecurityConfiguration` **類別層級未宣告任何 `@ConditionalOnXxx` 條件**，但**每個 `@Bean` 方法皆標註 `@ConditionalOnMissingBean`**，這代表：

- 只要引入此 Starter，Security 配置**無條件生效**
- 引用方若要停用，唯一途徑是在 `spring.autoconfigure.exclude` 中排除，或設定 `security.enable=false`（全路徑放行，但 Bean 仍建立）
- 引用方**可自行定義 `SecurityFilterChain` Bean 整鏈覆寫**：因 `filterChain` 標註 `@ConditionalOnMissingBean(SecurityFilterChain.class)`，業務專案宣告自己的過濾鏈時，模組預設的 `filterChain` 自動退讓，不會衝突

### 5.3 屬性綁定機制

```
SecurityConfiguration
    └── @EnableConfigurationProperties(SecurityPropertyConfig.class)
              └── SecurityPropertyConfig
                    ├── @ConfigurationProperties(prefix = "security")
                    └── private LdapPropertyConfig ldap
                              └── @ConfigurationProperties(prefix = "security.ldap")
```

IDE 自動補全由 `spring-boot-configuration-processor`（optional 依賴）在編譯期產生 `META-INF/spring-configuration-metadata.json`，記錄所有 `security.*` 與 `security.ldap.*` 屬性的型別與說明。

### 5.4 Bean 覆寫機制

模組所有 `@Bean` 方法（含 `filterChain`）均標註 `@ConditionalOnMissingBean`，**以「容器中尚未存在同型別 Bean 時才建立預設實作」的方式達成覆寫**：

```java
@Bean
@ConditionalOnMissingBean
public PasswordEncoder passwordEncoder() {
    return PasswordEncoderFactories.createDelegatingPasswordEncoder();
}

@Bean
@ConditionalOnMissingBean(SecurityFilterChain.class)
public SecurityFilterChain filterChain(HttpSecurity http, /* ... 注入的 Bean ... */) {
    ...
}
```

業務專案只要宣告**同型別**（或同名）Bean，即可覆寫模組預設實作；當該型別已存在時，模組對應的預設 `@Bean` 方法自動跳過。例如覆寫 `passwordEncoder` 改用其他演算法、覆寫 `basicUserServiceImpl` 提供真實資料庫查詢，或覆寫 `loginSuccessHandler` 改為回傳 JSON。進階使用者甚至可宣告自己的 `SecurityFilterChain` Bean 整鏈接管安全設定。

**此機制不再依賴 `spring.main.allow-bean-definition-overriding`。** 模組 `application.yml` 雖仍保留該設定以維持向後相容，但覆寫能力的正確性已由 `@ConditionalOnMissingBean` 保證，並非靠 bean 定義覆寫。

#### 覆寫如何正確傳遞（proxyBeanMethods=false 的關鍵）

`@AutoConfiguration` 等同 `@Configuration(proxyBeanMethods = false)`，因此在 `@Bean` 方法內以 `this.passwordEncoder()` 直接呼叫**不會回傳容器 Bean，而是每次 new 一個新實例**，使用者覆寫無法傳遞。為此，模組將相依改為**方法參數注入**：

- `basicUserServiceImpl(PasswordEncoder passwordEncoder)`、`ldapUserDetailsService(PasswordEncoder passwordEncoder)` 透過參數取得容器中的 `PasswordEncoder`（含使用者覆寫版）。
- `filterChain(...)` 將 `LoginSuccessHandler` / `LoginFailureHandler` / `LogoutSuccessHandler` / `SessionRegistry` / `BasicUserServiceImpl` / `LdapUserDetailsService` / `PasswordEncoder` 全部以參數注入，再傳遞給私有的 `basicLoginConfigure()` / `customLoginConfigure()` / `authenticationProvider()`，避免內部再次 `this.xxx()` 取得新實例。

如此一來，使用者覆寫任一 Bean（例如 `passwordEncoder`）後，BASIC 模式的 `DaoAuthenticationProvider` 與各 UserDetailsService 都會使用到覆寫後的版本。

---

## 6. 開發擴充指南

### 6.1 範例一：新增一種驗證模式（以 OTP 為例）

**場景：** 現有 BASIC / LDAP / CUSTOM 三種模式不足以應付所有情境，需新增 OTP 簡訊驗證模式進入核心模組。

**步驟 1：擴充 `VerificationTypeEnum`**

```java
// 檔案：enums/VerificationTypeEnum.java
public enum VerificationTypeEnum {
    BASIC, LDAP, CUSTOM, OTP;  // 新增 OTP

    public static VerificationTypeEnum getEnum(String value) {
        for (VerificationTypeEnum e : values()) {
            if (e.name().equalsIgnoreCase(value)) return e;
        }
        return BASIC;
    }
}
```

**步驟 2：建立新的 AuthenticationProvider**

繼承 `CommonLoginProcess` 自動獲得 ADMIN 動態密碼機制，只需覆寫 `verifyNormalUser()`：

```java
// 新檔案：service/OtpUserDetailsService.java
package com.zipe.service;

import com.zipe.exception.UserNotActivatedException;
import org.springframework.security.authentication.BadCredentialsException;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.crypto.password.PasswordEncoder;

public class OtpUserDetailsService extends CommonLoginProcess {

    private final OtpVerificationClient otpClient;  // 業務 OTP 服務

    public OtpUserDetailsService(PasswordEncoder passwordEncoder,
                                 OtpVerificationClient otpClient) {
        super(passwordEncoder);
        this.otpClient = otpClient;
    }

    @Override
    protected UsernamePasswordAuthenticationToken verifyNormalUser(String loginId, String password) {
        boolean valid = otpClient.verify(loginId, password);
        if (!valid) {
            throw new BadCredentialsException("OTP 驗證失敗：" + loginId);
        }
        // authorities 須為非 null（標記為已認證）；credentials 傳 null 不保留明文密碼
        return new UsernamePasswordAuthenticationToken(loginId, null, java.util.Collections.emptyList());
    }
}
```

**步驟 3：在 `SecurityConfiguration` 新增 Bean 與 switch-case**

```java
// 檔案：autoconfiguration/SecurityConfiguration.java

// 1. 新增 Bean 方法（密碼編碼器以方法參數注入容器 Bean，並標註 @ConditionalOnMissingBean）
@Bean
@ConditionalOnMissingBean
public OtpUserDetailsService otpUserDetailsService(PasswordEncoder passwordEncoder,
                                                   OtpVerificationClient otpClient) {
    return new OtpUserDetailsService(passwordEncoder, otpClient);
}

// 2. 在 resolveAuthenticationProvider() 的判斷新增 OTP 分支，回傳對應 provider
//    （otpUserDetailsService 一併以 filterChain → authenticationProvider →
//      resolveAuthenticationProvider 的方法參數傳入）。
//    authenticationProvider() 不需改動——它一律把回傳的 provider 包成
//    new ProviderManager(provider) 並以 http.authenticationManager(...) 明確指定，
//    表單登入與 HTTP Basic 因此共用同一 provider。
private AuthenticationProvider resolveAuthenticationProvider(BasicUserServiceImpl basicUserService,
                                                             LdapUserDetailsService ldapUserService,
                                                             PasswordEncoder passwordEncoder,
                                                             OtpUserDetailsService otpUserService) {
    VerificationTypeEnum type = VerificationTypeEnum.getEnum(securityPropertyConfig.getVerificationType());
    if (type == VerificationTypeEnum.LDAP) {
        return ldapUserService;
    }
    if (type == VerificationTypeEnum.OTP) {   // 新增
        return otpUserService;
    }
    if (type == VerificationTypeEnum.CUSTOM) {
        String beanName = securityPropertyConfig.getCustomBeanName();
        if (beanName == null) throw new IllegalArgumentException(
                "verification-type=custom 時必須設定 custom-bean-name");
        return (AuthenticationProvider) ApplicationContextHelper.getBean(beanName);
    }
    DaoAuthenticationProvider provider = new DaoAuthenticationProvider(basicUserService);
    provider.setPasswordEncoder(passwordEncoder);
    return provider;
}
```

**步驟 4：設定 application.yml（使用端）**

```yaml
security:
  verification-type: otp
```

---

### 6.2 範例二：業務端實作 CUSTOM 驗證（資料庫帳號）

這是**最常見的擴充場景**：業務系統有自己的帳號資料表，不使用 hardcoded stub，也不連接 LDAP。

**方法：繼承 `CommonLoginProcess`（推薦，自動獲得 ADMIN 動態密碼）**

```java
// 業務專案：config/DbAuthProvider.java
package com.example.config;

import com.zipe.service.CommonLoginProcess;
import org.springframework.security.authentication.BadCredentialsException;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Component;

@Component("dbAuthProvider")  // Bean 名稱對應 security.custom-bean-name
public class DbAuthProvider extends CommonLoginProcess {

    private final UserRepository userRepository;

    public DbAuthProvider(PasswordEncoder passwordEncoder, UserRepository userRepository) {
        super(passwordEncoder);
        this.userRepository = userRepository;
    }

    @Override
    protected UsernamePasswordAuthenticationToken verifyNormalUser(String loginId, String password) {
        UserEntity user = userRepository.findByUsername(loginId)
            .orElseThrow(() -> new UsernameNotFoundException("找不到使用者：" + loginId));

        if (!passwordEncoder.matches(password, user.getPassword())) {
            throw new BadCredentialsException("帳號或密碼錯誤");
        }

        // 回傳已認證的 Token；authorities 須為非 null（可視需求填入角色清單），credentials 傳 null 不保留明文密碼
        return new UsernamePasswordAuthenticationToken(loginId, null, java.util.Collections.emptyList());
    }
}
```

**application.yml（業務專案）：**

```yaml
security:
  verification-type: custom
  custom-bean-name: dbAuthProvider
```

---

### 6.3 範例三：實作登入稽核日誌

業務專案只需實作 `CustomLogonLogRecord` 介面，不修改任何 Starter 程式碼：

```java
// 業務專案：service/AuditLogRecord.java
package com.example.service;

import com.zipe.service.CustomLogonLogRecord;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

import java.time.LocalDateTime;

@Component("auditLogRecord")  // Bean 名稱對應 security.custom-record-log-bean
public class AuditLogRecord implements CustomLogonLogRecord {

    private static final Logger log = LoggerFactory.getLogger(AuditLogRecord.class);

    private final AuditLogRepository repository;

    public AuditLogRecord(AuditLogRepository repository) {
        this.repository = repository;
    }

    @Override
    public void recordLoginSuccessLog(String userId) {
        repository.save(new AuditLogEntity(userId, "LOGIN_SUCCESS", LocalDateTime.now()));
        log.info("登入成功：{}", userId);
    }

    @Override
    public void recordFailureLog(String userId) {
        // 注意：此方法同時被「登入失敗」與「登出成功」觸發（LogoutSuccessHandler 的設計缺陷）
        // 建議業務端依 context 自行判斷，或等待 Starter 修復後改呼叫 recordLogoutSuccessLog
        repository.save(new AuditLogEntity(userId, "LOGIN_FAILURE_OR_LOGOUT", LocalDateTime.now()));
        log.warn("登入失敗或登出：{}", userId);
    }

    @Override
    public void recordLogoutSuccessLog(String userId) {
        // 目前 LogoutSuccessHandler 並未呼叫此方法（已知 bug），此處保留供未來修復後使用
        repository.save(new AuditLogEntity(userId, "LOGOUT_SUCCESS", LocalDateTime.now()));
    }
}
```

**application.yml：**

```yaml
security:
  record-log-enable: true
  custom-record-log-bean: auditLogRecord
```

---

### 6.4 範例四：覆寫 LoginSuccessHandler 回傳 JSON（前後端分離）

因 `loginSuccessHandler` 標註 `@ConditionalOnMissingBean`，業務專案宣告同型別 Bean 即可覆寫（無需 `spring.main.allow-bean-definition-overriding`）：

```java
// 業務專案：config/SecurityBeanConfig.java
package com.example.config;

import com.zipe.config.SecurityPropertyConfig;
import com.zipe.handler.LoginSuccessHandler;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.core.Authentication;
import org.springframework.security.web.authentication.AuthenticationSuccessHandler;

import java.io.IOException;

@Configuration
public class SecurityBeanConfig {

    @Bean
    public LoginSuccessHandler loginSuccessHandler() {
        return new LoginSuccessHandler(new SecurityPropertyConfig()) {
            @Override
            public void onAuthenticationSuccess(HttpServletRequest request,
                                                HttpServletResponse response,
                                                Authentication authentication) throws IOException {
                response.setContentType("application/json;charset=UTF-8");
                response.getWriter().write("{\"status\":\"ok\",\"userId\":\""
                    + authentication.getName() + "\"}");
            }
        };
    }
}
```

---

## 7. 維護注意事項與常見陷阱

### 已知 Bug

#### Bug 1：LogoutSuccessHandler 呼叫錯誤的稽核方法

`LogoutSuccessHandler.onLogoutSuccess()` 呼叫的是：

```java
logRecord.recordFailureLog(UserInfoUtil.loginUserId());  // 應為 recordLogoutSuccessLog
```

而非介面中定義的 `recordLogoutSuccessLog()`。業務實作無法透過介面方法區分「登入失敗」與「登出」兩個事件。

**修復建議：** 將 `LogoutSuccessHandler` 中的呼叫改為：

```java
logRecord.recordLogoutSuccessLog(UserInfoUtil.loginUserId());
```

---

#### Bug 2（已解決）：servlet 命名空間統一為 jakarta

`SecurityBaseService` 與所有 Handler 類別均使用 `jakarta.servlet.*`，相容 Spring Boot 4 /
Jakarta EE 11，無命名空間不一致問題。

---

### 設計注意事項

#### 注意 1：BASIC 模式的帳號來源與 fallback

BASIC 模式下，`BasicUserServiceImpl` 優先讀取 `security.basic.users`（可設定多組帳密與權限，密碼支援明文與 `{bcrypt}` 預雜湊）。**未設定 `users` 時 fallback 回 hardcoded 的 `admin/admin`**，僅適合開發測試。**生產環境**請擇一：

- 以 `security.basic.users` 設定真實帳密（密碼填 `{bcrypt}` 預雜湊，勿在設定檔寫死明文），或
- 以同名 Bean `basicUserServiceImpl` 覆寫，提供從資料庫等外部來源查詢的 `UserDetailsService`，或
- 改用 CUSTOM 模式，提供真實資料庫查詢的 `AuthenticationProvider`

#### 注意 2：customLoginConfigure 的 STATELESS 與 Session 並行控制語義衝突

```java
.sessionManagement((session) -> session
    .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
    .maximumSessions(2)         // STATELESS 下此設定不生效
    .sessionRegistry(sessionRegistry()))
```

`STATELESS` 要求 Spring Security 不建立也不使用 `HttpSession`，但 `maximumSessions(2)` 依賴 `SessionRegistry` 需要 Session 支援，兩者語義衝突。若需並行 Session 控制，應改用 `ALWAYS` 或 `IF_REQUIRED` Session 策略。

#### 注意 3：CUSTOM 模式未設定 customBeanName 會拋出 NullPointerException

`SecurityConfiguration.authenticationProvider()` 在 `verification-type=custom` 但未填 `custom-bean-name` 時拋出：

```java
throw new NullPointerException("Please enter value in custom-bean-name");
```

此例外在 Spring Context 啟動時（`filterChain` Bean 建立階段）觸發，應用無法啟動，**行為可接受但錯誤訊息不夠明確**。建議改為：

```java
throw new IllegalArgumentException(
    "security.custom-bean-name 必須設定，當 verification-type=custom 時此屬性為必填");
```

#### 注意 4：LdapUser.name 欄位從未填入

`convertLdapUser()` 組裝 `LdapUser` 時未填入 `name` 欄位，該欄位永遠為 `null`。LDAP 搜尋結果確實包含 `givenname` 和 `sn` 屬性，但程式碼未讀取。若業務系統需要顯示使用者姓名，需修改 `convertLdapUser()` 補充此邏輯。

#### 注意 5：所有 Bean 無條件建立

無論 `verification-type` 為何，`ldapUserDetailsService` Bean 都會被建立。若未設定 LDAP 相關屬性（`ip` / `port` / `dn` 為空），建立 Bean 時不報錯，但實際驗證請求到來時 `LdapUtil` 建構子會因無法連線而拋出 `CommunicationException`。效能影響極小，但需留意啟動期無 LDAP 設定警告。

#### 注意 6：授權規則須放行 FORWARD / ERROR 派發（否則錯誤頁／JSP render 會卡死）

Spring Security 6/7 的 `authorizeHttpRequests` 預設**對所有 dispatcher type 套用授權**（不再只過濾最初的 `REQUEST`），包含 `FORWARD`（JSP / view render 的內部 forward）與 `ERROR`（容器錯誤頁派發）。若授權規則未放行這兩種派發，會出現：

- 任何 `@PreAuthorize` 或 URL 授權拒絕 → 容器 `ERROR` 派發至 `/error` → Security 又攔截 `/error`（此時 SecurityContext 為 anonymous）→ `/error` 不在 `allow-uris` → 判定需登入 → 再觸發錯誤派發…**錯誤頁與授權互相觸發、forward 一層層巢狀疊上**，最終 `getSession` 沿 request wrapper 鏈無限遞迴拋出 `StackOverflowError`。

因此 `basicLoginConfigure` / `customLoginConfigure` / `jwtSecurityFilterChain` 的授權規則皆以下列起手：

```java
.authorizeHttpRequests(auth -> auth
    .dispatcherTypeMatchers(DispatcherType.FORWARD, DispatcherType.ERROR).permitAll()
    .requestMatchers(switchSecurity()).permitAll()
    .anyRequest().authenticated())
```

放行 `FORWARD` 使 JSP / Thymeleaf 的內部 forward 不被重複授權；放行 `ERROR` 使 `/error` 錯誤頁能正常 render，避免上述遞迴。此放行僅針對「容器內部派發」，不影響外部請求（`REQUEST`）的授權判斷，安全性不受影響。

#### 注意 7：登入失敗一律用 redirect，不可 forward 回 `/login` 處理路徑

承注意 6 的同一根因（Spring Security 6/7 過濾 `FORWARD` 派發）：`LoginFailureHandler` 一旦以 `setUseForward(true)` 把失敗的 `POST /login` **forward** 回 `login-failure-uri`，而該 URI 又等於表單登入處理路徑（預設 `/login`）時，forward 的目標路徑仍是 `/login`（查詢字串不影響路徑比對），於是再次進入 `UsernamePasswordAuthenticationFilter` → 再次驗證失敗 → 再 forward……無限轉發直至 `StackOverflowError`。

因此 `LoginFailureHandler` 固定使用 `setUseForward(false)`（redirect）：

```java
setDefaultFailureUrl(securityPropertyConfig.getLoginFailureUri());
setUseForward(false);  // 不可改為 true，否則 failure-uri 撞 /login 時無限轉發
```

失敗以 302 redirect 導向 `login-failure-uri`，瀏覽器改以 GET 重新請求，不再進入認證 filter。

> **失敗頁建議設為 `/login`（而非 `/login?error`）**：本模組以自訂 `LoginFailureHandler` 取代 formLogin 內建的失敗 URL，因此 `DefaultLoginPageGeneratingFilter` 只會產生 `/login`、**不認得 `/login?error`**。若把 `login-failure-uri` 設為 `/login?error`，該路徑不會被產生器 render——未放行時被導回 `/login`，一旦放行（如加進 `allow-uris`）則直接落到 DispatcherServlet 靜態資源處理器拋 `NoResourceFoundException`（404）。需要在失敗頁顯示錯誤訊息時，請改提供**自訂登入頁**（設定 `security.login-uri` 指向自家頁面，於該頁讀取錯誤狀態），而非依賴預設產生器的 `?error`。

> 此陷阱與[注意 1（logout-uri 不可與 /login 相同）](#7-維護注意事項與常見陷阱)同屬「URL 與登入處理路徑碰撞」家族：登入成功（`LoginSuccessHandler` 用 redirect）、登出（`logout-uri` 預設 `/logout`）、登入失敗（redirect）三者都須避免與 `POST /login` 處理路徑相撞。

### 執行緒安全摘要

| 元件 | 安全性 | 說明 |
|---|---|---|
| `UserInfoUtil.loginUserId()` | 安全 | `SecurityContextHolder` 預設 `ThreadLocal` 策略，每執行緒獨立 |
| `ApplicationContextHelper.applicationContext` | 安全 | 靜態欄位，初始化後唯讀 |
| `LdapUtil` | 安全 | 每次驗證請求建立新實例；`finally` 確保 `closeConnection()` 必定執行 |
| `SessionRegistryImpl` | 安全 | 內部使用 `ConcurrentHashMap` |

### 依賴版本一致性

- 模組依賴 `base-spring-boot-starter:4.2.0.1`（`LdapUtil` 來源），兩者版本需同步更新
- `spring-security-test` 為 test scope，不傳遞至引用方
- `spring-boot-configuration-processor` 為 optional，不傳遞至引用方
