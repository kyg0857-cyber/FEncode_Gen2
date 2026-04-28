# CLAUDE.md — OTA Firmware Update System

> 本文件是 Claude Code 的專案指令檔（Project Instructions）。
> 所有子目錄的 `CLAUDE.md` 皆以本文件為基礎，並各自補充模組細節。
> **每次開始任何實作前，請先閱讀本文件全文。**

---

## 專案概覽

本專案為一套完整的 OTA（Over-The-Air）軟韌體更新系統，涵蓋：

| 層次 | 子專案目錄 | 說明 |
|------|-----------|------|
| 雲端管理平台 | `ota-server/` | FastAPI Server，負責金鑰管理、韌體封裝、部門協作 |
| 桌面傳輸工具 | `host-app/` | Python CLI/GUI，負責與裝置執行 OTA 協議 |
| 共用協議庫 | `ota-protocol/` | OTA Wire Protocol（Python + C + 8051 子集） |
| 裝置端韌體 | `device-fw/` | 各產品 Bootloader（C99 / Keil C51） |
| 工廠工具 | `factory-tools/` | Key Injector Tool + OTA Test Tool |
| 前端入口 | `web-portal/` | React 管理入口，供各部門操作 |
| 整合測試 | `tests/` | pytest E2E 測試套件 |

規格文件位置：`docs/OTA_System_Spec_v4.md`（本專案的唯一需求真理來源）

---

## 重要設計原則（所有模組均適用）

### 1. 安全性第一

- **私鑰永遠不以明文存在記憶體以外的地方**。寫入 DB 前必須用 AES-256-GCM 加密（主密鑰從環境變數 `KEY_ENCRYPTION_SECRET` 讀取）。
- **公鑰（解密金鑰）** 由研管部門核發，燒錄於裝置 OTP / Secure Element，不可被一般程式碼讀出。
- 所有 API 須有 JWT Bearer token 認證，並經 RBAC 檢查（見「角色權限」章節）。
- 禁止在任何 log、exception message、API response 中洩漏私鑰或 PSK 內容。

### 2. 加密方案必須對應產品架構

根據 `docs/OTA_System_Spec_v4.md §2`，四個 Profile 的對應關係是**強制約束**，不可隨意混用：

| Profile | 架構 | 適用產品 | 非對稱 | 對稱 |
|---------|------|---------|--------|------|
| A | high | VW3620, VE8962 | RSA-4096 OAEP | AES-256-GCM |
| B | low | VP2420 | ECC P-256 ECDH + HKDF | AES-128-GCM |
| C1 | ultralow | CL6708 | X25519 ECDH + HKDF | AES-128-CTR + HMAC-SHA256 |
| C2 | ultralow | UCE32100 | PSK（無非對稱） | AES-128-CTR + AES-CMAC-128 |

Server 端的 `CompatibilityChecker` 與 `PackagerService` 必須嚴格依照此表選擇演算法。

### 3. Transport-Agnostic 協議

OTA Wire Protocol（`ota-protocol/`）是所有傳輸介面的共用層。
`host-app/` 的任何 Transport adapter（Ethernet、UART、USB）**禁止**直接處理 OTA 狀態機邏輯，只負責 `send(bytes)` / `recv(bytes, timeout)`。

### 4. 無動態記憶體（裝置端 C 程式碼）

`device-fw/` 下的所有 C 程式碼禁止使用 `malloc` / `free`。
所有 buffer 以靜態陣列或 stack 宣告，大小在 compile time 決定。

### 5. 8051 程式碼額外限制

`device-fw/cl6708/` 與 `device-fw/uce32100/` 使用 Keil C51 編譯器，須遵守：
- 使用 `__code` 存放常數（S-box、CRC 查表）至 ROM。
- 使用 `__xdata` 存放工作 buffer。
- `on-chip RAM ≤ 256 bytes`，crypto 工作記憶體放 `__xdata`。
- 不使用 `memcpy` 以外的 string 函式。
- chunk size 上限 128 bytes（UART buffer 限制）。

---

## 目錄結構（完整）

```
ota-system/
├── CLAUDE.md                   ← 本文件（頂層指令）
├── docs/
│   ├── OTA_System_Spec_v4.md  ← 規格真理來源
│   └── OTA_System_Visual.html ← 架構視覺化
│
├── ota-server/                 ← TASK-01 / 02 / 03 / 08(API)
│   ├── CLAUDE.md
│   ├── app/
│   │   ├── main.py
│   │   ├── database.py
│   │   ├── models/
│   │   ├── routers/
│   │   ├── services/
│   │   ├── schemas/
│   │   └── auth/
│   ├── alembic/
│   ├── tests/
│   ├── Dockerfile
│   ├── docker-compose.yml
│   └── requirements.txt
│
├── ota-protocol/               ← TASK-04（共用，Python + C）
│   ├── CLAUDE.md
│   ├── python/
│   │   ├── ota_protocol/
│   │   │   ├── packet.py
│   │   │   └── session.py
│   │   └── tests/
│   └── c/
│       ├── ota_proto.h
│       ├── ota_proto.c
│       ├── ota_proto_8051.h    ← 8051 子集
│       ├── ota_proto_8051.c
│       └── Makefile
│
├── host-app/                   ← TASK-05 / 06
│   ├── CLAUDE.md
│   ├── transport/
│   │   ├── base.py
│   │   ├── ethernet.py
│   │   ├── uart.py
│   │   ├── usb.py
│   │   ├── ble.py
│   │   ├── can.py
│   │   ├── mock.py
│   │   └── factory.py
│   ├── app/
│   │   └── ota_updater.py
│   ├── cli.py
│   ├── gui.py
│   ├── host_app.spec           ← PyInstaller
│   └── tests/
│
├── device-fw/                  ← TASK-07A / 07B / 07C / 07D
│   ├── CLAUDE.md
│   ├── common/                 ← 共用 crypto HAL 介面
│   │   ├── flash_hal.h
│   │   └── crypto_hal.h
│   ├── vw3620/                 ← Profile A（Linux userspace）
│   ├── ve8962/                 ← Profile A（Linux userspace）
│   ├── vp2420/                 ← Profile B（STM32F7 + FreeRTOS）
│   ├── cl6708/                 ← Profile C1（NUC97X / STM32F0）
│   └── uce32100/               ← Profile C2（STM32F2 / 8051, PSK）
│
├── factory-tools/              ← TASK-08
│   ├── CLAUDE.md
│   ├── key_injector.py
│   ├── ota_tester.py
│   └── tests/
│
├── web-portal/                 ← TASK-09
│   ├── CLAUDE.md
│   ├── src/
│   │   ├── pages/
│   │   ├── components/
│   │   └── hooks/
│   └── package.json
│
└── tests/                      ← TASK-10（整合測試）
    ├── CLAUDE.md
    ├── conftest.py
    ├── test_e2e_happy_path.py
    ├── test_e2e_error_recovery.py
    ├── test_security.py
    ├── test_department_workflow.py
    ├── test_crypto_profiles.py
    ├── test_factory_flow.py
    ├── test_rbac.py
    └── test_compatibility_checker.py
```

---

## 角色與 RBAC 權限

| 角色 | 部門 | 可執行操作 |
|------|------|-----------|
| `admin` | IT | 全部權限 |
| `key_manager` | 研管部門 | 審核 KeyRequest、審核 Firmware 版本、查所有 KeyPair、核發公鑰 |
| `fw_engineer` | FW 部門 | 建立 KeyRequest、上傳 Firmware binary、查自己的 KeyPair |
| `sw_engineer` | SW 部門 | 建立 KeyRequest、下載 .otapkg |
| `factory` | 工廠 | 呼叫 `/api/v1/factory/*` API |

> RBAC 以 FastAPI `Depends` 實作，每個 router function 必須明確標注所需角色。
> 錯誤的角色存取應回傳 `403 Forbidden`，未登入回傳 `401 Unauthorized`。

---

## 環境變數規範

所有環境變數集中定義，禁止 hardcode 於程式碼：

```bash
# ota-server/.env.example
DATABASE_URL=postgresql+asyncpg://user:pass@localhost:5432/ota_db
REDIS_URL=redis://localhost:6379/0
JWT_SECRET=<隨機 256-bit hex>
JWT_EXPIRE_MINUTES=480
KEY_ENCRYPTION_SECRET=<隨機 256-bit hex，用於加密私鑰>
HSM_SECRET=<同上，生產環境應由 HSM 提供>
FACTORY_PSK_ENCRYPTION_KEY=<用於加密 C2 PSK 傳輸>
SMTP_HOST=                   # 通知用（可留空，使用 webhook stub）
WEBHOOK_URL=                 # 研管部門通知
```

---

## .otapkg 格式（所有模組必須一致）

```
Offset    Size    Field
──────    ──────  ──────────────────────────────────────────
0         4       Magic: 0x4F544150 ("OTAP")
4         2       Format version: 0x0004（v4）
6         4       Manifest length (uint32 LE)
10        N       Manifest JSON (UTF-8)
10+N      4       Payload length (uint32 LE)
14+N      M       Encrypted payload（格式依 Profile）
14+N+M    32      HMAC-SHA256 over (manifest_bytes | payload_bytes)
```

Payload 格式依 Profile：
- **A**：`enc_sk(512B) | GCM_IV(12B) | ciphertext | GCM_tag(16B)`
- **B**：`eph_pub(64B) | GCM_IV(12B) | ciphertext | GCM_tag(16B)`
- **C1**：`eph_pub(32B) | CTR_IV(16B) | ciphertext | HMAC(32B)`
- **C2**：`serial(8B) | CTR_IV(16B) | ciphertext | CMAC(16B)`

---

## OTA Wire Protocol 封包格式

```
[1 byte]  SOF = 0xAA
[1 byte]  CMD
[2 bytes] LENGTH (payload 長度, little-endian)
[N bytes] PAYLOAD
[2 bytes] CRC-16/CCITT of (CMD | LENGTH | PAYLOAD)
[1 byte]  EOF = 0x55
```

狀態機：`IDLE → HELLO → INFO → CHUNKING → VERIFY → APPLY → DONE`

錯誤處理：NAK 最多重試 3 次；timeout 可設定（預設 30s）；任一 ABORT 應關閉 session。

---

## 程式碼品質規範

### Python（`ota-server/`、`host-app/`、`factory-tools/`）

- Python 版本：**3.11+**
- 型別標注：所有函式參數與回傳值必須有 type hint
- Linter：`ruff`（設定於 `pyproject.toml`）
- 型別檢查：`mypy --strict`
- 測試框架：`pytest` + `pytest-asyncio`
- 覆蓋率目標：核心 services ≥ 85%
- 禁止使用 `print()` 輸出 debug 資訊，改用 `logging`
- 所有 async 函式須用 `asyncio`，禁止 `threading` 混用

### C / C99（`ota-protocol/c/`、`device-fw/`）

- 標準：**C99**（裝置端），禁止 C++ 特性
- 禁止：`malloc`、`free`、`realloc`、`calloc`
- 禁止：VLA（Variable Length Array）
- 必要：所有函式回傳錯誤碼（`OTA_Status` enum），禁止靜默失敗
- 必要：header guard `#ifndef OTA_XXX_H / #define OTA_XXX_H / #endif`
- Makefile 必須包含 `make test` target（PC stub test）

### React / TypeScript（`web-portal/`）

- TypeScript strict mode
- 無 `any` 型別
- API 呼叫統一透過 React Query，JWT token 存 memory（禁止 localStorage）
- 元件以 function component + hooks 實作

---

## 測試規範

- **每個模組**都必須有對應的 unit tests
- **Server API** 每個 endpoint 至少測試：成功路徑、缺少權限（403）、無效參數（422）
- **CompatibilityChecker** 六條規則每條都要有正向與負向 test case
- **PackagerService** 四種 Profile 各有獨立 test，驗證 magic、manifest parse、payload 長度
- **整合測試** 使用 Docker Compose 啟動真實 Server + DB，禁止 mock DB

---

## 禁止事項（全域）

| ❌ 禁止 | ✅ 替代方案 |
|---------|-----------|
| 私鑰明文存入 DB | AES-256-GCM 加密後存入 |
| JWT secret hardcode | 環境變數 `JWT_SECRET` |
| `print()` debug | `logging.getLogger(__name__)` |
| 跨 Profile 混用演算法 | 嚴格依照 Profile 對應表 |
| 裝置端 C 使用 `malloc` | 靜態陣列或 stack 分配 |
| `localStorage` 存 token | React memory state |
| 未測試的 API endpoint | 所有 endpoint 均需 unit test |
| 版本號降級 | Server 驗證規則 RULE-01 強制阻擋 |

---

## 子模組 CLAUDE.md 索引

每個子目錄都有自己的 `CLAUDE.md`，內含該模組的細節指令：

| 路徑 | 對應任務 | 關鍵指令 |
|------|---------|---------|
| `ota-server/CLAUDE.md` | TASK-01/02/03 | DB migration 流程、API 命名規範、非同步封裝任務 |
| `ota-protocol/CLAUDE.md` | TASK-04 | 封包 encode/decode、CRC 實作、8051 限制 |
| `host-app/CLAUDE.md` | TASK-05/06 | Transport adapter 介面、OTAUpdater 狀態機、PyInstaller |
| `device-fw/CLAUDE.md` | TASK-07A/B/C/D | HAL 注入方式、Flash 佈局、各產品 crypto 函式庫 |
| `factory-tools/CLAUDE.md` | TASK-08 | 各產品注入方式、工廠 API、Batch CSV |
| `web-portal/CLAUDE.md` | TASK-09 | 勾選清單動態過濾、相容性核對 Accordion、API hook |
| `tests/CLAUDE.md` | TASK-10 | Docker Compose fixture、E2E 測試情境、CI pipeline |
