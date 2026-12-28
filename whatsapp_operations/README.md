# WhatsApp monitoring in a C2 panel

**Coruna and DarkSword · Static analysis of five WhatsApp views**

The command-and-control (C2) panel lets an operator read and export WhatsApp messages, monitor selected chats and review account activity. It also has controls for QR pairing data, an interception list and text replacements. **None of the five WhatsApp views includes a message composer or a send button.**

Four views share a device ID. The example below follows device **1042** from its session record to a single outgoing message. Text mappings appear in a separate view.

![How a shared device ID connects sessions, monitored chats, messages and interception entries. The token mapping form has no device selector.](assets/01-panel-map.png)

> These English reconstructions use fictional records and selected fields from the panel JavaScript. The order shows how records relate. The on-device timeline is unknown. Coruna and DarkSword appear as chain names in the panel. Each line of JavaScript is a separate verbatim excerpt, preserving the original Chinese labels.

## 1. Device and account status

The session list links a device to a WhatsApp account and shows the plugin version. A heartbeat within the last two minutes marks the device **Online**. The operator can edit the separate connection and sign-in flags.

The panel can queue WhatsApp QR pairing data for a specific device. **Pending** means the data is waiting for collection. The operator can also clear it, so an empty QR field cannot confirm that WhatsApp accepted a new linked device.

![Reconstructed sessions table. Device 1042 shows Account A online and signed in, with QR data pending.](assets/02-sessions.png)

`WsSessions-COpl27-c.js`

```js
{prop:`app_id`,label:`WA 账号 (appId)`,"min-width":`190`,"show-overflow-tooltip":``}
e.connected===1?`已连接`:`未连接`
e.logged_in===1?`已登录`:`未登录`
e.qrcode_set?`待取走`:`无`
{prop:`plugin_ver`,label:`插件版本`,width:`95`}
let t=Date.now()-new Date(e.last_heartbeat_at).getTime();return t>=0&&t<=12e4
```

## 2. Conversations under monitoring

Operators can add, edit and remove direct or group chats from a device’s monitoring list. According to the removal notice, the plugin stops monitoring a removed chat on its next refresh.

For direct chats, the panel tracks whether the plugin acknowledged registration. For group chats, the monitoring entry keeps only the identifier and skips that acknowledgment. Group message text can still appear in the message archive.

![Reconstructed monitoring list for device 1042 with two direct chats and one group entry.](assets/03-monitored-chats.png)

`WsChatSessions-C94wywzQ.js`

```js
{prop:`conversation`,label:`会话内容`,"min-width":`200`,"show-overflow-tooltip":``}
e.is_group===1?`群聊`:`单聊`
e.registered===1?`已登记`:`未登记`
{prop:`last_sync_at`,label:`最近下发`,width:`170`}
`群聊会话只登记 msgId，不触发插件⑦登记回执`
```

## 3. Messages and exports

The archive displays incoming and outgoing messages from direct and group chats. Operators can search by text, participant or identifier, filter by time and direction, and export the filtered results as CSV.

![Reconstructed message archive with a reply from Account A, the preceding question from Contact B and a group message.](assets/04-messages.png)

In the highlighted exchange, Contact B asks “Is the meeting today?” Account A replies “Yes, at three.” The detail view includes the message body, both parties, two timestamps and a field for the raw request.

**Who sent the reply?** The record gives the direction relative to Account A. It cannot distinguish between the owner’s iPhone and a linked device, or identify the person who typed it.

![The selected outgoing message in the reconstructed details drawer, with the account, recipient, match flag and timestamps.](assets/04b-message-detail.png)

`WsMessages-BXQuFAjY.js`

```js
e.is_from_me===1?`发出`:`收到`
e.is_group===1?`群`:`单`
e.status===1?`命中`:`正常`
c(`pre`,Ie,_(Z.value.conversation||`-`),1)
c(`pre`,Re,_(Z.value.raw_json||`-`),1)
i(` 导出 CSV（当前筛选） `,-1)
```

## 4. Interception entries and matches

The operator can add identifiers to a device’s interception list, attach notes, toggle entries and remove them in bulk. Some examples in the form resemble WhatsApp account addresses, so an identifier may refer to more than one message.

The archive marks the example reply as a **Match**. The panel does not identify which entry triggered the flag or establish whether anyone blocked, hid or deleted the message.

![Reconstructed interception list with two enabled entries and one disabled entry for device 1042.](assets/05-interception-list.png)

`WsBacklog-deqLKxtU.js`

```js
{prop:`msg_id`,label:`msgId`,"min-width":`260`}
modelValue:e.enabled,"onUpdate:modelValue":t=>e.enabled=t,"active-value":1,"inactive-value":0
{prop:`remark`,label:`备注`,"min-width":`140`,"show-overflow-tooltip":``}
{prop:`created_at`,label:`创建时间`,width:`170`}
```

## 5. Text replacement mappings

A separate view pairs an original string with a replacement. The form asks for both strings to have the same length. It lists manual and automatic entries. Operators can edit, disable or delete a mapping.

The form calls the original string a **token**. Nothing in this view establishes that it authenticates a WhatsApp session or that a recipient saw altered text.

![Reconstructed token mappings with masked example strings, source labels and status switches.](assets/06-token-mappings.png)

`WsTokens-DcPSfP3C.js`

```js
{prop:`token`,label:`令牌`,"min-width":`260`}
{prop:`replacement`,label:`替换串`,"min-width":`260`,"show-overflow-tooltip":``}
e.source===`manual`?`手动`:`自动`
placeholder:`等长替换串`
```

## 6. What contacts saw in reported incidents

In [Forenser’s September 2026 investigation](https://www.forenser.it/malware-coruna-clonazione-whatsapp/), contacts received requests for money from familiar WhatsApp accounts. The account owners could see neither those outgoing messages nor an unfamiliar entry in **Linked Devices** on their iPhones.

![Comparison of the reported experience. A contact received a request for money while the account owner saw no matching message.](assets/07-case-comparison.png)

Forenser found that one Coruna sample hid an additional linked device and outgoing messages from the account owner. Its [November follow-up](https://www.forenser.it/whatsapp-clonato-iphone-hackinbo-2026/) also described cases involving stolen account authentication data. The panel’s QR controls are consistent with the linked-device scenario. **The available evidence does not link this panel to those incidents.**
