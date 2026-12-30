# CHUNKS_MANIFEST · givegpt.rar · base64 分块（3 块）

**目标文件**：`givegpt.rar`，15503 字节，SHA-256 `5180b497a75caef900db94f11668b32bfa0ccf0dceb6ef482547c3e4e1cfe629`。
**拼法**：按 part01 → part03 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 20672 个字符的 base64 串；`base64.b64decode(...)` 后应为 15503 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `83c91256d38d2999418f0024203ff659a51b79144ad7d08a608cd2edf07c37eb` | 6000 | `4d9e9a025106c6118197d3d2887663e7c4afe63c3abeef21f6e0aeae1a281c9c` |
| `part02.txt` | 8000 | `c30bb20fc33a4ec88a9d8f72cb6cf3f1d09f480cff5ceb84c266b2bb9193d252` | 6000 | `d80b86e5211f6f83b569a38c59620e6d437a3761dec22f29818e8d7523398752` |
| `part03.txt` | 4672 | `493cf0265bb18beb22c79a56bf1e59860ff3d2d4dd1cfed1276d517f22dbe448` | 3503 | `6d6f88e2d752869a9d55d7a7a30634d77335dc350d3c541a1aa7754ffbc8d477` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "83c91256d38d2999418f0024203ff659a51b79144ad7d08a608cd2edf07c37eb", "decoded_bytes": 6000, "decoded_sha256": "4d9e9a025106c6118197d3d2887663e7c4afe63c3abeef21f6e0aeae1a281c9c"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "c30bb20fc33a4ec88a9d8f72cb6cf3f1d09f480cff5ceb84c266b2bb9193d252", "decoded_bytes": 6000, "decoded_sha256": "d80b86e5211f6f83b569a38c59620e6d437a3761dec22f29818e8d7523398752"}, {"part": "part03.txt", "chars": 4672, "text_sha256": "493cf0265bb18beb22c79a56bf1e59860ff3d2d4dd1cfed1276d517f22dbe448", "decoded_bytes": 3503, "decoded_sha256": "6d6f88e2d752869a9d55d7a7a30634d77335dc350d3c541a1aa7754ffbc8d477"}]
```

