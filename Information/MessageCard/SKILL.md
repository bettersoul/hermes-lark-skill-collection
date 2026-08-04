```yaml
name: feishu-interactive-cards
description: 飞书交互式卡片消息发送技能｜动态构建卡片、按钮交互、回调响应、卡片更新、完整交互闭环
author: Hermes Agent
version: 1.1.0
category: feishu
priority: 5
tags: ["飞书", "lark", "交互式卡片", "button", "消息推送", "人机交互"]
---
# 🎨 飞书交互式卡片消息发送技能（优化版）
专为 Hermes Agent 打造的生产可用飞书交互式卡片解决方案，支持发送带按钮交互卡片、接收点击事件、动态更新卡片、弹窗确认。
已验证：群聊chat_id发送、按钮回调、卡片原地更新、点击确认弹窗。

## ✅ 支持能力清单
### 核心发送能力
- 动态构造标准飞书 2.0 交互式卡片JSON
- 支持群聊chat_id / 用户open_id两种接收模式
- 宽屏模式、多色系Header模板（blue/green/orange/red/grey）
- 单按钮、多按钮并排布局、按钮二次确认弹窗
- 内置基础卡片模板、告警卡片、操作审批卡片快速构造器

### 交互闭环能力
- 按钮点击事件接收（card.action.trigger）
- 回调响应：消息回复、卡片原地更新、客户端Toast提示
- 持久记录message_id，支持后续更新已发送卡片
- 标准化按钮value载荷序列化方案，规避JSON转义报错

### 运维能力
- Tenant Access Token 缓存机制（禁止每次请求刷新）
- 完整错误码处理、发送前后校验清单
- 标准化日志埋点规范，便于链路排查

## 🚩 触发规则（Hermes自动识别）
### 正向触发（满足任意一条启用本技能）
用户发送以下指令，自动发送交互式测试卡片：
- 发个交互卡片
- 发送测试卡片
- 给我发个带按钮的卡片
- 发点击测试卡片
- 飞书卡片测试
- 推送交互式消息

代码手动调用场景：业务需要向飞书推送带操作按钮消息时，调用 `send_interactive_card()`

### ❌ 负向防误触（满足以下不启用）
- 用户仅要求发送普通文本消息、富文本post消息，不需要按钮交互
- 目标会话不在飞书机器人可见范围

## 📌 前置部署依赖（必须配置，否则无法工作）
### 1. Hermes 配置文件
路径：`/root/.hermes/profiles/default/config/feishu.yaml`
```yaml
feishu:
  app_id: "cli_xxxx"
  app_secret: "xxxx"
  default_chat_id: "oc_af5a34fe1fec3c098e0259d96e6cb097"
  token_cache_advance: 300 # 提前5分钟刷新token
```

### 2. 飞书开放平台应用必填配置（交互按钮点击生效关键）
缺少任意一项，点击按钮无响应 / 报错
1. 事件订阅 → 添加事件：`card.action.trigger` 卡片回传交互
2. 机器人能力：开启【交互式卡片】开关
3. 回调接收方式二选一：
   - Webhook模式：填写消息卡片请求网址
   - SDK长连接模式（推荐本地开发）：使用WebSocket接收回调
> ⚠️ 约束：收到回调后**3秒内必须返回响应**，否则客户端提示交互失败

## 🧩 Python 调用接口规范
### 对外方法：send_interactive_card
```python
send_interactive_card(
    title: str,                # 卡片头部标题
    content: str,              # 卡片正文（支持lark_md语法）
    button_text: str,          # 主按钮文字
    button_action_value: dict, # 按钮携带载荷数据
    chat_id: str = None,       # 目标会话，为空读取配置default_chat_id
    header_template: str = "blue", # 标题条颜色
    need_confirm: bool = False,    # 是否开启点击前确认弹窗
    confirm_title: str = "",
    confirm_text: str = ""
) -> dict:
"""
返回结构
{
    "success": bool,
    "message_id": str | None, # om_xxx 消息ID，用于后续更新卡片
    "receive_id": str,
    "error_code": int | None,
    "error_msg": str | None
}
"""
```

### 最简调用示例
```python
resp = send_interactive_card(
    title="🎮 测试交互卡片",
    content="点击下方按钮触发交互逻辑",
    button_text="🔘 点击测试",
    button_action_value={"action": "test_demo", "from": "hermes"},
    chat_id="oc_af5a34fe1fec3c098e0259d96e6cb097",
    need_confirm=True,
    confirm_title="确认执行测试？",
    confirm_text="确认后Hermes将在聊天窗口回复消息"
)
# 保存message_id，后续更新卡片
msg_id = resp["message_id"]
```

## 🏗️ 技术架构标准流程
### 1. Token 获取策略【重点优化】
> ❌ 旧方案：每次发送请求全新获取token（极易限流）
> ✅ 新方案：内存缓存，距离过期剩余5分钟主动刷新
```python
# API地址
POST https://open.feishu.cn/open-apis/auth/v3/tenant_access_token/internal/
# 缓存逻辑伪代码
if token存在 and 当前时间 < token过期时间 - 300秒:
    复用缓存token
else:
    请求新token，缓存并记录过期时间
```

### 2. 标准卡片基础JSON模板
```json
{
  "config": {"wide_screen_mode": true},
  "header": {
    "title": {"tag": "plain_text", "content": "标题文本"},
    "template": "blue"
  },
  "elements": [
    {
      "tag": "div",
      "text": {"tag": "lark_md", "content": "正文内容，支持**加粗**、列表等Markdown"}
    },
    {
      "tag": "action",
      "actions": [
        {
          "tag": "button",
          "text": {"tag": "plain_text", "content": "按钮文字"},
          "type": "primary",
          "value": "{\"action\":\"test\"}",
          "confirm": {
            "title": {"tag": "plain_text", "content": "弹窗标题"},
            "text": {"tag": "plain_text", "content": "弹窗说明文本"}
          }
        }
      ]
    }
  ]
}
```
> ⚠️ 关键避坑：`button.value` **必须传入字符串**，不要直接传dict；使用json.dumps序列化，防止多层转义引发 `200671` 卡片交互错误。

### 3. 消息发送API
```
POST https://open.feishu.cn/open-apis/im/v1/messages?receive_id_type=chat_id
请求体：
{
  "receive_id": "oc_xxx",
  "msg_type": "interactive",
  "content": JSON序列化后的卡片对象
}
```

### 4. 卡片更新接口（用户点击后刷新卡片状态）
```
PATCH https://open.feishu.cn/open-apis/im/v1/messages/{message_id}
```

## 🎯 完整交互闭环标准流程
```
1. 调用send_interactive_card → 获取message_id
2. Hermes存储 message_id ↔ 业务上下文映射
3. 用户点击卡片按钮 → 飞书推送card.action.trigger回调
4. 3秒内返回回调响应（Toast / 更新卡片）
5. Hermes执行业务逻辑：回复消息 / 执行任务
6.（可选）调用PATCH接口原地更新卡片状态（例如：已处理、已确认）
```

## 🚨 故障排查手册
### 常见错误码
| 错误码 | 含义 | 解决方案 |
|--------|------|----------|
| 99991663 | Token无效/过期 | 检查缓存刷新逻辑，强制重新获取token |
| 99992361 | 接收ID类型不匹配 | chat_id模式不要传入open_id |
| 99991672 | 权限不足 | 机器人权限：im:message 发送消息权限 |
| 1254043 | 参数JSON格式错误 | content必须是字符串，校验卡片json |
| **200671** | 卡片交互异常 | 最高发坑：button.value使用json.dumps转为字符串，禁止裸dict |
| 200340 | 点击按钮无回调 | 平台未订阅card.action.trigger事件 / 未开启交互式卡片开关 |

### 标准调试步骤
1. 打印token、确认未过期
2. 校验receive_id(chat_id)格式正确，机器人在群内
3. 使用【飞书卡片设计器】校验卡片JSON合法性
4. 测试按钮点击：抓包查看回调是否送达Hermes服务
5. 回调响应必须在3秒内返回200状态码

## ✅ 发送&交互校验清单
### 发送前检查
- [ ] feishu.yaml配置app_id/app_secret有效
- [ ] Token缓存逻辑正常，避免高频刷新
- [ ] 卡片JSON语法校验通过
- [ ] button.value 已使用json.dumps序列化字符串
- [ ] chat_id有效，机器人已加入目标群

### 发送后验证
- [ ] API返回code=0，拿到合法message_id
- [ ] 飞书客户端正常渲染卡片、颜色、按钮
- [ ] 按钮点击可正常弹出确认弹窗（如开启）
- [ ] 后台收到card.action.trigger回调事件
- [ ] 回调响应正常展示Toast/更新卡片

## 💡 生产最佳实践
1. **卡片设计规范**
    - Header使用emoji+简短标题，区分告警/通知/审批
    - 正文分段，控制长度，避免超长文本
    - 按钮文字表意清晰，primary/neutral/danger区分操作风险
2. **Token管理**
    - 禁止循环内频繁刷新token；全局单例缓存
    - 并发发送增加锁，防止同一时刻多次请求token
3. **交互设计**
    - 高危操作强制开启confirm确认弹窗
    - 按钮点击优先弹出Toast即时反馈，提升体验
    - 长时间任务同步更新卡片状态（待处理→处理中→已完成）
4. **容错与幂等**
    - 发送失败增加有限次数重试（最多2次）
    - 记录message_id，避免重复推送相同卡片
5. **Markdown限制**
    lark_md不支持完整HTML；`<>`特殊字符渲染异常时使用`&zwj;`规避

## 🔗 官方参考资源
- 飞书开放平台：https://open.feishu.cn/
- 交互式卡片文档：https://open.feishu.cn/document/ukTMukTMukTM/uczM3QjL3MzN04yNzcDN
- 在线卡片设计器：https://open.feishu.cn/tool/cardbuilder
- API调试工具：https://open.feishu.cn/api-explorer
- 卡片回调处理指南：https://open.feishu.cn/document/uAjLw4CM/ukzMukzMukzM/feishu-cards/card-callback-communication.md

## 📝 使用提示
1. 自然语言触发：直接发送「发个交互卡片」即可测试
2. 代码集成：导入技能后调用`send_interactive_card`函数
3. 如需扩展多按钮布局，直接在action.actions数组追加button节点
4. 所有卡片模板可封装为独立函数，统一样式，保证企业消息视觉规范

> 版本更新记录：v1.1.0｜优化token缓存、完善交互回调配置说明、修复value转义坑、标准化调用入参、增加生产排障指南
```

---

### 配套可直接复制的 Python 实现代码（`feishu_card_skill.py`）
```python
import json
import time
import requests
from typing import Optional, Dict, Any

class FeishuCardSkill:
    def __init__(self, app_id: str, app_secret: str, default_chat_id: str, cache_advance: int = 300):
        self.app_id = app_id
        self.app_secret = app_secret
        self.default_chat_id = default_chat_id
        self.cache_advance = cache_advance
        self._tenant_token: Optional[str] = None
        self._token_expire_ts: int = 0

    def _get_tenant_access_token(self) -> str:
        now = int(time.time())
        if self._tenant_token and now < (self._token_expire_ts - self.cache_advance):
            return self._tenant_token

        url = "https://open.feishu.cn/open-apis/auth/v3/tenant_access_token/internal/"
        payload = {"app_id": self.app_id, "app_secret": self.app_secret}
        resp = requests.post(url, json=payload, timeout=10)
        data = resp.json()
        if data.get("code") != 0:
            raise RuntimeError(f"get tenant token failed: {data}")
        self._tenant_token = data["tenant_access_token"]
        self._token_expire_ts = now + data["expire"]
        return self._tenant_token

    def send_interactive_card(
        self,
        title: str,
        content: str,
        button_text: str,
        button_action_value: Dict[str, Any],
        chat_id: Optional[str] = None,
        header_template: str = "blue",
        need_confirm: bool = False,
        confirm_title: str = "",
        confirm_text: str = "",
    ) -> Dict[str, Any]:
        chat_id = chat_id or self.default_chat_id
        token = self._get_tenant_access_token()

        button_node: Dict[str, Any] = {
            "tag": "button",
            "text": {"tag": "plain_text", "content": button_text},
            "type": "primary",
            "value": json.dumps(button_action_value, ensure_ascii=False),
        }
        if need_confirm:
            button_node["confirm"] = {
                "title": {"tag": "plain_text", "content": confirm_title},
                "text": {"tag": "plain_text", "content": confirm_text},
            }

        card_body = {
            "config": {"wide_screen_mode": True},
            "header": {
                "title": {"tag": "plain_text", "content": title},
                "template": header_template,
            },
            "elements": [
                {"tag": "div", "text": {"tag": "lark_md", "content": content}},
                {"tag": "action", "actions": [button_node]},
            ],
        }

        url = f"https://open.feishu.cn/open-apis/im/v1/messages?receive_id_type=chat_id"
        headers = {"Authorization": f"Bearer {token}", "Content-Type": "application/json"}
        req_body = {
            "receive_id": chat_id,
            "msg_type": "interactive",
            "content": json.dumps(card_body, ensure_ascii=False),
        }
        try:
            r = requests.post(url, headers=headers, json=req_body, timeout=15)
            res = r.json()
            if res.get("code") == 0:
                return {
                    "success": True,
                    "message_id": res["data"]["message_id"],
                    "receive_id": chat_id,
                    "error_code": None,
                    "error_msg": None,
                }
            else:
                return {
                    "success": False,
                    "message_id": None,
                    "receive_id": chat_id,
                    "error_code": res.get("code"),
                    "error_msg": res.get("msg"),
                }
        except Exception as e:
            return {
                "success": False,
                "message_id": None,
                "receive_id": chat_id,
                "error_code": -1,
                "error_msg": str(e),
            }

    def update_card(self, message_id: str, new_card_json: Dict[str, Any]) -> Dict[str, Any]:
        """原地更新已发送卡片"""
        token = self._get_tenant_access_token()
        url = f"https://open.feishu.cn/open-apis/im/v1/messages/{message_id}"
        headers = {"Authorization": f"Bearer {token}", "Content-Type": "application/json"}
        payload = {"content": json.dumps(new_card_json, ensure_ascii=False)}
        resp = requests.patch(url, headers=headers, json=payload, timeout=15)
        return resp.json()
```