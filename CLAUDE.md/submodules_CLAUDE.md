# CLAUDE.md — host-app/

> 閱讀本文件前請先閱讀根目錄 `CLAUDE.md`。
> 對應任務：**TASK-05、TASK-06**
> 依賴：`ota-protocol/python/`（TASK-04 完成後）

---

## 技術棧

| 項目 | 選擇 |
|------|------|
| 語言 | Python 3.11+，asyncio |
| 串列埠 | pyserial-asyncio |
| USB | pyusb / hidapi |
| BLE | bleak（骨架，實作可為 TODO） |
| CAN | python-can（骨架，實作可為 TODO） |
| CLI | Click + rich（進度條） |
| GUI | tkinter（標準庫，無需安裝） |
| 打包 | PyInstaller |

---

## Transport 抽象層規範（TASK-05）

```python
# transport/base.py
class TransportBase(ABC):
    @abstractmethod
    async def connect(self, **kwargs) -> None: ...

    @abstractmethod
    async def disconnect(self) -> None: ...

    @abstractmethod
    async def send(self, data: bytes) -> None: ...

    @abstractmethod
    async def recv(self, length: int, timeout: float) -> bytes:
        """
        讀取指定長度的資料。
        若 timeout 內未收到足夠資料，raise TransportTimeoutError。
        """

    @property
    @abstractmethod
    def is_connected(self) -> bool: ...
```

**Transport adapter 禁止包含任何 OTA 協議邏輯**，只負責位元組的收發。

---

## 產品 Preset（TASK-06）

```python
# app/product_presets.py
PRODUCT_PRESETS: dict[str, dict] = {
    "VW3620":   {"transport": "ethernet", "profile": "A",  "port": 5000, "chunk_size": 4096},
    "VE8962":   {"transport": "ethernet", "profile": "A",  "port": 5000, "chunk_size": 4096},
    "VP2420":   {"transport": "uart",     "profile": "B",  "baudrate": 115200, "chunk_size": 1024},
    "CL6708":   {"transport": "uart",     "profile": "C1", "baudrate": 115200, "chunk_size": 256},
    "UCE32100": {"transport": "uart",     "profile": "C2", "baudrate": 9600,   "chunk_size": 128},
}
```

---

## CLI 指令規範

```bash
ota-tool update \
  --product VE8962 \                 # 使用 preset（自動填入 transport / profile）
  --host 192.168.1.100 \
  --package ./firmware.otapkg

ota-tool update \
  --transport uart --port COM3 \     # 手動指定，不使用 preset
  --baudrate 115200 \
  --profile B \
  --package ./firmware.otapkg

ota-tool list-devices --transport uart
ota-tool verify-package --package ./firmware.otapkg
ota-tool products list
ota-tool products info VW3620
```

---

## OTAUpdater 狀態機

```python
# app/ota_updater.py
async def run(self, on_progress: Callable[[float, str], None]) -> UpdateResult:
    steps = [
        self._load_package,     # 0–5%
        self._connect,          # 5–10%
        self._handshake,        # 10–15%
        self._negotiate_info,   # 15–20%
        self._transfer_chunks,  # 20–90%（每個 chunk 更新進度）
        self._verify,           # 90–95%
        self._apply,            # 95–100%
    ]
```

---

## PyInstaller 打包

```
# host_app.spec
a = Analysis(['cli.py'], ...)
# 目標：
#   Windows → ota-tool.exe
#   macOS   → ota-tool（Universal binary）
#   Linux   → ota-tool（ELF）
# 禁止：onedir 模式（必須 onefile）
```

---

---

# CLAUDE.md — factory-tools/

> 閱讀本文件前請先閱讀根目錄 `CLAUDE.md`。
> 對應任務：**TASK-08**
> 依賴：`ota-protocol/python/`、`ota-server/`（工廠 API）

---

## 兩個工具

### 1. Key Injector Tool（`key_injector.py`）

各產品注入方式（`--product` 參數自動選擇）：

| 產品 | 注入方式 | 底層工具 |
|------|---------|---------|
| VW3620 | SE050 I2C | `se050_write` stub（實際需 SE SDK） |
| VE8962 | Flash 保護區段 | openocd subprocess |
| VP2420 | STM32 Option Bytes + PCROP | pyocd subprocess |
| CL6708 | Flash Config bit | nuvoton-isp subprocess |
| UCE32100 | Flash Code Lock（STM32F2 RDP / 8051） | openocd / ISP subprocess |

UCE32100 的 C2（PSK）方案需額外步驟：
```python
# PSK 透過加密通道取得（不走公鑰路徑）
psk_resp = server.get_psk(product_model, serial_number)
# psk_resp 為 AES-256-GCM 加密的 16 bytes PSK
# 解密後直接燒錄，禁止寫入任何 log 或 temp file
```

---

### 2. OTA Test Tool（`ota_tester.py`）

工廠測試包為 1-chunk 最小包（Server 端預先封裝於 `GET /api/v1/factory/test_package/{model}`）。

各產品 chunk_size 設定：
```python
FACTORY_TEST_CONFIG = {
    "VW3620":   {"chunk_size": 4096, "sla_sec": 30,  "transport": "ethernet"},
    "VE8962":   {"chunk_size": 4096, "sla_sec": 30,  "transport": "ethernet"},
    "VP2420":   {"chunk_size": 1024, "sla_sec": 60,  "transport": "uart"},
    "CL6708":   {"chunk_size": 256,  "sla_sec": 120, "transport": "uart"},
    "UCE32100": {"chunk_size": 128,  "sla_sec": 180, "transport": "uart"},
}
```

---

## 工廠 Server API（在 `ota-server/routers/factory.py` 實作）

```
GET  /api/v1/factory/key/{product_model}/{serial_number}
     權限: factory
     回傳: { public_key_pem: str, key_version: str }

POST /api/v1/factory/psk/{product_model}/{serial_number}
     權限: factory（僅 C2 產品）
     回傳: { psk_encrypted: str, iv: str, tag: str }
     注意: PSK 以 AES-256-GCM 加密，key = FACTORY_PSK_ENCRYPTION_KEY

POST /api/v1/factory/inject_result
     body: { serial_number, product_id, station, status, detail }

GET  /api/v1/factory/test_package/{product_model}
     回傳: .otapkg binary（1-chunk 測試包）

POST /api/v1/factory/ota_test_result
     body: { serial_number, result, duration_sec, transport }

GET  /api/v1/factory/report/{product_model}?date=2026-04-27
     回傳: { total, passed, failed, pass_rate }
```

---

---

# CLAUDE.md — web-portal/

> 閱讀本文件前請先閱讀根目錄 `CLAUDE.md`。
> 對應任務：**TASK-09**
> 依賴：`ota-server/`（所有 API 須先完成）

---

## 技術棧

| 項目 | 選擇 |
|------|------|
| 框架 | React 18 |
| 語言 | TypeScript 5（strict mode） |
| 樣式 | Tailwind CSS |
| 狀態管理 | React Query v5（API 呼叫）+ Zustand（全域 UI 狀態） |
| 路由 | React Router v6 |
| 表單 | React Hook Form + Zod（驗證） |
| HTTP | axios（配置 baseURL + JWT interceptor） |

---

## 路由結構

```
/login                         → 登入頁
/dashboard                     → 首頁（依 role 顯示不同 widget）
/key-requests                  → 申請列表（fw/sw: 看自己；key_manager: 看全部）
/key-requests/new              → 申請表單（勾選清單）
/key-requests/:id              → 申請詳情
/key-requests/:id/review       → 審核頁（key_manager 專用）
/firmware                      → 韌體列表
/firmware/upload               → 上傳表單
/firmware/:id                  → 版本詳情
/firmware/:id/release          → 版本審核（key_manager 專用）
/devices                       → 裝置列表
/factory                       → 工廠儀表板（factory 專用）
```

---

## 申請表單動態邏輯（關鍵）

架構等級選擇後，**動態過濾可選演算法**：

```typescript
// 架構 → 允許的非對稱演算法
const ARCH_ALGO_MAP = {
  high:     ["RSA-4096"],
  low:      ["ECC-P256"],
  ultralow: ["X25519", "PSK"],
} as const;

// 架構 → 允許的對稱演算法
const ARCH_SYMMETRIC_MAP = {
  high:     ["AES-256-GCM"],
  low:      ["AES-128-GCM"],
  ultralow: ["AES-128-CTR+HMAC", "AES-128-CTR+CMAC"],
} as const;
```

MCU 型號輸入後，呼叫估算 API：
```typescript
GET /api/v1/key-requests/estimate_compat?
    arch=ultralow&profile=C1&flash_kb=512&ram_kb=64
```
回傳即時顯示 Flash / RAM / 解密時間估算。

---

## 相容性核對清單（研管審核頁）

以 Accordion 展開，每個 Section 填完才可展開下一個：

```
Section A：Flash 資源   → 5 個 input + 計算結果
Section B：RAM 資源     → 5 個 input + 計算結果
Section C：效能         → benchmark 填入 + SLA 比對
Section D：安全性       → checkbox 清單（6 項）
Section E：傳輸         → checkbox 清單（3 項）
```

**全部 Section 填寫完畢** → 核准按鈕解鎖。
任一 Section 有紅色項目 → 核准按鈕禁用，必須先處理。

---

## JWT Token 管理規範

- Token 存於 **React memory state**（Zustand store），禁止 `localStorage` / `sessionStorage`
- Refresh token 以 `httpOnly cookie` 傳遞（由後端設定）
- axios interceptor 自動在 request header 加入 `Authorization: Bearer <token>`
- 401 response → 自動嘗試 refresh → 失敗則跳至 `/login`

---

---

# CLAUDE.md — tests/

> 閱讀本文件前請先閱讀根目錄 `CLAUDE.md`。
> 對應任務：**TASK-10**
> 依賴：所有其他模組

---

## 測試環境啟動

```bash
# 啟動所有依賴服務
docker compose -f docker-compose.test.yml up -d

# 執行測試
pytest tests/ -v --tb=short

# 關閉並清理
docker compose -f docker-compose.test.yml down -v
```

---

## conftest.py Fixture 骨架

```python
@pytest.fixture(scope="session")
def ota_server():
    """啟動 Docker Compose，等待健康檢查通過"""
    subprocess.run(["docker", "compose", "-f", "docker-compose.test.yml", "up", "-d"])
    wait_for_healthy("http://localhost:8000/health")
    yield
    subprocess.run(["docker", "compose", "-f", "docker-compose.test.yml", "down", "-v"])

@pytest.fixture
async def product_with_keys(ota_server) -> dict:
    """建立 test product + 申請並核准金鑰對"""
    ...

@pytest.fixture
def mock_transport_pair():
    """
    回傳 (host_transport, device_transport) 一對
    host 端 send → device 端 recv，反之亦然（in-memory pipe）
    """
    ...
```

---

## 必要測試案例清單

### test_e2e_happy_path.py
- [ ] Profile A 完整 OTA 流程（VW3620 preset）
- [ ] Profile B 完整 OTA 流程（VP2420 preset）
- [ ] Profile C1 完整 OTA 流程（CL6708，chunk_size=256）
- [ ] Profile C2 完整 OTA 流程（UCE32100，chunk_size=128）

### test_e2e_error_recovery.py
- [ ] chunk 傳輸第 5 個中斷後 retry 成功
- [ ] 連續 3 次 NAK → SessionError
- [ ] VERIFY_RESP 返回 SHA256_FAIL
- [ ] APPLY_RESP 返回 FLASH_FAIL

### test_security.py
- [ ] 錯誤 product 的公鑰解密應失敗
- [ ] 版本降級（舊版 .otapkg）Server 拒絕 approve
- [ ] .otapkg magic 錯誤 → InvalidPackageError
- [ ] 篡改 manifest HMAC → InvalidPackageError

### test_department_workflow.py
- [ ] fw_engineer 申請 → key_manager 核准 → 公鑰格式正確
- [ ] fw_engineer 上傳 binary → key_manager 核准 → sw_engineer 下載

### test_crypto_profiles.py
- [ ] 同一 binary 四種 Profile 封裝後解密結果一致
- [ ] Profile A payload 長度 = 512+12+fw_size+16
- [ ] Profile C2 payload 長度 = 8+16+fw_size+16

### test_rbac.py
- [ ] factory 帳號 POST /firmware/upload → 403
- [ ] sw_engineer POST /key-requests/{id}/approve → 403
- [ ] 未登入任何 API → 401

### test_compatibility_checker.py
- [ ] RULE-01：8051 申請 RSA-4096 → auto_rejected
- [ ] RULE-01：high 架構申請 X25519 → auto_rejected
- [ ] RULE-02：Flash 不足 → auto_rejected（RULE-02）
- [ ] RULE-03：RAM 不足 → auto_rejected（RULE-03）
- [ ] RULE-05：高配無 SE → need_review（非 rejected）
- [ ] RULE-06：Profile A + 無 HW AES + 慢速 MCU → fail

---

## CI Pipeline（.github/workflows/ci.yml）

```yaml
jobs:
  lint:
    steps:
      - ruff check .
      - mypy ota-server/ host-app/ factory-tools/

  unit-tests:
    steps:
      - pytest ota-server/tests/ --cov=app --cov-fail-under=85
      - pytest ota-protocol/python/tests/
      - pytest host-app/tests/
      - make -C ota-protocol/c test      # C stub test
      - make -C device-fw/vp2420 test   # STM32 PC stub test
      - make -C device-fw/cl6708 test
      - make -C device-fw/uce32100 test

  build-docker:
    steps:
      - docker compose build

  integration-tests:
    needs: [unit-tests, build-docker]
    steps:
      - docker compose -f docker-compose.test.yml up -d
      - pytest tests/ -v
      - docker compose -f docker-compose.test.yml down -v

  security-scan:
    steps:
      - bandit -r ota-server/ host-app/ factory-tools/
      - safety check
```
