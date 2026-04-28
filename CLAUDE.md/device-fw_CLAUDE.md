# CLAUDE.md — device-fw/

> 閱讀本文件前請先閱讀根目錄 `CLAUDE.md`。
> 對應任務：**TASK-07A / 07B / 07C / 07D**
> 依賴：`ota-protocol/c/`（必須先完成 TASK-04）

---

## 子目錄與對應產品

| 目錄 | 產品 | Profile | MCU | OS |
|------|------|---------|-----|----|
| `vw3620/` | VW3620 | A | Cortex-A / Linux | Linux userspace |
| `ve8962/` | VE8962 | A | Cortex-A / Linux | Linux userspace |
| `vp2420/` | VP2420 | B | STM32F7 | FreeRTOS |
| `cl6708/` | CL6708 | C1 | NUC97X / STM32F0 | bare-metal |
| `uce32100/` | UCE32100 | C2 (PSK) | STM32F2 / 8051 | bare-metal |
| `common/` | 共用 | — | — | HAL 介面定義 |

---

## 共用 HAL 介面（common/）

所有產品共用以下 HAL header，各自提供實作：

### `common/flash_hal.h`

```c
typedef struct {
    /* 回傳 0 = OK，非零 = 錯誤碼 */
    int (*erase_sector)(uint32_t addr, uint32_t size);
    int (*write)(uint32_t addr, const uint8_t *data, uint32_t len);
    int (*read)(uint32_t addr, uint8_t *buf, uint32_t len);
} FlashHAL;
```

### `common/crypto_hal.h`

```c
typedef struct {
    /* Profile A / B / C1 用 */
    int (*asymmetric_decrypt)(
        const uint8_t *enc_key, uint32_t enc_key_len,
        uint8_t *out_session_key
    );
    int (*symmetric_decrypt)(
        const uint8_t *key, const uint8_t *iv,
        const uint8_t *ciphertext, uint32_t ct_len,
        const uint8_t *tag_or_mac,
        uint8_t *plaintext
    );
    int (*sha256)(
        const uint8_t *data, uint32_t len,
        uint8_t *out_hash
    );
} CryptoHAL;

/* 從受保護 Flash / OTP 讀取私鑰或 PSK（只讀，不可複製至外部）*/
void secure_key_read(uint8_t *buf, uint32_t len);
```

> **規則**：`secure_key_read` 讀出的內容只可在 `CryptoHAL.asymmetric_decrypt` 內部使用，不可傳遞給其他函式，不可 log，不可寫入任何非 stack 記憶體。

---

## OTA_Control_Block（所有產品共用）

```c
/* 位於固定 Flash 地址，由 bootloader 讀寫 */
typedef struct __attribute__((packed)) {
    uint32_t magic;         /* 0xBAADF00D */
    uint8_t  pending_bank;  /* 0=Bank_A, 1=Bank_B */
    uint32_t fw_size;
    uint8_t  sha256[32];
    uint8_t  verified;      /* 0xFF=未驗證, 0x01=OK, 0x00=FAIL */
    uint32_t boot_count;    /* 超過 3 次未確認 → rollback */
    uint32_t fw_version;    /* packed version（major<<16|minor<<8|patch） */
    uint8_t  reserved[16];
} OTA_Control_Block;
```

Boot 選擇邏輯：
```
if magic == 0xBAADF00D
  && verified == 0x01
  && boot_count < 3
  → jump to pending_bank
  → boot_count++
else
  → jump to primary_bank（Bank_A）
  → 若 pending_bank != 0 且 verified == 0xFF → 標記 verified = 0x00（FAIL）
```

新韌體首次成功啟動後，Application 必須呼叫 `ota_confirm_boot()` 將 `verified` 設為 `0x01`，`boot_count` 歸零。

---

## TASK-07A / 07B — Profile A（VW3620 / VE8962）

```
目錄：device-fw/vw3620/ 和 device-fw/ve8962/
語言：C（Linux userspace），使用 mbedTLS 3.x full build
```

**VW3620 vs VE8962 的差異僅在金鑰儲存**，透過 compile-time define 切換：

```c
/* CryptoHAL 實作 */
#ifdef TARGET_VW3620
  /* secure_key_read → 讀取 SE050 via I2C（呼叫 se050_read stub）*/
#elif defined(TARGET_VE8962)
  /* secure_key_read → 讀取 Flash protected region */
#endif
```

兩者共用同一套 `bootloader/crypto_profile_a.c`：
```
decrypt_package_a(pkg_buf, pkg_len, out_buf, out_len)
  → parse .otapkg manifest
  → secure_key_read 取私鑰
  → RSA-4096-OAEP 解密 session_key
  → AES-256-GCM 解密 firmware
  → SHA-256 驗證
```

---

## TASK-07B — Profile B（VP2420 / STM32F7）

```
目錄：device-fw/vp2420/
語言：C99，mbedTLS 3.x minimal config
RTOS：FreeRTOS（OTA Receiver 以 Task 實作）
```

STM32F7 Flash 佈局建議：
```
0x0800_0000  Sector 0–1   Bootloader（≤ 128 KB）
0x0802_0000  Sector 2     OTA_Control_Block（16 KB）
0x0802_4000  Sector 3–7   Bank A（Application，≤ 448 KB）
0x0810_0000  Sector 8–11  Bank B（OTA 接收區）
```

FreeRTOS Task 設計：
```c
/* OTA_ReceiverTask：接收 UART/USB 資料，放入 xQueue */
void OTA_ReceiverTask(void *param);
/* OTA_ProcessorTask：從 xQueue 取 chunk，解密寫 Flash */
void OTA_ProcessorTask(void *param);
```

---

## TASK-07C — Profile C1（CL6708 / NUC97X）

```
目錄：device-fw/cl6708/
語言：C99，bare-metal polling loop
加密庫：tweetnacl（X25519）+ mini-sha256
```

加密庫 code size 預算：
```
tweetnacl X25519：~4 KB
mini-sha256     ：~2 KB
aes128-ctr      ：~1 KB
hmac-sha256     ：~1 KB
─────────────────────────
合計            ：~8 KB（上限）
```

私鑰（X25519 32 bytes）儲存於 Flash Config 保護區段：
```c
#define DEVICE_PRIVKEY_FLASH_ADDR  0x1FFF_F000  /* NUC97X 範例地址 */
void secure_key_read(uint8_t *buf, uint32_t len) {
    /* 從保護區讀取，Config bit 鎖定後外部無法讀取 */
    memcpy(buf, (void *)DEVICE_PRIVKEY_FLASH_ADDR, len);
}
```

---

## TASK-07D — Profile C2（UCE32100 / 8051，PSK）

```
目錄：device-fw/uce32100/
語言：C51（Keil C51 相容）
加密：AES-128 查表法（code ≤ 3 KB）+ AES-CMAC-128
```

**ROM / RAM 預算（嚴格）**：

| 模組 | Code（ROM） | Data（xdata） |
|------|------------|--------------|
| AES-128 S-box 查表 | 1024 B | 0 |
| AES-128 CTR 邏輯 | 512 B | 16 B（state） |
| AES-CMAC | 256 B | 32 B |
| CRC-16 查表 | 512 B | 0 |
| OTA 狀態機 | 512 B | 128 B（chunk buf，xdata）|
| PSK 讀取 stub | 64 B | 0 |
| **合計** | **~2.9 KB** | **~176 B** |

PSK 儲存於 Code Flash 固定地址（工廠燒錄）：
```c
__code const uint8_t DEVICE_PSK[16] = {
    0xFF, 0xFF, ..., 0xFF  /* 出廠預設全 0xFF，工廠程式覆寫 */
};
```

> **PSK 注意事項**：PSK 一旦燒錄，Code Lock 啟用後外部無法讀取。
> 金鑰輪換需整台重新燒錄（需維修站），設計時應告知產品規劃。

---

## 通用實作守則

1. **每個功能函式都回傳 `OTA_Status`**，禁止回傳 void 且靜默失敗。
2. **所有 buffer size 以 `#define` 常數定義**，禁止 magic number。
3. **Flash 寫入前必須先 erase**，erase 失敗應立即回傳錯誤。
4. **SHA-256 驗證失敗時，禁止更新 `OTA_Control_Block`**，應回傳 `VERIFY_RESP` status=1。
5. **Rollback 保護**：`boot_count >= 3` 且 `verified != 0x01` 時，強制跳回 Bank A，不更新 control block。

---

## PC Stub Test 規範

每個子目錄必須提供 PC stub test，可用 `gcc` 在 x86 編譯執行：

```makefile
# Makefile
test: stub_test
    ./stub_test
    @echo "PASS"

stub_test: test_stub/main.c $(SRCS)
    gcc -DSTUB_TEST -I. $(SRCS) test_stub/main.c -o stub_test -lm
```

stub test 至少涵蓋：
- 從 mock `.otapkg` 解密，驗證輸出與原始 binary 一致
- SHA-256 / HMAC / CMAC 驗證通過
- 篡改 payload 後驗證應失敗
- Flash write stub 記錄寫入地址與內容，用於驗證 dual-bank 行為
