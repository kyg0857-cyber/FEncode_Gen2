# CLAUDE.md — ota-server/

> 閱讀本文件前請先閱讀根目錄 `CLAUDE.md`。
> 本文件針對 `ota-server/` 模組的細節指令。
> 對應任務：**TASK-01、TASK-02、TASK-03、TASK-08（工廠 API 部分）**

---

## 技術棧

| 項目 | 選擇 |
|------|------|
| 語言 | Python 3.11+ |
| Web 框架 | FastAPI（async） |
| ORM | SQLAlchemy 2.0（async engine） |
| 資料庫 | PostgreSQL 15 |
| Migration | Alembic |
| 快取 / Session | Redis（`redis-py` asyncio） |
| 加密函式庫 | `cryptography` 套件（PyCA） |
| 任務佇列 | `asyncio.create_task`（封裝任務）或 Celery（若需水平擴展） |
| 測試 | pytest + pytest-asyncio + httpx（AsyncClient） |
| Linter | ruff |
| 型別檢查 | mypy --strict |

---

## 目錄結構

```
ota-server/
├── app/
│   ├── main.py                 ← FastAPI app 初始化、lifespan、middleware
│   ├── database.py             ← async engine、SessionLocal、get_db Depends
│   ├── config.py               ← pydantic-settings，從環境變數讀取
│   ├── models/
│   │   ├── __init__.py
│   │   ├── user.py             ← User, Department
│   │   ├── product.py          ← Product
│   │   ├── key_pair.py         ← KeyPair
│   │   ├── key_request.py      ← KeyRequest
│   │   ├── firmware.py         ← FirmwarePackage
│   │   ├── device.py           ← Device
│   │   ├── update_log.py       ← UpdateLog
│   │   └── factory_log.py      ← FactoryLog
│   ├── schemas/
│   │   ├── key_request.py      ← KeyRequestCreate, KeyRequestResponse, CryptoProfile
│   │   ├── firmware.py         ← FirmwareUpload, VersionInfo, FirmwareResponse
│   │   ├── device.py
│   │   └── factory.py
│   ├── routers/
│   │   ├── auth.py             ← POST /auth/login, POST /auth/refresh
│   │   ├── key_requests.py     ← /api/v1/key-requests
│   │   ├── firmware.py         ← /api/v1/firmware
│   │   ├── products.py         ← /api/v1/products
│   │   ├── devices.py          ← /api/v1/devices
│   │   └── factory.py          ← /api/v1/factory
│   ├── services/
│   │   ├── key_service.py      ← 金鑰生成、加解密、輪換
│   │   ├── compatibility_checker.py  ← 六條自動規則
│   │   ├── version_validator.py      ← 版本資訊六條規則
│   │   ├── packager.py               ← Profile A/B/C1/C2 封裝
│   │   └── notification.py           ← email / webhook stub
│   └── auth/
│       ├── jwt.py              ← 生成、驗證 JWT
│       └── rbac.py             ← role_required(roles) Depends factory
├── alembic/
│   ├── env.py
│   └── versions/
├── tests/
│   ├── conftest.py             ← DB fixture（使用獨立 test DB）
│   ├── test_key_requests.py
│   ├── test_compatibility_checker.py
│   ├── test_packager.py
│   ├── test_version_validator.py
│   ├── test_firmware.py
│   ├── test_rbac.py
│   └── test_factory.py
├── Dockerfile
├── docker-compose.yml
├── pyproject.toml
└── requirements.txt
```

---

## 實作順序（TASK-01 → 02 → 03）

```
1. 先建立 database.py + config.py + models/（TASK-01）
2. Alembic init_db migration
3. auth/jwt.py + auth/rbac.py
4. routers/auth.py（登入 / 刷新 token）
5. CompatibilityChecker（TASK-02）→ 先寫 unit test 再實作
6. routers/key_requests.py + services/key_service.py（TASK-02）
7. VersionValidator（TASK-03）→ 先寫 unit test 再實作
8. PackagerService（TASK-03）
9. routers/firmware.py（TASK-03）
10. routers/factory.py + factory API（TASK-08 server side）
```

---

## ORM 模型實作規範

- 所有模型繼承自 `Base = declarative_base()`
- 所有 `id` 欄位使用 `UUID` 型別（`server_default=text("gen_random_uuid()")`）
- `created_at` 欄位一律 `server_default=func.now()`
- ENUM 欄位使用 SQLAlchemy `Enum` 型別，並在 Postgres 建立對應 enum type
- 外鍵必須加 `ForeignKey`，並設定 `ondelete` 行為（通常 `RESTRICT`）

---

## CompatibilityChecker 規則實作細節

```python
# app/services/compatibility_checker.py

CRYPTO_CODE_SIZE_KB = {
    "A": 100,   # mbedTLS full
    "B": 20,    # mbedTLS minimal
    "C1": 8,    # micro-ecc + mini-sha256
    "C2": 3,    # AES 查表 + CMAC
}

CRYPTO_RAM_KB = {
    "A": 32,
    "B": 12,
    "C1": 3,
    "C2": 1,    # 0.5 KB，保守取 1
}

ALLOWED_PROFILES = {
    "high":      ["A"],
    "low":       ["B"],
    "ultralow":  ["C1", "C2"],
}
```

RULE-06 解密時間估算：
- 無 HW AES 的 Profile A @ 100 MHz → 預估 > 30s，應 FAIL
- 有 HW AES 則忽略此規則

---

## PackagerService 實作細節

```python
# app/services/packager.py

OTAPKG_MAGIC = b"OTAP"
OTAPKG_FORMAT_VERSION = 4  # uint16 LE = 0x0004

# Profile A payload 固定 overhead
PROFILE_A_OVERHEAD = 512 + 12 + 16   # enc_sk + IV + tag
# Profile B payload 固定 overhead
PROFILE_B_OVERHEAD = 64 + 12 + 16    # eph_pub + IV + tag
# Profile C1 payload 固定 overhead
PROFILE_C1_OVERHEAD = 32 + 16 + 32   # eph_pub + IV + HMAC
# Profile C2 payload 固定 overhead
PROFILE_C2_OVERHEAD = 8 + 16 + 16    # serial + IV + CMAC
```

封裝任務應以 `asyncio.create_task()` 非同步執行，完成後更新 `FirmwarePackage.status`：
`pending_validation → (驗證通過) → packaging → ready`

---

## API 命名規範

- 所有路由前綴：`/api/v1/`
- 路由使用 kebab-case：`/key-requests`、`/key-requests/{id}/approve`
- Response 使用 Pydantic model，禁止回傳 ORM 物件
- 分頁參數：`?page=1&per_page=20`
- 篩選參數：`?status=pending&product_id=xxx`

---

## 非同步封裝任務注意事項

- 封裝任務執行時，`FirmwarePackage.status = "packaging"`
- 任務失敗時，`status = "error"`，`validation_errors_json` 寫入錯誤訊息
- 私鑰解密（用於封裝）只在記憶體中存在，不可 log、不可放入 exception message
- 若封裝任務需 > 60s，考慮改用 Celery + Redis

---

## Alembic 使用規範

- 每次新增欄位 / 修改模型，必須產生新的 migration：
  ```bash
  alembic revision --autogenerate -m "add_xxx_field"
  ```
- Migration 檔案合併到 PR 前必須 review，確認無 data loss 操作
- 測試環境使用獨立 DB，不使用 `alembic downgrade`（只 upgrade）

---

## 測試規範（此模組）

```python
# tests/conftest.py 骨架
@pytest.fixture
async def db_session():
    # 使用 TEST_DATABASE_URL，每個 test 用 transaction rollback 隔離
    ...

@pytest.fixture
async def client(db_session):
    # httpx.AsyncClient + FastAPI app
    ...

@pytest.fixture
async def fw_engineer_token(client):
    # 建立測試帳號，取得 JWT
    ...

@pytest.fixture
async def key_manager_token(client):
    ...
```

每個 router 測試至少覆蓋：
1. 正常路徑（201 / 200）
2. 無 token（401）
3. 角色不符（403）
4. 缺少必填欄位（422）
5. 業務邏輯錯誤（400 / 409）
