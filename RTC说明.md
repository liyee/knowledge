# RTC说明

## 1. 简介
| 术语   | 中文名         | 英文名                                 |
| ------ | -------------- | -------------------------------------- |
| WebRTC | 网页实时通信   | Web Real-Time Communication            |
| NAT    | 网络地址转换   | Network Address Translation            |
| STUN   | 探路员         | Session Traversal Utilities for NAT    |
| TURN   | 中转站         | Traversal Using Relays around NAT      |
| ICE    | 总指挥         | Interactive Connectivity Establishment |
| SDP    | 通信合同       | Session Description Protocol           |
| RTP    | 实时传输协议   | Real-time Transport Protocol           |
| SRTP   | 安全传输协议   | Secure Transport Protocol              |
| SCTP   | 流控制传输协议 | Stream Control Transmission Protocol   |
| SFU    | 选择性转发(服务器收到音视频流后，不做处理，直接转发给需要的人)      | Selective Forwarding Unit              |
| MCU    | 多路复用器(服务器收到所有人的音视频流后，混合成一路，再发给每个人)      | Multiplexing and demultiplexing unit   |

## 2. 音视频通话时序图
```mermaid
    sequenceDiagram
    autonumber

    participant A as Client A (发起方)
    participant S as Signaling Server
    participant B as Client B (接收方)
    participant STUN as STUN/TURN Server

    Note over A,B: 阶段一：初始化与加入房间
    A->>S: 连接信令服务器 (WebSocket)
    B->>S: 连接信令服务器 (WebSocket)
    A->>S: 加入房间 (Room ID)
    B->>S: 加入房间 (Room ID)
    S-->>A: 通知：B 已加入
    S-->>B: 通知：A 已加入

    Note over A,B: 阶段二：媒体协商 (SDP 交换)
    A->>A: 创建 RTCPeerConnection
    A->>A: getUserMedia (获取本地音视频)
    A->>A: createOffer() 生成 SDP Offer
    A->>S: 发送 Offer
    S->>B: 转发 Offer
    B->>B: setRemoteDescription(Offer)
    B->>B: getUserMedia (获取本地音视频)
    B->>B: createAnswer() 生成 SDP Answer
    B->>S: 发送 Answer
    S->>A: 转发 Answer
    A->>A: setRemoteDescription(Answer)

    Note over A,B: 阶段三：网络穿透 (ICE 候选交换)
    A->>STUN: 请求公网地址
    STUN-->>A: 返回 ICE Candidate
    A->>S: 发送 ICE Candidate
    S->>B: 转发 ICE Candidate

    B->>STUN: 请求公网地址
    STUN-->>B: 返回 ICE Candidate
    B->>S: 发送 ICE Candidate
    S->>A: 转发 ICE Candidate

    Note over A,B: 阶段四：建立 P2P 连接与媒体传输
    A->>B: 尝试 P2P 直连 (DTLS/SRTP 加密)
    alt P2P 成功
        B-->>A: 直接传输音视频流
    else P2P 失败 (NAT 严格)
        A->>STUN: 请求 TURN 中继
        STUN-->>A: 分配 TURN 地址
        A->>B: 通过 TURN 服务器中继媒体流
    end

    Note over A,B: 阶段五：通话结束
    A->>S: 发送挂断信令 (Bye)
    S->>B: 转发挂断信令
    A->>A: 关闭 RTCPeerConnection，释放摄像头
    B->>B: 关闭 RTCPeerConnection，释放摄像头
```
## 3. 音视频发起呼叫时序图
```mermaid
sequenceDiagram
    participant A as Client A (发起方)
    participant S as Server S (服务器)
    participant P as Push P (通知)
    participant B as Client B (接收方)

    Note over A,B: 第一阶段：呼叫
    A->>S: 发起
    alt B 在线
        S->>B: 消息
    else B 离线
        S-)P: 通知
        P-)B: 通知
    end

    Note over A,B: 第二阶段：接听、拒接
    B->>S: 接听/拒接消息
    alt A在线
        S->>A: 接听/拒接消息
    else A离线
        S-)P:通知
        P-)A:通知
    end

    Note over A,B: 第三阶段：挂断
    alt A 挂断
        A->>S: 挂断消息
        alt B在线
            S->>B: 挂断消息
        else B离线
            opt 非接听状态
                S-)P: 挂断通知
                P-)B: 挂断通知
            end
        end
    else B 挂断
        B->>S: 挂断消息
        alt A在线
            S->>A: 挂断消息
        else A离线
            opt 非接听状态
                S-)P: 挂断通知
                P-)A: 挂断通知
            end
        end
    end 
```

## 4. 发起通话
### 场景
* 接听方空闲
* 接听方忙线(通话中,拨打中,被拨打中)
* 接听方忙线(拨打中),对象为拨打方

### 流程图
```mermaid
flowchart LR
    Start([拨打])-->Privilege{权限}-->|无|End0([终止])
    Privilege-->|有|CreateRoomID(生成房间)-->Session0{会话}-->|无|CreateSession(创建会话)
    Session0-->|有|Sender0{会话拨打方?\n发起方}-->|否|会话-->a{会话拨打方=接听方\n&&会话状态=未接通}-->|是|本人转为接听方-->srt0(设置接听方状态)-->e0([200])
    a-->|否|e1([429])
    CreateSession-->Sender0
    Sender0-->|是|SenderTag{拨打方状态?\n存在}-->|是|Target{目标用户?\n接听方}-->|否|sst0(设置拨打方状态)
    Sender0-->|是|ReceiverTag{接听方状态?\n存在}-->|是|rt{目标用户?\n本人}-->|否|Session1[会话]-->ss{会话拨打方=接听方\n&&会话状态=未接通}-.->|是|srt1(设置接听方状态)
    ss-->|否|DelSenderTag[删除拨打方状态]-->sm0(推送忙线消息)-->e2([200])
    sst0-->sm1(推送消息)
    srt1-->sm1(推送消息)
    sm1-->e3([200])
```
## 5. 参考资料
- [告别“只闻其名”！一文带你深入浅出 WebRTC，并用 Go 搭建你的第一个实时应用](https://juejin.cn/post/7517547443140018176)
- [使用Go和WebRTC data channel实现端到端实时通信](https://tonybai.com/2023/09/23/p2p-rtc-implementation-with-go-and-webrtc-data-channel/)
- [Trickle ICE](https://webrtc.github.io/samples/src/content/peerconnection/trickle-ice/)
- [什么是SFU架构？与MCU、P2P的区别和应用场景](https://www.shengwang.cn/blog/blogdetail/sfu-wiki/)
- [markdown 画图总结](https://juejin.cn/post/7631856130399191050)
- [Mermaid 语法文档](https://mermaid.nodejs.cn/syntax/sequenceDiagram.html)

