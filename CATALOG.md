# 组件目录格式 V1

`catalog.json` 是包含 `payload` 和 `signature` 的 JSON。字段采用无填充的 Base64url。签名覆盖 `payload` 的 ASCII 文本，算法为 RSA PKCS#1 v1.5 和 SHA-256，发行公钥随工作台提供。

| 字段 | 规则 |
| --- | --- |
| `purpose` | `zoo-voice-components-v1` |
| `repository` | `zoounet/translate-studio-voice-components` |
| `edition` | `stable` |
| `sequence` | 正整数。每次发布上调，同一序号的资源内容固定。 |
| `issued`, `expires` | UTC Unix 秒。有效期最多 366 天。 |
| `tag` | 如 `voice-v1.0.0` 的 GitHub Release 标签。 |
| `components` | 以组件标识为键的对象。每个组件独立激活。 |

组件字段为 `minimumVersion`、`maximumVersion`、`expandedBytes` 和 `parts`。两个工作台版本均用 `v1.0.0-windows` 格式，范围包含端点。`expandedBytes` 是 ZIP 中所有普通文件未压缩长度之和。`parts` 按原 ZIP 字节顺序排列，每项只含正整数 `bytes` 和小写十六进制 `sha256`。客户端从同一发行标签读取分卷。

ZIP 路径为相对路径。`analysis` 使用 `speaker-runtime/`、`speaker-models/` 和 `pyVideoTrans/models/onnx/`，`cosyvoice3` 使用 `cosy-runtime/`、`CosyVoice/` 和 `voice-models/Fun-CosyVoice3-0.5B/`，`voxcpm2` 使用 `voxcpm2-runtime/` 和 `voxcpm2/`。ZIP 只包含普通文件。

### 语气规则组件

ules 使用单个文件 dubbing-rules/delivery.json。工作台把通过校验的语气说明保存进每句的配音计划，两套引擎共用已保存的说明。更新规则后，新生成的配音计划使用新版规则。
