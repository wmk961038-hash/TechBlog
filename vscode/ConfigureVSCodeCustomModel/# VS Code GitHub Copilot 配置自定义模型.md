
# VS Code GitHub Copilot 配置自定义模型（BYOK）

## 1. 配置目标

通过 GitHub Copilot 的 Custom Endpoint（自定义端点）功能，将第三方中转站提供的模型接入 VS Code Copilot Chat。

本次配置的模型：

- 模型名称：GPT-6.3 Astra
- 模型服务：第三方 API 中转站
- API 协议：OpenAI 兼容接口
- 配置方式：Bring Your Own Key（BYOK）

## 2. 打开模型管理器

1. 打开 VS Code。
2. 打开 GitHub Copilot Chat 面板。
3. 点击模型选择器。
4. 进入 Manage Language Models。

也可以使用快捷键：

`Ctrl + Shift + P`

搜索：

`Chat: Manage Language Models`

## 3. 添加自定义模型

在模型管理器中：

1. 点击 Add Models。
2. 选择 Custom Endpoint。
3. 设置模型提供商名称，例如 My Models。
4. 填写模型名称。
5. 填写 API Key。
6. 选择 API 类型。

对于 OpenAI 兼容接口，选择：

`Chat Completions`

## 4. 配置文件

VS Code 会打开：

`chatLanguageModels.json`

配置示例：

```json
[
  {
    "name": "My Models",
    "vendor": "customendpoint",
    "apiKey": "${input:myApiKey}",
    "apiType": "chat-completions",
    "models": [
      {
        "id": "gpt-6.3-astra",
        "name": "GPT-6.3 Astra",
        "url": "https://你的中转站域名/v1/chat/completions",
        "toolCalling": true,
        "vision": false,
        "maxInputTokens": 128000,
        "maxOutputTokens": 16000
      }
    ]
  }
]
```

注意：

- `id` 应当与中转站实际提供的模型 ID 一致。
- `name` 是 VS Code 中显示的模型名称，可以自行设置。
- `url` 应当填写中转站提供的完整 API 请求地址。
- API Key 不要直接写入公开配置文件。

## 5. 主要配置字段说明

| 字段 | 含义 |
|---|---|
| name | 模型提供商的显示名称 |
| vendor | 自定义端点提供商标识 |
| apiKey | API 密钥 |
| apiType | API 协议类型 |
| id | 中转站实际识别的模型 ID |
| name | VS Code 中显示的模型名称 |
| url | API 请求地址 |
| toolCalling | 是否支持工具调用 |
| vision | 是否支持图像输入 |
| maxInputTokens | 最大输入 Token 数 |
| maxOutputTokens | 最大输出 Token 数 |

### 5.1 maxInputTokens

表示模型支持的最大输入 Token 数。

输入内容包括：

- 系统提示词
- 对话历史
- 用户输入
- 代码上下文
- Agent 工具相关上下文

本次配置：

`128000`

### 5.2 maxOutputTokens

表示模型支持的最大输出 Token 数。

本次配置：

`16000`

注意：这两个参数描述模型能力，不会突破模型服务端实际限制。如果模型的输入和输出共享上下文窗口，还需要满足总上下文长度限制。

## 6. 保存并选择模型

完成配置后：

1. 保存 `chatLanguageModels.json`。
2. 返回 Copilot Chat。
3. 打开模型选择器。
4. 找到 My Models。
5. 选择 GPT-6.3 Astra。

## 7. 测试模型

可以先发送简单请求：

```text
请解释一下 C++ 中静态成员变量和静态成员函数的区别。
```

然后测试代码能力：

```text
请阅读当前项目结构，分析项目的模块划分，
并指出 main 函数的执行流程。
```

如果模型能够正常回答，说明基本连接成功。

如果还需要使用 Copilot Agent：

- 确认模型支持 Tool Calling。
- 确认中转站支持工具调用格式。
- 确认 VS Code 的 Agent BYOK 功能已启用（如果当前版本要求）。

## 8. 常见问题

### 8.1 API 请求失败

检查：

- API Key 是否正确。
- API URL 是否正确。
- 模型 ID 是否与中转站一致。
- API 协议是否匹配。

### 8.2 模型可以聊天，但不能使用 Agent

可能原因：

- 模型不支持 Tool Calling。
- 中转站没有正确转发工具调用参数。
- Agent BYOK 功能未启用。

### 8.3 Token 数量设置不正确

`maxInputTokens` 和 `maxOutputTokens` 应当以模型服务商公布的实际能力为准。

不要仅仅因为填写了更大的数字，就认为模型获得了更大的上下文窗口。

---

## 9. 配置总结

本次配置实现了：

- 使用第三方 API 中转站。
- 将 GPT-6.3 Astra 添加到 VS Code Copilot 模型列表。
- 使用 OpenAI Chat Completions 兼容协议。
- 配置输入和输出 Token 上限。
- 通过 Copilot Chat 调用自定义模型。

核心配置文件：

`chatLanguageModels.json`
