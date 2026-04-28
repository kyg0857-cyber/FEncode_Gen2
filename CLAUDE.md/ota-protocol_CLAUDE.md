# CLAUDE.md — ota-protocol/

> 閱讀本文件前請先閱讀根目錄 `CLAUDE.md`。
> 對應任務：**TASK-04**

---

## 模組定位

`ota-protocol/` 是整個系統的**共用基礎**，被以下模組依賴：
- `host-app/`（Python 版本）
- `device-fw/`（C 版本）

**此模組不依賴任何其他子模組**，可第一批並行開發。

---

## 目錄結構

```
ota-protocol/
├── python/
│   ├── ota_protocol/
│   │   ├── __init__.py
│   │   ├── packet.py       ← encode_packet / decode_packet / PacketError
│   │   ├── session.py      ← OTASession 狀態機
│   │   └── commands.py     ← CMD 常數定義
│   ├── tests/
│   │   ├── test_packet.py
│   │   └── test_session.py
│   └── pyproject.toml
└── c/
    ├── ota_proto.h          ← Cortex-M / Cortex-A 版本
    ├── ota_proto.c
    ├── ota_proto_8051.h     ← 8051 子集（Keil C51 相容）
    ├── ota_proto_8051.c
    ├── test_stub/           ← PC 端 stub test（gcc 可編譯）
    │   ├── main.c
    │   └── Makefile
    └── Makefile
```

---

## CMD 常數（Python + C 必須一致）

```python
# commands.py
CMD_HELLO_REQ   = 0x01
CMD_HELLO_RESP  = 0x02
CMD_INFO_REQ    = 0x03
CMD_INFO_RESP   = 0x04
CMD_CHUNK_REQ   = 0x05
CMD_CHUNK_RESP  = 0x06
CMD_VERIFY_REQ  = 0x07
CMD_VERIFY_RESP = 0x08
CMD_APPLY_REQ   = 0x09
CMD_APPLY_RESP  = 0x0A
CMD_ACK         = 0xF0
CMD_NAK         = 0xF1
CMD_ABORT       = 0xFF

SOF = 0xAA
EOF = 0x55
```

---

## packet.py 介面規範

```python
def encode_packet(cmd: int, payload: bytes) -> bytes:
    """
    組裝完整封包：SOF | CMD | LENGTH[2 LE] | PAYLOAD | CRC16[2 LE] | EOF
    Raises: PacketError if payload > 65535 bytes
    """

def decode_packet(data: bytes) -> tuple[int, bytes]:
    """
    解析封包，回傳 (cmd, payload)
    Raises:
        PacketError if SOF/EOF 不符
        PacketError if CRC 驗證失敗
        PacketError if LENGTH 與實際長度不符
    """

class PacketError(Exception):
    pass
```

CRC-16 必須使用 CCITT 多項式（`0x1021`，初始值 `0xFFFF`）。

---

## session.py 介面規範

```python
class OTASession:
    def __init__(
        self,
        transport,          # TransportBase instance
        package_path: str,
        timeout: float = 30.0,
        max_retry: int = 3,
        on_progress: Callable[[float, str], None] | None = None,
    ): ...

    async def run(self) -> SessionResult: ...
    async def abort(self, reason: int = 0x01) -> None: ...

    # 狀態機轉換：IDLE → HELLO → INFO → CHUNKING → VERIFY → APPLY → DONE
    # 任一步驟超時或 NAK 超過 max_retry 次 → 發送 ABORT，raise SessionError
```

HELLO_REQ payload 必須包含 `supported_profiles` bitmask：
- bit 0 = Profile A，bit 1 = Profile B，bit 2 = Profile C1，bit 3 = Profile C2

---

## C 版本（ota_proto.h）介面規範

```c
/* 回傳值 */
typedef enum {
    OTA_OK          = 0,
    OTA_ERR_SOF     = 1,
    OTA_ERR_EOF     = 2,
    OTA_ERR_CRC     = 3,
    OTA_ERR_LENGTH  = 4,
    OTA_ERR_OVERFLOW= 5,
    OTA_ERR_PARAM   = 6,
} OTA_Status;

/* 封包結構（靜態 buffer，禁止動態分配）*/
typedef struct {
    uint8_t  cmd;
    uint16_t payload_len;
    uint8_t  payload[OTA_MAX_PAYLOAD]; /* 編譯期決定大小 */
} OTA_Packet;

OTA_Status ota_encode_packet(
    uint8_t cmd,
    const uint8_t *payload, uint16_t payload_len,
    uint8_t *out_buf, uint16_t *out_len
);

OTA_Status ota_decode_packet(
    const uint8_t *buf, uint16_t buf_len,
    OTA_Packet *out_packet
);

uint16_t crc16_ccitt(const uint8_t *data, uint16_t len);
```

`OTA_MAX_PAYLOAD` 在標準版為 `4096`，8051 子集版為 `128`。

---

## 8051 子集（ota_proto_8051）額外限制

實作 `ota_proto_8051.h / .c` 時，必須：

- 所有常數查表（CRC table、S-box）以 `__code` 修飾放 ROM
- 所有工作 buffer 以 `__xdata` 修飾放 external RAM
- `OTA_MAX_PAYLOAD_8051 = 128`（固定，不可更改）
- `chunk_index` 型別為 `uint8_t`（對應最多 255 chunks × 128B = 32 KB binary）
- CRC-16 採查表法：
  ```c
  __code const uint16_t crc16_table[256] = { ... }; /* 256 entries */
  ```
- 封包解析以逐 byte 方式進行，禁止 struct cast / memcpy 整塊解析

---

## 測試規範（此模組）

### Python

```python
# test_packet.py 必要測試案例
def test_encode_decode_roundtrip_all_cmds()   # 每個 CMD 都測一遍
def test_crc_error_raises_packet_error()       # 篡改 CRC 後 decode 應拋出
def test_sof_mismatch_raises_packet_error()
def test_eof_mismatch_raises_packet_error()
def test_length_mismatch_raises_packet_error()
def test_max_payload_size()                    # 65535 bytes payload

# test_session.py 必要測試案例
def test_happy_path_with_mock_transport()      # 完整流程
def test_nak_triggers_retry()                  # NAK 後重試同一 chunk
def test_max_retry_exceeded_raises()           # 超過 3 次 NAK → SessionError
def test_timeout_sends_abort()
def test_verify_fail_raises()
```

### C（PC stub test）

```bash
make test   # 編譯 + 執行 test_stub/main.c
# 必須涵蓋：encode/decode 往返、CRC 錯誤、overflow 保護
```
