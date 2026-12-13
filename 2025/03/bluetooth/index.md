# 蓝牙协议


<!--more-->
蓝牙协议
<!--more-->

### 蓝牙协议基础

#### 蓝牙数据包

你之前了解了蓝牙数据包分层，这里具体对应到**nRF Sniffer 在 Wireshark 中的封装**：

| 你抓到的包 | Wireshark 协议层显示 | 对应 BLE 空口包 |
|-----------|---------------------|----------------|
| 广播包     | `LE Advertising Report` / `NORDIC_BLE_SNIFFER_META` | ADV_IND, ADV_DIRECT_IND, SCAN_RSP 等 |
| 扫描请求/响应 | `LE Scan Request` / `LE Scan Response` | SCAN_REQ / SCAN_RSP |
| 连接请求   | `LE Connect` | CONNECT_IND |
| 连接事件数据包 | `LE Data` 或 `Bluetooth LE Link Layer` | LL Data PDU（承载 L2CAP） |
| 控制包     | `LL Control` | LL_TERMINATE_IND, LL_REJECT_IND 等 |
| 加密通信   | 如果提供了 LTK，可以看到 `LE Encrypted Packet`，并解密出 `L2CAP` / `ATT` / `GATT` | 实际 ATT/GATT 操作 |

## 蓝牙协议栈

+ `l2cp` 逻辑链路控制与适配协议

---

### 1. BTStack 整体分层架构图

```mermaid
graph TD
    APP[应用层 Application]
    PROF[配置文件层 Profiles<br>GATT / SPP / A2DP / HID]
    PROTO[协议层 Protocols<br>L2CAP / RFCOMM / SDP / ATT / SM]
    HCI[HCI 层]
    TRANS[传输层 Transport<br>H4 / H5 / USB / SPI]
    CTRL[蓝牙控制器 Hardware<br>CYW43439 / CSR / ...]

    APP --> PROF
    PROF --> PROTO
    PROTO --> HCI
    HCI --> TRANS
    TRANS --> CTRL

    subgraph 主机 Host
        APP
        PROF
        PROTO
        HCI
        TRANS
    end
```

---

### 2. 协议层内部模块关系图

```mermaid
graph LR
    subgraph 经典蓝牙 Classic
        RFCOMM --> L2CAP
        SDP --> L2CAP
    end
    subgraph 低功耗蓝牙 BLE
        ATT --> L2CAP
        SM --> L2CAP
    end
    L2CAP --> HCI[HCI 层]
    RFCOMM --> SPP[SPP Profile]
    SDP --> SPP
    ATT --> GATT[GATT Profile]
```

---

### 3. `gatt_counter` 示例工作流程图

```mermaid
sequenceDiagram
    participant App as 应用层
    participant Timer as 心跳定时器
    participant GATT as GATT 服务器
    participant Client as 远端客户端

    App->>GATT: btstack_main() 初始化
    GATT->>GATT: 加载 .gatt 数据库
    GATT->>App: 注册 packet_handler
    App->>Timer: 设置 1s 周期定时器

    loop 每秒触发
        Timer->>App: heartbeat_handler()
        App->>App: counter++
        alt 通知已启用
            App->>GATT: att_server_notify(值)
            GATT->>Client: 发送通知包
        end
        Timer->>Timer: 重新添加上定时器
    end

    Client->>GATT: 连接请求
    GATT->>App: HCI_EVENT_LE_META (con_handle)
    Client->>GATT: 写入 CCCD 启用通知
    GATT->>App: GATT_EVENT_NOTIFICATION_ENABLED
    App->>App: le_notification_enabled = 1
```

---

### 4. L2CAP 通道建立流程图（经典蓝牙）

```mermaid
sequenceDiagram
    participant Upper as 上层协议 (RFCOMM)
    participant L2CAP_A as L2CAP (发起端)
    participant L2CAP_B as L2CAP (响应端)
    participant HCI as HCI 层

    Upper->>L2CAP_A: l2cap_create_channel(PSM, addr)
    L2CAP_A->>L2CAP_A: 分配本地 CID
    L2CAP_A->>HCI: 发送 L2CAP_CONNECTION_REQ
    HCI-->>L2CAP_B: 递送请求
    L2CAP_B->>L2CAP_B: 查找匹配的服务
    L2CAP_B->>HCI: 回复 L2CAP_CONNECTION_RSP (成功)
    HCI-->>L2CAP_A: 收到响应
    L2CAP_A->>L2CAP_A: 状态变为 OPEN
    L2CAP_A->>Upper: 回调通知（连接成功）
    L2CAP_B->>Upper: 回调通知（新连接到达）
    Note over L2CAP_A,L2CAP_B: 通道建立，可传输数据
```

---

### 5. BTStack 数据包处理流程（接收方向）

```mermaid
flowchart TD
    Start([蓝牙控制器收到数据]) --> HCI[HCI 传输层读取]
    HCI --> Type{数据包类型?}
    Type -->|HCI_EVENT| Event[事件处理器 hci_event_handler]
    Type -->|ACL 数据| ACL[ACL 处理器 l2cap_acl_handler]
    Type -->|SCO 数据| SCO[SCO 处理器]

    Event --> EventDist{事件类型}
    EventDist -->|连接完成| Con[更新连接状态]
    EventDist -->|命令完成| Cmd[命令完成处理]

    ACL --> L2CAP[L2CAP 解析 CID]
    L2CAP --> Find{查找通道}
    Find -->|固定通道| Fixed[固定通道处理器]
    Find -->|动态通道| Dyn[动态通道处理器]

    Fixed --> Upper1[上层回调 (如 ATT/SM)]
    Dyn --> Upper2[上层回调 (如 RFCOMM)]

    Upper1 --> App1[应用层 packet_handler]
    Upper2 --> App2[应用层 packet_handler]
```

这些图表已经很好地覆盖了 BTStack 的核心架构和关键流程。不过，结合我们之前的深度分析，还可以补充一些更细粒度的图，比如 **HCI 层状态机**、**L2CAP 通道状态机**以及**初始化流程**。下面是我补充的几张图，希望能让整体视图更完整。

---

### 6. HCI 层状态机

```mermaid
stateDiagram-v2
    [*] --> OFF: 上电/复位

    OFF --> INITIALIZING: hci_power_control(ON)
    INITIALIZING --> WORKING: 初始化完成（复位、读版本等）
    INITIALIZING --> OFF: 初始化失败

    WORKING --> HALTING: hci_power_control(OFF)
    WORKING --> INITIALIZING: 发生致命错误

    HALTING --> OFF: 关闭完成

    note right of INITIALIZING
        子状态：
        - HCI_INIT_SEND_RESET
        - HCI_INIT_W4_READ_LOCAL_VERSION
        - HCI_INIT_W4_READ_BUFFER_SIZE
        - HCI_INIT_W4_SET_EVENT_MASK
        - HCI_INIT_W4_READ_BD_ADDR
        - HCI_INIT_DONE
    end note

    note right of WORKING
        可处理：
        - 查询 (Inquiry)
        - 连接 (Connection)
        - 数据传输 (ACL/SCO)
        - 配对 (Pairing)
    end note
```

---

### 7. L2CAP 通道状态机

```mermaid
stateDiagram-v2
    [*] --> CLOSED

    CLOSED --> WAIT_CONNECT_RSP: 发起连接请求
    CLOSED --> WAIT_CONFIG_REQ: 收到连接请求（服务端）

    WAIT_CONNECT_RSP --> OPEN: 收到连接响应（成功）
    WAIT_CONNECT_RSP --> CLOSED: 收到连接响应（失败）/超时

    WAIT_CONFIG_REQ --> OPEN: 收到配置请求并完成交换
    WAIT_CONFIG_REQ --> CLOSED: 配置失败/拒绝

    OPEN --> WAIT_DISCONNECT: 主动关闭通道
    OPEN --> CLOSED: 收到远端断开请求
    WAIT_DISCONNECT --> CLOSED: 收到断开响应

    note right of OPEN
        可传输数据
        支持模式：
        - 基本模式 (Basic)
        - ERTM (增强重传)
        - 信用流控 (LE Credit-Based)
    end note
```

---

### 8. BTStack 初始化启动流程图

```mermaid
sequenceDiagram
    participant Main as main()
    participant BTStack as btstack_main()
    participant L2CAP as L2CAP
    participant SM as SM
    participant ATT as ATT/GATT
    participant HCI as HCI 层
    participant HW as 蓝牙控制器

    Main->>BTStack: 进入用户初始化
    BTStack->>L2CAP: l2cap_init()
    L2CAP-->>BTStack: 完成

    BTStack->>SM: sm_init()
    SM-->>BTStack: 完成

    BTStack->>ATT: att_server_init() / gatt_client_init()
    ATT-->>BTStack: 完成

    BTStack->>BTStack: 注册 packet_handler

    BTStack->>HCI: hci_power_control(HCI_POWER_ON)

    HCI->>HW: 传输层 open()
    HCI->>HW: HCI_Reset 命令
    HW-->>HCI: 命令完成事件
    HCI->>HW: HCI_Read_Local_Version_Information
    HW-->>HCI: 版本信息
    HCI->>HW: HCI_Read_Buffer_Size
    HW-->>HCI: 缓冲区大小
    HCI->>HW: HCI_Read_BD_ADDR
    HW-->>HCI: 设备地址

    HCI->>HCI: 状态切换为 WORKING
    HCI-->>BTStack: 回调通知 (HCI_EVENT_POWER_ON)
    BTStack-->>Main: 蓝牙已就绪
```

---

### 9. 完整数据流向全景图

```mermaid
flowchart LR
    subgraph 应用层
        APP[应用代码]
    end

    subgraph 配置文件层
        GATT[GATT]
        SPP[SPP]
        A2DP[A2DP]
        HID[HID]
    end

    subgraph 协议层
        ATT[ATT]
        SM[SM]
        RFCOMM[RFCOMM]
        SDP[SDP]
        L2CAP[L2CAP]
    end

    subgraph HCI与传输
        HCI[HCI]
        TRANS[传输层<br>H4/H5/USB/SPI]
    end

    subgraph 硬件
        CTRL[蓝牙控制器]
    end

    APP --> GATT & SPP & A2DP & HID

    GATT --> ATT
    SPP --> RFCOMM & SDP
    A2DP --> RFCOMM & SDP
    HID --> L2CAP

    ATT --> L2CAP
    SM --> L2CAP
    RFCOMM --> L2CAP
    SDP --> L2CAP

    L2CAP --> HCI
    HCI --> TRANS
    TRANS --> CTRL

    APP -.->|事件回调| APP
    CTRL -.->|事件/数据| HCI
```

---

### 10. 协议层与配置文件层对应关系表（可视化）

```mermaid
graph TD
    subgraph 配置文件层
        GATT_Prof[GATT]
        SPP_Prof[SPP]
        A2DP_Prof[A2DP]
        HID_Prof[HID]
        OBEX_Prof[OBEX]
    end

    subgraph 协议层
        ATT_Proto[ATT]
        SM_Proto[SM]
        RFCOMM_Proto[RFCOMM]
        SDP_Proto[SDP]
        L2CAP_Proto[L2CAP]
    end

    GATT_Prof --> ATT_Proto
    GATT_Prof --> SM_Proto
    SPP_Prof --> RFCOMM_Proto
    SPP_Prof --> SDP_Proto
    A2DP_Prof --> RFCOMM_Proto
    A2DP_Prof --> SDP_Proto
    HID_Prof --> L2CAP_Proto
    OBEX_Prof --> RFCOMM_Proto

    ATT_Proto --> L2CAP_Proto
    SM_Proto --> L2CAP_Proto
    RFCOMM_Proto --> L2CAP_Proto
    SDP_Proto --> L2CAP_Proto
```

---

以上补充的 5 张图，连同你原有图表，共同构成了一个完整的 BTStack 可视化分析体系：

| 图表                       | 视角         |
| -------------------------- | ------------ |
| 1. 整体分层架构            | 宏观         |
| 2. 协议层内部关系          | 协议间依赖   |
| 3. `gatt_counter` 工作流程 | 具体示例     |
| 4. L2CAP 通道建立          | 经典蓝牙流程 |
| 5. 数据包接收处理          | 数据流       |
| **6. HCI 状态机**          | 状态管理     |
| **7. L2CAP 状态机**        | 通道生命周期 |
| **8. 初始化流程**          | 启动时序     |
| **9. 全景数据流向**        | 完整数据路径 |
| **10. 协议/Profile 对应**  | 层次映射     |

你可以将这些图表汇总到文档中，形成一套完整的 BTStack 源码分析可视化资料。

---



### `pico_btstack_cyw43`底层通信库

#### btstack发送到cyw43

**hci_transport_cyw43_send_packet**这个函数会执行发送到cyw43蓝牙芯片中

```c
static int hci_transport_cyw43_send_packet(uint8_t packet_type, uint8_t *packet, int size) {
    // store packet type before actual data and increase size
    // This relies on HCI_OUTGOING_PRE_BUFFER_SIZE being set
    uint8_t *buffer = &packet[-CYW43_PACKET_HEADER_SIZE];
    uint32_t buffer_size = size + CYW43_PACKET_HEADER_SIZE;
    buffer[3] = packet_type;

    CYW43_THREAD_ENTER
    int err = cyw43_bluetooth_hci_write(buffer, buffer_size);

    if (err != 0) {
        CYW43_PRINTF("Failed to send cyw43 hci packet: %d\n", err);
        assert(false);
    } else {
        BT_DEBUG("bt sent %lu\n", buffer_size);
    }
    CYW43_THREAD_EXIT
    return err;
}
```

```c
static const hci_transport_t hci_transport_cyw43 = {
        /* const char * name; */                                        "CYW43",
        /* void   (*init) (const void *transport_config); */            &hci_transport_cyw43_init,
        /* int    (*open)(void); */                                     &hci_transport_cyw43_open,
        /* int    (*close)(void); */                                    &hci_transport_cyw43_close,
        /* void   (*register_packet_handler)(void (*handler)(...); */   &hci_transport_cyw43_register_packet_handler,
        /* int    (*can_send_packet_now)(uint8_t packet_type); */       NULL,
        /* int    (*send_packet)(...); */                               &hci_transport_cyw43_send_packet,
        /* int    (*set_baudrate)(uint32_t baudrate); */                NULL,
        /* void   (*reset_link)(void); */                               NULL,
        /* void   (*set_sco_config)(uint16_t voice_setting, int num_connections); */ NULL,
};

const hci_transport_t *hci_transport_cyw43_instance(void) {
    return &hci_transport_cyw43;
}
```

`HCI`初始化调用`hci_transport_cyw43_instance`,将结构体绑定到`hci_stack_t`

#### cyw43发送到btstack

接收函数使用中断进行实现

此函数由`cyw43`中断上下文进行调用

```c
// This is called from cyw43_poll_func.
void cyw43_bluetooth_hci_process(void) {
    if (hci_transport_ready) {
        btstack_run_loop_poll_data_sources_from_irq();
    }
}
```

### `HCI`解析

基础数据结构

```c
typedef struct {
    // transport component with configuration
    const hci_transport_t * hci_transport;
    const void            * config;

    // chipset driver
    const btstack_chipset_t * chipset;

    // chipset driver requires pre-init
    bool chipset_pre_init;

    // use AIROC Download mode (same as ENABLE_AIROC_DOWNLOAD_MODE)
    bool init_airoc_download_mode;

    // hardware power controller
    const btstack_control_t * control;

#ifdef ENABLE_CLASSIC
    /* link key db */
    const btstack_link_key_db_t * link_key_db;
#endif

    // list of existing baseband connections
    btstack_linked_list_t     connections;

    /* callback to L2CAP layer */
    btstack_packet_handler_t acl_packet_handler;

    /* callback for SCO data */
    btstack_packet_handler_t sco_packet_handler;

    /* callbacks for events */
    btstack_linked_list_t event_handlers;

#ifdef ENABLE_CLASSIC
    /* callback for reject classic connection */
    int (*gap_classic_accept_callback)(bd_addr_t addr, hci_link_type_t link_type);
#endif

    // hardware error callback
    void (*hardware_error_callback)(uint8_t error);

#ifdef ENABLE_LE_ISOCHRONOUS_STREAMS
    /* callback for ISO data */
    btstack_packet_handler_t iso_packet_handler;

    /* fragmentation for ISO data */
    uint16_t  iso_fragmentation_pos;
    uint16_t  iso_fragmentation_total_size;
    bool      iso_fragmentation_tx_active;

    uint8_t   iso_packets_to_queue;
    // group id and type of active operation
    hci_iso_type_t iso_active_operation_type;
    uint8_t iso_active_operation_group_id;

    // list of iso streams
    btstack_linked_list_t iso_streams;

    // list of BIGs and BIG Syncs
    btstack_linked_list_t le_audio_bigs;
    btstack_linked_list_t le_audio_big_syncs;

    // list of CIGs
    btstack_linked_list_t le_audio_cigs;
#endif

    // basic configuration
    const char *       local_name;
    const uint8_t *    eir_data;
    uint32_t           class_of_device;
    bd_addr_t          local_bd_addr;
    uint16_t           default_link_policy_settings;
    uint8_t            allow_role_switch;
    uint8_t            ssp_enable;
    uint8_t            ssp_io_capability;
    uint8_t            ssp_authentication_requirement;
    uint8_t            ssp_auto_accept;
    bool               secure_connections_enable;
    bool               secure_connections_active;
    inquiry_mode_t     inquiry_mode;

#ifdef ENABLE_CLASSIC
    /* GAP tasks, see GAP_TASK_* */
    uint16_t           gap_tasks_classic;

    /* write page scan activity */
    uint16_t           new_page_scan_interval;
    uint16_t           new_page_scan_window;

    /* write page scan type */
    uint8_t            new_page_scan_type;

    /* write page timeout */
    uint16_t           page_timeout;

    // Errata-11838 mandates 7 bytes for GAP Security Level 1-3, we use 16 as default
    uint8_t            gap_required_encyrption_key_size;

    uint16_t           link_supervision_timeout;
    uint16_t           automatic_flush_timeout;

    gap_security_level_t gap_security_level;
    gap_security_level_t gap_minimal_service_security_level;
    gap_security_mode_t  gap_security_mode;

    uint32_t            inquiry_lap;      // GAP_IAC_GENERAL_INQUIRY or GAP_IAC_LIMITED_INQUIRY
    uint16_t            inquiry_scan_interval;
    uint16_t            inquiry_scan_window;
    int8_t              inquiry_tx_power_level;

    bool                gap_secure_connections_only_mode;
#endif

    // single buffer for HCI packet assembly + additional prebuffer for H4 drivers
    uint8_t   * hci_packet_buffer;
    uint8_t   hci_packet_buffer_data[HCI_OUTGOING_PRE_BUFFER_SIZE + HCI_OUTGOING_PACKET_BUFFER_SIZE];
    bool      hci_packet_buffer_reserved;
    uint16_t  acl_fragmentation_pos;
    uint16_t  acl_fragmentation_total_size;
    uint8_t   acl_fragmentation_tx_active;

    /* host to controller flow control */
    uint8_t  num_cmd_packets;
    uint8_t  acl_packets_total_num;
    uint16_t acl_data_packet_length;
    uint8_t  sco_packets_total_num;
    uint8_t  sco_data_packet_length;
    uint8_t  synchronous_flow_control_enabled;
    uint8_t  le_acl_packets_total_num;
    uint16_t le_data_packets_length;
    uint8_t  le_iso_packets_total_num;
    uint16_t le_iso_packets_length;
    uint8_t  sco_waiting_for_can_send_now;
    bool     sco_can_send_now;

#ifdef ENABLE_HCI_ACL_PACKET_RESERVATION
    uint8_t  acl_packets_reserved;
#endif

    /* local supported features */
    uint8_t local_supported_features[8];

    /* local supported commands summary - complete info is 64 bytes */
    uint32_t local_supported_commands;

    /* bluetooth device information from hci read local version information */
    // uint16_t hci_version;
    // uint16_t hci_revision;
    // uint16_t lmp_version;
    uint16_t manufacturer;
    // uint16_t lmp_subversion;

    // usable ACL packet types given HCI_ACL_BUFFER_SIZE and local supported features
    uint16_t usable_packet_types_acl;

    // enabled ACL packet types
    uint16_t enabled_packet_types_acl;

    // usable SCO packet types given local supported features
    uint16_t usable_packet_types_sco;

    /* hci state machine */
    HCI_STATE      state;
    hci_substate_t substate;
    btstack_timer_source_t timeout;
    btstack_chipset_result_t chipset_result;

    uint16_t  last_cmd_opcode;

    uint8_t   cmds_ready;

    /* buffer for scan enable cmd - 0xff no change */
    uint8_t   new_scan_enable_value;

    uint8_t   discoverable;
    uint8_t   connectable;
    uint8_t   bondable;

    uint8_t   inquiry_state;    // see hci.c for state defines
    uint16_t  inquiry_max_period_length;
    uint16_t  inquiry_min_period_length;

    bd_addr_t remote_name_addr;
    uint16_t  remote_name_clock_offset;
    uint8_t   remote_name_page_scan_repetition_mode;
    uint8_t   remote_name_state;    // see hci.c for state defines

    bd_addr_t gap_pairing_addr;
    uint8_t   gap_pairing_state;    // see hci.c for state defines
    uint8_t   gap_pairing_pin_len;
    union {
        const uint8_t * gap_pairing_pin;
        uint32_t     gap_pairing_passkey;
    } gap_pairing_input;

    uint16_t  sco_voice_setting;

    uint8_t   loopback_mode;

    // buffer for single connection decline
    uint8_t   decline_reason;
    bd_addr_t decline_addr;

#ifdef ENABLE_HCI_CONTROLLER_TO_HOST_FLOW_CONTROL
    uint8_t   host_completed_packets;
#endif

#ifdef ENABLE_BLE
    uint8_t   le_own_addr_type;
    bd_addr_t le_random_address;
    uint8_t   le_random_address_set;

    // LE Whitelist Management
    uint8_t               le_whitelist_capacity;
    btstack_linked_list_t le_whitelist;

    // Connection parameters
    uint16_t le_connection_scan_interval;
    uint16_t le_connection_scan_window;
    uint16_t le_connection_interval_min;
    uint16_t le_connection_interval_max;
    uint16_t le_connection_latency;
    uint16_t le_supervision_timeout;
    uint16_t le_minimum_ce_length;
    uint16_t le_maximum_ce_length;

    // GAP Privacy
    btstack_linked_list_t gap_privacy_clients;

    // track active LE LMP commands
    hci_con_handle_t le_active_command_con_handle;

#ifdef ENABLE_HCI_COMMAND_STATUS_DISCARDED_FOR_FAILED_CONNECTIONS_WORKAROUND
    hci_con_handle_t hci_command_con_handle;
#endif
#endif

#ifdef ENABLE_LE_CENTRAL
    bool   le_scanning_enabled;
    bool   le_scanning_active;

    le_connecting_state_t le_connecting_state;
    le_connecting_state_t le_connecting_request;

    bool     le_scanning_param_update;
    uint8_t  le_scan_filter_duplicates;
    uint8_t  le_scan_type;
    uint8_t  le_scan_filter_policy;
    uint8_t  le_scan_phys;
    uint16_t le_scan_interval;
    uint16_t le_scan_window;

    uint8_t  le_connection_own_addr_type;
    uint8_t  le_connection_phys;
    bd_addr_t le_connection_own_address;

#ifdef ENABLE_LE_EXTENDED_ADVERTISING
    btstack_linked_list_t le_periodic_advertiser_list;
    uint16_t        le_periodic_terminate_sync_handle;

    // Periodic Advertising Sync parameters
    uint8_t         le_periodic_sync_options;
    uint8_t         le_periodic_sync_advertising_sid;
    bd_addr_type_t  le_periodic_sync_advertiser_address_type;
    bd_addr_t       le_periodic_sync_advertiser_address;
    uint16_t        le_periodic_sync_skip;
    uint16_t        le_periodic_sync_timeout;
    uint8_t         le_periodic_sync_cte_type;
    le_connecting_state_t le_periodic_sync_state;
    le_connecting_state_t le_periodic_sync_request;

    // Periodic Advertising Sync Transfer (PAST)
    bool     le_past_set_default_params;
    uint8_t  le_past_mode;
    uint16_t le_past_skip;
    uint16_t le_past_sync_timeout;
    uint8_t  le_past_cte_type;
#endif
#endif

    le_connection_parameter_range_t le_connection_parameter_range;

    // TODO: move LE_ADVERTISEMENT_TASKS_SET_ADDRESS flag which is used for both roles into
    //       some generic gap_le variable. See also: LE_ADVERTISEMENT_TASKS_PRIVACY_NOTIFY and
    //       LE_ADVERTISEMENT_STATE_PRIVACY_PENDING
    uint16_t  le_advertisements_todo;
    uint8_t   le_advertisements_state;

#ifdef ENABLE_LE_PERIPHERAL
    uint8_t  * le_advertisements_data;
    uint8_t    le_advertisements_data_len;

    uint8_t  * le_scan_response_data;
    uint8_t    le_scan_response_data_len;

    uint16_t le_advertisements_interval_min;
    uint16_t le_advertisements_interval_max;
    uint8_t  le_advertisements_type;
    uint8_t  le_advertisements_direct_address_type;
    uint8_t  le_advertisements_channel_map;
    uint8_t  le_advertisements_filter_policy;
    bd_addr_t le_advertisements_direct_address;
    uint8_t   le_advertisements_own_addr_type;
    bd_addr_t le_advertisements_own_address;

    bool     le_advertisements_enabled_for_current_roles;
    uint8_t le_max_number_peripheral_connections;

#ifdef ENABLE_LE_EXTENDED_ADVERTISING
    btstack_linked_list_t le_advertising_sets;
    uint16_t le_maximum_advertising_data_length;
    uint8_t  le_advertising_set_in_current_command;
    uint16_t le_resolvable_private_address_update_s;
#endif
#endif

#ifdef ENABLE_LE_DATA_LENGTH_EXTENSION
    bool     le_set_data_length_max;

    // LE Data Length
    uint16_t le_supported_max_tx_octets;
    uint16_t le_supported_max_tx_time;
#endif

    // custom BD ADDR
    bd_addr_t custom_bd_addr;
    uint8_t   custom_bd_addr_set;

#ifdef ENABLE_CLASSIC
    uint8_t master_slave_policy;
#endif

    // address and address_type of active create connection command (ACL, SCO, LE)
    bd_addr_t      outgoing_addr;
    bd_addr_type_t outgoing_addr_type;

    // LE Resolving List
#ifdef ENABLE_LE_PRIVACY_ADDRESS_RESOLUTION
    le_privacy_mode_t         le_privacy_mode;
    le_resolving_list_state_t le_resolving_list_state;
    uint16_t                  le_resolving_list_size;
    uint8_t                   le_resolving_list_add_entries[(MAX_NUM_RESOLVING_LIST_ENTRIES + 7) / 8];
    uint8_t                   le_resolving_list_set_privacy_mode[(MAX_NUM_RESOLVING_LIST_ENTRIES + 7) / 8];
	uint8_t                   le_resolving_list_remove_entries[(MAX_NUM_RESOLVING_LIST_ENTRIES + 7) / 8];
#endif

#ifdef ENABLE_CLASSIC_PAIRING_OOB
	bool                      classic_read_local_oob_data;
	hci_con_handle_t          classic_oob_con_handle;
#endif

#ifdef HAVE_SCO_TRANSPORT
	const btstack_sco_transport_t * sco_transport;
#endif
} hci_stack_t;

```

好的，我来对 `hci_stack_t` 这个核心结构体进行分组解析。它是 BTStack 中 HCI 层的“总控中心”，几乎囊括了所有运行时状态、配置和资源管理。理解它的每个成员，就掌握了 HCI 层的工作机制。

---

#### 🧱 一、硬件抽象与传输层

| 成员                       | 作用                                                         |
| -------------------------- | ------------------------------------------------------------ |
| `hci_transport`            | 指向传输层接口（如 H4 UART、USB、SPI 等）的函数表，负责实际的数据收发。 |
| `config`                   | 传输层特定的配置参数（如波特率、流控设置），由具体传输实现定义。 |
| `chipset`                  | 芯片专属驱动接口，用于处理非标准 HCI 命令或特定芯片的初始化序列（如 CSR、Broadcom 等）。 |
| `chipset_pre_init`         | 标志是否需要执行芯片的预初始化（如固件下载）。               |
| `init_airoc_download_mode` | 是否启用 AIROC（Infineon/Cypress 芯片）的下载模式，用于烧录固件。 |
| `control`                  | 硬件电源控制接口（如开启/关闭蓝牙、重置芯片），独立于 HCI 传输层。 |
| `sco_transport`（可选）    | SCO（同步连接）音频数据的专用传输接口，用于语音等实时数据。  |

---

#### 🔗 二、连接管理与回调

| 成员                                      | 作用                                                         |
| ----------------------------------------- | ------------------------------------------------------------ |
| `connections`                             | 链表头，存储所有活跃的基带连接（ACL、SCO 等）的信息（`hci_connection_t`）。 |
| `acl_packet_handler`                      | 回调函数指针，由 L2CAP 层注册，用于接收 ACL 数据包。         |
| `sco_packet_handler`                      | 回调函数指针，由上层（如音频应用）注册，接收 SCO 数据。      |
| `event_handlers`                          | 事件处理器链表，允许多个模块监听 HCI 事件（如连接完成、断开）。 |
| `gap_classic_accept_callback`（经典蓝牙） | 回调函数，用于决定是否接受传入的经典蓝牙连接请求。           |
| `hardware_error_callback`                 | 硬件错误时的回调（如控制器崩溃）。                           |

---

#### ⚙️ 三、核心配置与运行参数

| 成员                                    | 作用                                                |
| --------------------------------------- | --------------------------------------------------- |
| `local_name`                            | 设备名称（用于 EIR/查询响应）。                     |
| `eir_data`                              | 扩展查询响应（EIR）数据，包含设备服务 UUID 等信息。 |
| `class_of_device`                       | 设备类别（Class of Device），用于经典蓝牙设备发现。 |
| `local_bd_addr`                         | 本机蓝牙设备地址（BD_ADDR）。                       |
| `custom_bd_addr` / `custom_bd_addr_set` | 允许覆盖默认地址（如使用自定义 OUI）。              |
| `default_link_policy_settings`          | 默认链路策略（如角色切换、嗅探模式）。              |
| `allow_role_switch`                     | 是否允许在连接建立时切换主从角色。                  |
| `ssp_enable`                            | 是否启用安全简单配对（SSP）。                       |
| `ssp_io_capability`                     | SSP 的 IO 能力（如显示、键盘）。                    |
| `ssp_authentication_requirement`        | SSP 认证要求（如是否需要 MITM 保护）。              |
| `secure_connections_enable` / `active`  | 是否启用/激活安全连接（蓝牙 4.2+）。                |
| `inquiry_mode`                          | 查询模式（标准或带 RSSI）。                         |
| `link_key_db`（经典蓝牙）               | 链接密钥数据库接口，用于存储配对密钥。              |

---

#### 📦 四、数据包缓冲区与流控

| 成员                                                  | 作用                                              |
| ----------------------------------------------------- | ------------------------------------------------- |
| `hci_packet_buffer` / `hci_packet_buffer_data`        | 用于组装 HCI 数据包的静态缓冲区（含预处理空间）。 |
| `acl_fragmentation_pos/total_size/tx_active`          | ACL 数据分片发送的状态控制（用于大包拆分）。      |
| `num_cmd_packets`                                     | 控制器允许发送的 HCI 命令包数量（流控）。         |
| `acl_packets_total_num` / `acl_data_packet_length`    | 控制器支持的 ACL 包总数和最大包长度。             |
| `sco_packets_total_num` / `sco_data_packet_length`    | SCO 包相关流控参数。                              |
| `le_acl_packets_total_num` / `le_data_packets_length` | LE ACL 包的流控参数（与经典分开）。               |
| `synchronous_flow_control_enabled`                    | 是否启用了同步（SCO）流控。                       |
| `acl_packets_reserved`（可选）                        | 预留的 ACL 包数，用于高优先级消息。               |

---

#### 🧠 五、状态机与任务管理

| 成员                                                 | 作用                                                         |
| ---------------------------------------------------- | ------------------------------------------------------------ |
| `state`                                              | HCI 主状态（`HCI_STATE_OFF`、`INITIALIZING`、`WORKING` 等）。 |
| `substate`                                           | 子状态，用于初始化过程中的细粒度步骤。                       |
| `timeout`                                            | 定时器源，用于各种超时处理（如查询超时）。                   |
| `chipset_result`                                     | 芯片初始化结果，用于异步操作。                               |
| `last_cmd_opcode`                                    | 最后发送的命令操作码，用于匹配命令完成事件。                 |
| `discoverable` / `connectable` / `bondable`          | 设备发现性、可连接性和可绑定性标志。                         |
| `inquiry_state` / `remote_name_state`                | 查询和远程名称请求的内部状态。                               |
| `gap_pairing_state`                                  | 配对流程状态。                                               |
| `le_advertisements_state` / `le_advertisements_todo` | LE 广播相关任务状态。                                        |

---

#### 📡 六、经典蓝牙（BR/EDR）专用

| 成员                                       | 作用                                    |
| ------------------------------------------ | --------------------------------------- |
| `gap_tasks_classic`                        | 经典蓝牙 GAP 任务标志（如查询、寻呼）。 |
| `new_page_scan_interval/window/type`       | 寻呼扫描参数（动态修改）。              |
| `page_timeout`                             | 寻呼超时时间。                          |
| `gap_required_encryption_key_size`         | 最小加密密钥长度要求（安全等级）。      |
| `gap_security_level` / `gap_security_mode` | 安全等级和模式。                        |
| `inquiry_lap`                              | 查询访问码（通用/受限查询）。           |
| `inquiry_scan_interval/window`             | 查询扫描参数。                          |
| `inquiry_tx_power_level`                   | 查询响应发射功率。                      |
| `gap_secure_connections_only_mode`         | 是否强制仅使用安全连接。                |
| `master_slave_policy`                      | 主从角色偏好。                          |

---

#### 🔵 七、低功耗蓝牙（BLE）专用

| 成员                                               | 作用                                        |
| -------------------------------------------------- | ------------------------------------------- |
| `le_own_addr_type` / `le_random_address`           | 本机 LE 地址类型（公共/随机）及随机地址值。 |
| `le_whitelist` / `le_whitelist_capacity`           | 白名单管理（允许连接的设备）。              |
| `le_connection_scan_interval/window`               | 连接建立时的扫描参数。                      |
| `le_connection_interval_min/max`                   | 连接间隔范围。                              |
| `le_connection_latency` / `le_supervision_timeout` | 连接延迟和监督超时。                        |
| `gap_privacy_clients`                              | 隐私功能（地址解析）客户端列表。            |
| `le_connection_parameter_range`                    | 连接参数更新范围限制。                      |
| `le_max_number_peripheral_connections`             | 作为外设允许的最大连接数。                  |

---

#### 📢 八、LE 广播（Advertiser / Scanner）相关

| 成员                                      | 作用                             |
| ----------------------------------------- | -------------------------------- |
| `le_advertisements_data` / `len`          | 广播数据载荷。                   |
| `le_scan_response_data` / `len`           | 扫描响应数据。                   |
| `le_advertisements_interval_min/max`      | 广播间隔范围。                   |
| `le_advertisements_type`                  | 广播类型（可连接、不可连接等）。 |
| `le_advertisements_filter_policy`         | 广播过滤策略。                   |
| `le_scanning_enabled` / `active`          | 扫描状态标志。                   |
| `le_scan_type` / `filter_policy` / `phys` | 扫描类型、过滤策略和物理层。     |
| `le_scan_interval` / `window`             | 扫描间隔和窗口。                 |
| `le_scan_filter_duplicates`               | 是否过滤重复广播。               |

---

#### 🧩 九、LE 扩展功能（4.0+ / 5.0+）

| 成员                                                     | 作用                                 |
| -------------------------------------------------------- | ------------------------------------ |
| `le_advertising_sets`（扩展广播）                        | 管理多个广播集（支持多组广播数据）。 |
| `le_periodic_advertiser_list` / `le_periodic_sync_state` | 周期广播同步管理。                   |
| `le_periodic_sync_*` 参数                                | 周期广播同步参数（跳过数、超时等）。 |
| `le_past_*`                                              | 周期广播同步传输（PAST）相关参数。   |
| `le_set_data_length_max`（数据长度扩展）                 | 是否启用最大数据长度。               |
| `le_supported_max_tx_octets/time`                        | 控制器支持的最大发送字节数和时间。   |
| `le_resolving_list_*`（隐私地址解析）                    | 解析列表管理，用于 RPA 地址解析。    |
| `le_privacy_mode`                                        | 隐私模式（设备地址解析策略）。       |

---

#### 🔄 十、其他辅助字段

| 成员                                    | 作用                                             |
| --------------------------------------- | ------------------------------------------------ |
| `manufacturer`                          | 制造商 ID（读取自控制器版本信息）。              |
| `local_supported_features` / `commands` | 本机支持的 LMP 特性和 HCI 命令（用于能力判断）。 |
| `usable_packet_types_acl` / `sco`       | 根据能力和缓冲区大小计算出的可用包类型。         |
| `enabled_packet_types_acl`              | 实际启用的 ACL 包类型（可配置）。                |
| `loopback_mode`                         | 回环模式（调试）。                               |
| `outgoing_addr` / `outgoing_addr_type`  | 当前正在发起的连接的目标地址和类型。             |
| `decline_reason` / `decline_addr`       | 用于拒绝连接请求时记录原因和地址。               |
| `le_active_command_con_handle`          | 当前正在执行的 LE 命令所关联的连接句柄。         |

---

#### 💡 总结

`hci_stack_t` 的设计体现了 BTStack 的 **模块化** 和 **可配置性**：

- **硬件抽象层**：通过 `transport`、`chipset`、`control` 等接口分离底层细节。
- **灵活的回调机制**：允许上层（L2CAP、GAP、应用）注册自己的处理函数。
- **完整的状态管理**：涵盖从初始化到工作、查询、配对、扫描等所有状态。
- **流控和缓冲区管理**：确保数据可靠传输，适应不同控制器能力。
- **丰富的特性支持**：通过条件编译（`ENABLE_*`）支持经典蓝牙、BLE、扩展广播、隐私等高级功能。



### 协议管理

BTStack 的**协议层**是协议栈的核心骨架，它建立在 HCI 层之上，为上层应用和配置文件提供标准化的通信服务。协议层包含 L2CAP、RFCOMM、SDP、ATT 和 SM 等模块，分别负责多路复用、串口仿真、服务发现、属性访问和安全加密。下面我将逐一深入分析各个协议模块的设计与实现。

---

#### 一、L2CAP（逻辑链路控制与适配协议）

L2CAP 是协议层最基础、最重要的模块，它承上启下，为上层协议提供可靠的数据通道。

##### 1.1 核心职责

- **协议多路复用**：通过通道标识符（CID）区分不同的上层协议（如 RFCOMM 使用固定 CID `0x0001`，ATT 使用 `0x0004`，SDP 使用 `0x0001`（经典）或动态分配的 CID）。
- **分段与重组（SAR）**：将上层的大数据包（如 SDP 查询）拆分为符合 HCI ACL 包最大长度的片段发送，并在接收端重组。
- **流控与拥塞控制**：基于信用的流控机制（在 BLE 中为 LE 信用流控），防止数据溢出。
- **连接参数管理**：负责连接参数更新请求、通道建立与释放。

##### 1.2 关键数据结构

**通道管理**：每个 L2CAP 通道由 `l2cap_channel_t` 结构体表示，其中包含：

- `local_cid`、`remote_cid`：本地和远端通道标识符。
- `psm`：协议/服务多路复用器（上层协议标识，如 RFCOMM 的 PSM=0x0003）。
- `state`：通道状态（`CLOSED`、`WAIT_CONNECT_RSP`、`OPEN`、`WAIT_DISCONNECT` 等）。
- `configuration`：MTU、流控模式、重传参数等。
- 指向上层协议的回调函数 `packet_handler`。

全局维护 `l2cap_single` 结构体（实质上是 `l2cap_stack_t`），管理所有通道列表、固定通道映射、配置参数等。

##### 1.3 状态机与关键流程

**通道建立（以经典蓝牙为例）**：
1. 上层调用 `l2cap_create_channel()`，指定 PSM 和远端地址。
2. L2CAP 发送 `L2CAP_CONNECTION_REQ` 命令，状态转为 `WAIT_CONNECT_RSP`。
3. 收到远端 `L2CAP_CONNECTION_RSP` 响应（成功），状态转为 `OPEN`，并回调上层通知。
4. 若连接失败，则回调错误码。

**数据发送**：`l2cap_send()` 将数据按 MTU 分片，通过 `hci_send_acl_packet()` 下发。接收时，`l2cap_acl_handler()` 将分片重组后再回调上层。

**LE 增强功能**：支持 LE 信用流控（`L2CAP_CREDIT_BASED_CONNECTION_REQ`），允许接收方告知发送方可用的缓存数量，避免丢包。

##### 1.4 主要 API 与交互

- `l2cap_init()`：初始化 L2CAP 栈，注册固定通道。
- `l2cap_create_channel()`：发起连接请求。
- `l2cap_send()`：发送数据。
- `l2cap_close_channel()`：关闭通道。

##### 源码分析

好的，接下来我们深入 `l2cap.c` 的源码，剖析 BTStack 中 L2CAP（逻辑链路控制与适配协议）层的实现。

`l2cap.c` 是 BTStack 协议层的“交通枢纽”，位于 HCI 层之上，为上层协议（RFCOMM、SDP、ATT 等）提供标准化的数据通道服务。它屏蔽了底层 HCI 和物理链路的复杂性，负责**协议多路复用**、**数据包的分片与重组 (SAR)** 以及**流控**等核心功能。

---

#### 🧱 核心数据结构

L2CAP 层的运作围绕几个核心数据结构展开。

*   **`l2cap_channel_t`**：核心结构体，代表一个 L2CAP 逻辑通道。它包含了通道的所有信息，如本地和远端的通道标识符 (CID)、状态 (`state`)、配置 (MTU 等)、以及各种模式（ERTM、CBM）下的特定状态变量。`l2cap.c` 中维护着一个全局链表 `l2cap_channels` 来管理所有活跃通道。
*   **`l2cap_service_t`**：代表一个 L2CAP 服务，用于监听和接受来自远端的传入连接请求。
*   **`l2cap_fixed_channel_t`**：代表固定通道。这类通道在 ACL 连接建立后即自动可用，无需经过复杂的建立流程。例如，ATT 和 SM 就使用固定的 LE 通道。
*   **信令 (Signaling) 相关**：通道的建立、配置和释放由 L2CAP 的信令协议处理，这部分逻辑主要在 `l2cap_signaling.c` 中实现。

#### 📡 核心功能与源码分析

L2CAP 的主要功能是通过一系列关键函数实现的。

##### 1. 通道管理与多路复用

*   **通道创建**：上层协议（如 RFCOMM）通过调用 `l2cap_create_channel()` 来发起连接。该函数会创建一个新的 `l2cap_channel_t` 实例，分配本地 CID，并向远端设备发送 L2CAP 连接请求信令包。
*   **服务注册**：一个作为服务端的设备通过 `l2cap_register_service()` 来注册一个 `l2cap_service_t`。这相当于告诉 L2CAP 层：“如果远端请求连接某个 PSM（协议/服务多路复用器），请接受并通知我”。
*   **固定通道注册**：`l2cap_register_fixed_channel()` 函数用于注册一个固定通道。它主要是将一个 `packet_handler` 回调函数与一个特定的 CID 绑定。

##### 2. 数据包的分片与重组 (SAR)

*   **分片 (Tx)**：当上层协议通过 `l2cap_send()` 发送一个大于当前通道 MTU 的数据包时，L2CAP 层会将其拆分成多个更小的“段”（Segment）。每个段都会被封装成独立的 L2CAP 数据包，并通过 HCI 层发送。
*   **重组 (Rx)**：在接收端，`l2cap_acl_handler()` 函数是处理来自 HCI 层 ACL 数据的入口。它会解析 L2CAP 包头，根据 CID 查找对应的通道。如果是分片包，L2CAP 层会将其暂存，直到收到所有分片，然后重组为完整的 SDU（服务数据单元），再通过通道的 `packet_handler` 回调上报给上层协议。

##### 3. 状态机管理

每个 `l2cap_channel_t` 都拥有一个状态机，管理其生命周期。主要状态包括：
*   `L2CAP_STATE_CLOSED`：初始关闭状态。
*   `L2CAP_STATE_WILL_SEND_CONNECTION_REQUEST`：即将发送连接请求。
*   `L2CAP_STATE_WAIT_CONNECT_RSP`：等待远端回应连接请求。
*   `L2CAP_STATE_CONFIG`：正在交换配置选项（如 MTU）。
*   `L2CAP_STATE_OPEN`：通道已建立，可以传输数据。

通道的状态转换由信令事件（如收到 `L2CAP_CONNECTION_RSP`）驱动。

##### 4. 多模式支持

为了适应不同场景，L2CAP 支持多种工作模式。

*   **基本模式 (Basic Mode)**：最简单的模式，提供不可靠的数据传输服务。
*   **增强重传模式 (ERTM)**：提供可靠的数据传输，通过重传机制纠正丢失或损坏的数据包。源码中可以看到 `l2cap_ertm_retransmit_unacknowledged_frames()` 等函数来处理重传逻辑。
*   **LE 信用流控模式 (LE Credit-Based Flow Control)**：专为 BLE 设计的高效流控机制。通信双方通过交换“信用”来控制数据发送速率，每个信用代表可以发送一个 L2CAP 数据包的权限。在 BLE 中，ATT 协议就运行在此类通道上。
*   **增强信用流控模式 (ECBM)**：将信用流控的概念扩展到经典蓝牙。

#### 🔄 关键数据流

*   **发送路径 (Tx)**：上层调用 `l2cap_send()` -> L2CAP 进行分片（如需）-> 调用 HCI 层的 `hci_send_acl_packet()` 或 `hci_send_le_acl_packet()` -> HCI 层通过传输层发送给蓝牙控制器。
*   **接收路径 (Rx)**：HCI 层从控制器收到 ACL 数据包 -> 调用 `l2cap_acl_handler()` -> L2CAP 解析包头，根据 CID 查找通道 -> 重组（如需）-> 通过通道的 `packet_handler` 回调上报给上层。

#### 📝 关键配置与资源管理

BTStack 采用静态内存分配策略，L2CAP 层的资源（如通道数量）在编译时确定。开发者可以在 `btstack_config.h` 中通过宏定义来配置：

```c
// 定义系统允许的最大 L2CAP 通道数量
#define MAX_NR_L2CAP_CHANNELS 4
```

#### 💎 总结

`l2cap.c` 的实现体现了几个关键设计思想：

*   **分层与解耦**：L2CAP 层作为承上启下的核心，为上层提供了统一的通道抽象，屏蔽了底层 HCI 和物理链路的细节。
*   **通道抽象**：一切通信都围绕 `l2cap_channel_t` 进行，通过 CID 实现多路复用，管理清晰。
*   **状态机驱动**：通道的生命周期通过有限状态机管理，确保了协议交互的正确性。
*   **模式多样化**：通过支持基本模式、ERTM、LE 信用流控等多种模式，兼顾了不同应用场景对可靠性和效率的需求。
*   **资源高效**：采用静态内存分配和可配置的资源上限，使其能很好地运行在资源受限的嵌入式设备上。

###### 初始化过程

```c
void l2cap_init(void){
#ifdef L2CAP_USES_CHANNELS
    l2cap_local_source_cid  = 0x40;
#endif
    l2cap_sig_seq_nr  = 0xff;

#ifdef ENABLE_CLASSIC
    // Setup Connectionless Channel
    l2cap_fixed_channel_classic_connectionless.local_cid     = L2CAP_CID_CONNECTIONLESS_CHANNEL;
    l2cap_fixed_channel_classic_connectionless.channel_type  = L2CAP_CHANNEL_TYPE_CONNECTIONLESS;
    btstack_linked_list_add(&l2cap_channels, (btstack_linked_item_t *) &l2cap_fixed_channel_classic_connectionless);
#endif

#ifdef ENABLE_BLE
    // Setup fixed ATT Channel
    l2cap_fixed_channel_le_att.local_cid    = L2CAP_CID_ATTRIBUTE_PROTOCOL;
    l2cap_fixed_channel_le_att.channel_type = L2CAP_CHANNEL_TYPE_FIXED_LE;
    btstack_linked_list_add(&l2cap_channels, (btstack_linked_item_t *) &l2cap_fixed_channel_le_att);

    // Setup fixed SM Channel
    l2cap_fixed_channel_le_sm.local_cid     = L2CAP_CID_SECURITY_MANAGER_PROTOCOL;
    l2cap_fixed_channel_le_sm.channel_type  = L2CAP_CHANNEL_TYPE_FIXED_LE;
    btstack_linked_list_add(&l2cap_channels, (btstack_linked_item_t *) &l2cap_fixed_channel_le_sm);
#endif
#ifdef ENABLE_CLASSIC
    // Setup fixed SM Channel
    l2cap_fixed_channel_classic_sm.local_cid     = L2CAP_CID_BR_EDR_SECURITY_MANAGER;
    l2cap_fixed_channel_classic_sm.channel_type  = L2CAP_CHANNEL_TYPE_FIXED_CLASSIC;
    btstack_linked_list_add(&l2cap_channels, (btstack_linked_item_t *) &l2cap_fixed_channel_classic_sm);
#endif

#ifdef ENABLE_L2CAP_ENHANCED_CREDIT_BASED_FLOW_CONTROL_MODE
    l2cap_enhanced_mps_min = 0x0001;
    l2cap_enhanced_mps_max = 0xffff;
    l2cap_trigger_run_registration.callback = &l2cap_run_trigger_callback;
#endif

    //
    // register callback with HCI
    //
    l2cap_hci_event_callback_registration.callback = &l2cap_hci_event_handler;
    hci_add_event_handler(&l2cap_hci_event_callback_registration);

    hci_register_acl_packet_handler(&l2cap_acl_handler);

#ifndef ENABLE_EXPLICIT_CONNECTABLE_MODE_CONTROL
#ifdef ENABLE_CLASSIC
    gap_connectable_control(0); // no services yet
#endif
#endif
}
```



---

#### 二、RFCOMM（串口仿真协议）

RFCOMM 是经典蓝牙中常用的协议，用于模拟 RS-232 串口通信，是 SPP（串口配置文件）的基础。

##### 2.1 工作原理

RFCOMM 基于 L2CAP 之上，在一条 L2CAP 通道上复用多个“数据链路”，每个链路由 **数据链路连接标识符（DLCI）** 区分（1~30）。它通过帧结构模拟串口控制信号（如 DTR、RTS）。

##### 2.2 关键结构

- `rfc_session_t`：管理一个 RFCOMM 会话（对应一条 L2CAP 通道），包含 L2CAP 通道句柄、状态、DLCI 映射表等。
- `rfc_channel_t`：表示一个 DLCI 通道，包含发送/接收缓冲区、状态、回调函数。

##### 2.3 状态机

RFCOMM 会话和通道都有状态机。典型通道建立流程：
1. 服务端注册 SPP 服务（通过 `spp_service_add()`，内部会初始化 RFCOMM）。
2. 客户端调用 `rfc_channel_create()`，指定 DLCI 和远端地址。
3. RFCOMM 发送 `SABM` 帧（设置异步平衡模式）请求建立 DLCI。
4. 服务端回复 `UA` 帧（无编号确认），通道建立。
5. 此后通过 `UIH` 帧传输数据。

##### 2.4 源码实现

主要实现位于 `src/rfcomm.c` 和 `src/rfcomm_service.c`。服务端通过注册服务回调，监听传入连接请求。

---

### 三、SDP（服务发现协议）

SDP 是经典蓝牙的目录服务，允许设备查询对端支持的服务和属性。

#### 3.1 协议模型

SDP 采用客户端-服务器模式。服务器维护一个服务记录列表，每个服务记录包含若干属性（如服务名称、UUID、协议参数等）。客户端通过发送 SDP 请求（如服务搜索、属性搜索）来获取信息。

#### 3.2 数据结构

- `sdp_record_t`：服务记录，包含服务句柄、属性列表。
- `sdp_data_t`：属性数据，支持多种数据类型（UUID、整数、字符串、列表等）。

#### 3.3 操作流程

服务端：
1. 使用 `sdp_create_record()` 构建服务记录，填充必要的属性。
2. 调用 `sdp_register_record()` 将记录注册到 SDP 服务器。

客户端：
1. 发送 `SDP_SERVICE_SEARCH_REQ` 或 `SDP_ATTRIBUTE_SEARCH_REQ`。
2. 收到响应后解析结果。

#### 3.4 实现特点

BTStack 将 SDP 服务器集成在 `src/sdp_server.c` 中，并提供了 `sdp_util.c` 作为工具函数，方便构造和解析服务记录。许多 Profile（如 A2DP、HFP）会通过 SDP 注册服务。

---

### 四、ATT（属性协议）

ATT 是 BLE 的基础数据交互协议，采用客户端-服务器模型，服务器维护一个属性数据库，客户端通过读写、通知等操作访问这些属性。

#### 4.1 核心概念

- **属性**：由句柄（Handle）、UUID（类型）、值（Value）和权限（Permissions）组成。
- **属性数据库**：服务端将多个属性组织成表，每个属性有唯一句柄。
- **操作**：客户端请求包括 `Read Request`、`Write Request`、`Exchange MTU`、`Prepare Write` 等；服务器可发送 `Notification` 和 `Indication` 推送数据。

#### 4.2 关键结构

- `att_server_t`：ATT 服务器实例，包含数据库指针、回调函数、MTU 等。
- `att_client_t`：ATT 客户端实例，维护正在进行的请求状态。
- `att_db_*` 系列函数用于构建数据库。

#### 4.3 实现模块

- **服务端**：`att_server.c` 实现服务器逻辑，处理客户端的各种请求，通过回调通知应用层（例如 GATT 层）。
- **客户端**：`att_client.c` 实现客户端请求发送和响应处理。
- **数据库构建**：`att_db.c` 提供便捷的 API 来创建服务和特性。

#### 4.4 关键流程

客户端发起读取：
1. `att_client_read_request()` 发送 ATT Read Request。
2. 服务器收到后，查找数据库，返回 ATT Read Response。
3. 客户端收到响应后通过回调返回数据。

服务器主动推送：
1. 应用层调用 `att_server_notify()`。
2. 服务器发送 ATT Notification 或 Indication。
3. 客户端收到后返回确认（Indication 需要确认）。

ATT 固定使用 L2CAP CID `0x0004`（BLE）。

---

### 五、SM（安全管理器）

SM 负责 BLE 的配对、绑定和加密，支持 LE Secure Connections。

#### 5.1 功能概述

- **配对方法**：Just Works、Passkey Entry、Numeric Comparison、Out-of-Band。
- **密钥分发**：生成并交换 LTK（长期密钥）、IRK（身份解析密钥）、CSRK（连接签名解析密钥）等。
- **绑定**：将配对信息持久化，以便后续重连时快速加密。
- **隐私**：支持私密地址（RPA）解析。

#### 5.2 核心结构

- `sm_t`（或 `sm_stack_t`）：管理每个连接的配对状态，包括当前阶段、密钥、认证要求等。
- 密钥存储：通过 `btstack_link_key_db_t` 接口保存到持久化介质（如 Flash）。

#### 5.3 状态机

SM 状态机包含多个阶段（例如 `SM_PHASE1`、`SM_PHASE2`、`SM_PHASE3`），根据配对方法执行不同的流程。

#### 5.4 交互流程

1. 连接建立后，触发配对请求（可由主机或从机发起）。
2. 交换配对特性（IO 能力、认证要求、密钥分发需求）。
3. 根据配对方法执行密钥生成和交换。
4. 生成长期密钥（LTK）并加密链路。
5. 若绑定，将密钥存储至数据库。

#### 5.5 实现特点

- `sm.c` 实现了完整的配对状态机。
- 与 HCI 层交互（通过发送 HCI LE 加密命令）来完成加密启动。
- 支持 LE Secure Connections（通过 ECDH 密钥交换），由 `sm_crypto.c` 提供加密计算支持。

---

### 六、协议层与 HCI 的交互接口

协议层所有模块最终都通过 HCI 层与控制器通信。交互方式为：

- **下行**：调用 `hci_send_cmd()` 发送 HCI 命令，或 `hci_send_acl_packet()` 发送 ACL 数据。
- **上行**：HCI 层接收到控制器的事件或 ACL 数据后，通过注册的回调函数（如 `acl_packet_handler`）传递给上层协议。例如，L2CAP 的 `l2cap_acl_handler()` 被设为 HCI 层的 ACL 数据处理器。

这种设计将协议层与硬件完全解耦，使 BTStack 易于移植。

---

### 七、总结

BTStack 的协议层是一个结构清晰、功能完备的蓝牙协议栈核心，其设计特点如下：

1. **分层解耦**：L2CAP 作为底层基础，提供多路复用和分段重组；RFCOMM 和 SDP 面向经典蓝牙，ATT 和 SM 面向 BLE，各司其职。
2. **状态机驱动**：每个协议都采用有限状态机管理复杂流程，确保异步操作的正确性。
3. **资源优化**：静态内存分配，避免动态分配开销；通过 `btstack_config.h` 可配置最大通道数、MTU 等。
4. **事件驱动**：所有 API 非阻塞，结果通过回调通知，非常适合嵌入式实时系统。
5. **双模支持**：同时支持经典蓝牙和 BLE，共享同一套 HCI 和调度框架。

### 配置文件



BTStack 的**配置文件层（Profile Layer）**是构建在协议层之上的功能实现层。它将底层协议（L2CAP、RFCOMM、ATT、SDP 等）的能力封装成标准化的应用接口，让开发者可以快速实现特定蓝牙场景（如串口透传、音频播放、人机交互等）。配置文件层与协议层共同协作，并通过统一的回调机制与应用层通信。

---

### 一、配置文件层概述

#### 1.1 定义与职责

- **标准化功能**：每个 Profile 定义了蓝牙设备在特定应用场景下的行为规范（如数据格式、通信流程、状态机），确保不同厂商设备的互操作性。
- **协议封装**：Profile 利用底层协议提供的服务，屏蔽了复杂的协议细节。例如，GATT Profile 封装了 ATT 协议的读写、通知等操作，提供更高级的服务发现和特性访问接口。
- **服务注册与发现**：在经典蓝牙中，Profile 需要向 SDP 注册服务记录；在 BLE 中，则通过 GATT 数据库暴露服务。
- **应用层接口**：Profile 提供面向应用的 API（如 `spp_send_data()`, `gatt_client_read_characteristic_value()`），并通过回调函数将事件（如数据到达、连接状态变化）通知应用层。

#### 1.2 分类

BTStack 支持以下常见 Profile（部分列举）：

| 类别        | Profile                                    | 用途                                  | 依赖协议                 |
| :---------- | :----------------------------------------- | :------------------------------------ | :----------------------- |
| **BLE**     | GATT (Generic Attribute Profile)           | BLE 数据交互的基础，定义服务/特性结构 | ATT                      |
| **BLE**     | GAP (Generic Access Profile)               | 设备发现、连接、广播等基础过程        | HCI, L2CAP, SM           |
| **BLE**     | LESC (LE Secure Connections)               | 安全连接管理                          | SM                       |
| **BLE**     | HIDS (Human Interface Device Service)      | 蓝牙键盘/鼠标等 HID 设备              | GATT                     |
| **BLE**     | BAS (Battery Service)                      | 电池电量服务                          | GATT                     |
| **BLE**     | DIS (Device Information Service)           | 设备信息（制造商、型号等）            | GATT                     |
| **Classic** | SPP (Serial Port Profile)                  | 模拟串口通信                          | RFCOMM, L2CAP, SDP       |
| **Classic** | A2DP (Advanced Audio Distribution Profile) | 音频播放（耳机/音箱）                 | AVDTP, AVRCP, L2CAP, SDP |
| **Classic** | HFP (Hands-Free Profile)                   | 免提通话                              | RFCOMM, SDP              |
| **Classic** | HID (Human Interface Device Profile)       | 鼠标/键盘等                           | L2CAP, SDP               |
| **Classic** | OBEX (Object Exchange)                     | 文件传输                              | RFCOMM                   |

---

### 二、关键 Profile 分析

#### 2.1 GATT（通用属性配置文件）

GATT 是 BLE 通信的基石。它在 ATT 协议之上，定义了**服务（Service）**、**特性（Characteristic）**和**描述符（Descriptor）**的层级结构。

##### 2.1.1 角色与模型

- **GATT Server**：提供属性数据库，包含一个或多个服务，每个服务包含特性和描述符。典型实现为外设（如传感器）。
- **GATT Client**：访问 Server 的属性数据，可执行读取、写入、订阅通知等操作。典型实现为中心（如手机）。

##### 2.1.2 关键数据结构

- **服务**：由 UUID（16/128 位）、特性列表组成。
- **特性**：包含一个值（Value）和若干个描述符，具有属性（读/写/通知等）。
- **描述符**：包括客户端特性配置描述符（CCCD）、用户描述符等。

在源码中，数据库通过 `att_db_util_*` 系列函数构建。例如：
```c
// 创建自定义服务
att_db_util_add_service_uuid16(0x1234);
att_db_util_add_characteristic_uuid16(0x5678, ATT_PROPERTY_READ | ATT_PROPERTY_NOTIFY);
att_db_util_add_characteristic_value_uuid16(0x5678, 0, NULL, 0);
```

##### 2.1.3 工作流程

**Server 侧**：
1. 使用 `att_server_init()` 初始化服务器，传入数据库和回调。
2. 当客户端读取/写入特性值时，回调函数被触发，应用层执行相应处理。
3. 主动通知客户端：调用 `att_server_notify()` 发送通知。

**Client 侧**：
1. 使用 `gatt_client_init()` 初始化客户端。
2. 发现服务：调用 `gatt_client_discover_primary_services()`。
3. 发现特性：调用 `gatt_client_discover_characteristics_for_service()`。
4. 读写操作：调用 `gatt_client_read_value_of_characteristic()`、`gatt_client_write_value_of_characteristic()` 等。
5. 订阅通知：启用 CCCD。

##### 2.1.4 源码实现

- `src/ble/gatt_client.c`：GATT Client 的实现，包含服务发现、特征操作等。
- `src/ble/att_server.c`：ATT 服务端，处理请求并调用 GATT 回调。
- `src/ble/gatt-service/` 目录下预置了 BAS、DIS、HIDS 等标准服务的实现。

#### 2.2 SPP（串口配置文件）

SPP 是经典蓝牙中最常用的 Profile，用于实现两个设备之间的虚拟串口通信，常用于蓝牙转串口模块。

##### 2.2.1 依赖协议

SPP 基于 RFCOMM 协议，并通过 SDP 注册服务，以便对端发现。

##### 2.2.2 角色与流程

SPP 定义了两个角色：
- **SPP Server**：监听来自客户端的连接请求。
- **SPP Client**：主动发起连接。

连接建立流程：
1. Server 注册 SPP 服务（指定 RFCOMM 通道号，或自动分配）。
2. Client 通过 SDP 查询 Server 的 RFCOMM 通道号。
3. Client 使用该通道号发起 RFCOMM 连接。
4. 连接成功后，双方即可通过 RFCOMM 通道收发数据。

##### 2.2.3 API 使用示例

```c
// 注册 SPP 服务（Server 端）
spp_service_t spp;
spp.max_mtu = 40;
spp.packet_handler = &spp_packet_handler;
spp_add_service(&spp);

// Client 端连接
spp_connect(&address, channel, &spp_client);

// 数据发送
spp_send_data(channel_id, data, len);
```

##### 2.2.4 源码实现

- `src/spp_server.c` 和 `src/spp_client.c` 提供了高层封装，内部操作 RFCOMM 和 SDP。
- 通过回调 `SPP_EVENT_DATA_RECEIVED` 通知应用层接收数据。

#### 2.3 A2DP（高级音频分发配置文件）

A2DP 用于传输高质量立体声音频流（如蓝牙耳机、音箱）。

##### 2.3.1 依赖协议

A2DP 使用 **AVDTP（Audio/Video Distribution Transport Protocol）** 协议建立音频流传输通道。AVDTP 运行在 L2CAP 之上。

##### 2.3.2 角色

- **Source**：音频源（如手机）。
- **Sink**：音频接收端（如耳机）。

##### 2.3.3 流程概览

1. Sink 注册 A2DP Sink 服务（通过 SDP）。
2. Source 发现服务并建立 AVDTP 信令通道。
3. 双方协商音频编码（如 SBC、AAC）和参数。
4. 建立 AVDTP 数据通道，开始传输音频数据。
5. 音频数据以 RTP 包形式传输。

##### 2.3.4 源码实现

BTStack 提供 `a2dp_source` 和 `a2dp_sink` 模块，并包含 SBC 编解码器。开发者需实现音频数据回调，将 PCM 数据送入 A2DP 发送队列。

#### 2.4 HFP（免提配置文件）

HFP 实现车载免提通话功能，支持电话接听、挂断、音量调节等。

##### 2.4.1 依赖协议

基于 RFCOMM，并使用 AT 命令集进行控制信令交换。

##### 2.4.2 角色

- **HF（Hands-Free）**：免提设备（如汽车）。
- **AG（Audio Gateway）**：音频网关（如手机）。

##### 2.4.3 关键功能

- 建立 RFCOMM 通道，发送 AT 命令。
- 支持 SCO 链路建立用于语音传输。
- 处理来电、拨号、音量控制等。

##### 2.4.4 源码实现

`src/hfp.c` 和 `src/hfp_hf.c` 实现 HF 设备端的逻辑。应用层通过回调接收事件（如来电指示），并调用 API 发送 AT 命令。

#### 2.5 HID（人机接口配置文件）

HID 支持蓝牙键盘、鼠标、游戏手柄等设备。

##### 2.5.1 经典蓝牙 HID

使用 L2CAP 建立 HID 控制通道和中断通道。HID 报告通过中断通道传输。

##### 2.5.2 BLE HID（HIDS）

基于 GATT，通过 HID Service 和 Report Characteristic 传输数据。

##### 2.5.3 源码实现

- 经典 HID：`src/hid_device.c`、`src/hid_host.c`。
- BLE HIDS：`src/ble/gatt-service/hids_service.c`。

---

### 三、配置文件层的管理机制

#### 3.1 服务注册与发现

- **经典蓝牙**：Profile 在启动时通过 `sdp_create_record()` 构建服务记录，并调用 `sdp_register_record()` 注册到 SDP 服务器。客户端通过 SDP 查询获取服务参数（如 RFCOMM 通道号）。
- **BLE**：Profile 通过 GATT 服务器构建属性数据库，服务 UUID 会通过广播或扫描响应暴露，客户端通过发现服务流程获取服务内容。

#### 3.2 连接建立与回调

大多数 Profile 都遵循类似的连接模式：
1. **服务端**：调用 `xxx_listen()` 或 `xxx_register()` 启动监听，等待客户端连接。
2. **客户端**：调用 `xxx_connect()` 发起连接，并指定回调函数。
3. **连接事件**：无论成功或失败，均通过回调通知应用层（如 `XXX_EVENT_CHANNEL_OPENED`、`XXX_EVENT_CHANNEL_CLOSED`）。
4. **数据收发**：数据到达时，通过 `XXX_EVENT_DATA_RECEIVED` 或类似事件上报。

#### 3.3 配置与资源管理

- 每个 Profile 的配置（如 MTU、超时、缓冲区大小）可通过 API 参数或编译时宏（如 `MAX_SPP_MTU`）调整。
- 内存管理：Profile 使用静态分配，通过 `btstack_config.h` 中的宏控制最大实例数（如 `MAX_NUM_SPP_CHANNELS`）。

---

### 四、Pico 2 W SDK 中的 Profile 集成

在 Pico SDK 中，Profile 的支持通过链接对应的库启用：

- **BLE GATT/GAP**：链接 `pico_btstack_ble`。
- **Classic SPP/A2DP**：链接 `pico_btstack_classic`。

示例 `CMakeLists.txt` 片段：
```cmake
target_link_libraries(my_app
    pico_stdlib
    pico_btstack_cyw43
    pico_btstack_ble
    pico_btstack_classic
)
```

SDK 会自动定义 `ENABLE_BLE` / `ENABLE_CLASSIC` 宏，并包含相应头文件。开发者可直接使用 Profile API，无需关心底层移植细节。

---

### 五、自定义 Profile 的开发方法

#### 5.1 基于 GATT 的自定义服务（BLE）

1. 定义服务 UUID、特性 UUID 和属性权限。
2. 使用 `att_db_util_*` 函数构建数据库。
3. 在 `packet_handler` 中处理 ATT 读写请求，并实现业务逻辑。
4. 使用 `att_server_notify()` 主动推送数据。

示例代码片段：
```c
// 自定义服务数据库
void custom_service_setup(void) {
    att_db_util_add_service_uuid16(0xABCD);
    att_db_util_add_characteristic_uuid16(0x1234, ATT_PROPERTY_READ | ATT_PROPERTY_NOTIFY);
    att_db_util_add_characteristic_value_uuid16(0x1234, 0, NULL, 0);
    att_server_init(att_db_util_get_address(), &custom_service_callback, NULL);
}

// 回调处理
static int custom_service_callback(hci_con_handle_t con_handle, att_operation_t op, uint16_t att_handle, uint16_t offset, uint8_t *buffer, uint16_t buffer_size) {
    if (op == ATT_OP_READ) {
        // 填充数据到 buffer
        return ATT_ERROR_SUCCESS;
    } else if (op == ATT_OP_WRITE_REQUEST) {
        // 处理写请求
        // 可能触发通知
        att_server_notify(con_handle, att_handle, data, len);
        return 0;
    }
    return ATT_ERROR_REQUEST_NOT_SUPPORTED;
}
```

#### 5.2 基于 RFCOMM 的自定义 Profile（经典蓝牙）

1. 定义 RFCOMM 服务 ID。
2. 注册 SDP 记录（可选，用于服务发现）。
3. 使用 `rfcomm_register_service()` 或 `spp_add_service()` 监听连接。
4. 在回调中处理连接和数据。

---

### 六、总结

BTStack 的配置文件层具有以下特点：

- **标准化**：实现了蓝牙规范中定义的多个常用 Profile，确保设备互操作性。
- **层次清晰**：每个 Profile 独立模块，依赖协议层提供的服务，并通过回调与应用层交互。
- **高度可配置**：支持通过编译时宏和运行时参数调整资源占用和行为。
- **易于扩展**：开发者可以基于现有协议（ATT、RFCOMM）实现自定义 Profile，快速构建特定应用。



### 例子分析



BTStack 的 Demo 示例是一个精心设计的“学习工具箱”，它通过大量具体的、可运行的代码，将之前讨论的协议层和配置文件层的理论知识，转化为实际的应用。

这些示例主要分为两部分：一部分是 BTStack 官方提供的通用示例，另一部分是针对 Raspberry Pi Pico W / 2W 硬件平台优化的特定示例。

---

#### 🧭 示例全景：从“Hello World”到复杂应用

BTStack 官方文档列出了丰富的示例，覆盖了从基础到高级的各种场景。

| 类别                  | 示例名称                        | 功能描述                                                     |
| :-------------------- | :------------------------------ | :----------------------------------------------------------- |
| **基础框架**          | `led_counter`                   | 最基本的“Hello World”，演示如何在不依赖蓝牙的情况下，使用 BTStack 的**定时器**和**运行循环**机制。 |
| **经典蓝牙 (BR/EDR)** | `gap_inquiry`                   | 演示如何执行**设备查询**，扫描周围的经典蓝牙设备。           |
|                       | `spp_counter`                   | **串口配置文件 (SPP)** 的经典示例，演示了基于 RFCOMM 的**双向数据通信**。 |
|                       | `a2dp_source_demo`              | **高级音频分发配置文件 (A2DP)**，演示如何作为**音频源**（如手机）发送音乐流。 |
|                       | `hid_host_demo`                 | **人机接口设备 (HID)** 主机示例，演示如何连接和控制蓝牙键盘、鼠标等。 |
| **低功耗蓝牙 (BLE)**  | `gap_le_advertisements`         | 演示如何**扫描**和**广播** BLE 广告包。                      |
|                       | `gatt_counter`                  | **GATT 服务器**示例，实现一个简单的“心跳计数器”，展示如何通过 GATT 特性暴露数据。 |
|                       | `gatt_browser`                  | **GATT 客户端**示例，演示如何连接设备并**发现**其所有的服务和特性。 |
|                       | `sm_pairing_peripheral/central` | 专注于**安全管理 (SM)**，演示了 BLE 配对和绑定的不同方法。   |
| **高级与特定**        | `ancs_client_demo`              | 演示了**Apple 通知中心服务 (ANCS)** 客户端，可接收 iPhone 的通知。 |
|                       | `le_data_channel_server/client` | 演示如何通过 L2CAP 的**面向连接通道**直接发送数据。          |

---

#### 🎯 重点示例分析：以 `gatt_counter` 和 `hid_host_demo` 为例

##### 1. `gatt_counter`：理解 GATT 服务器的运作

这个经典示例是理解 BLE 如何工作的绝佳起点。它的核心逻辑如下：
*   **定时触发**：程序会设置一个 BTStack 定时器，每隔一定时间（如1秒）触发一次。
*   **更新数据**：定时器回调函数会将一个内部计数器（`counter`）的值加1。
*   **通知客户端**：如果已连接的 GATT 客户端（如手机 App）订阅了该“通知”，服务器会通过 `att_server_notify()` 函数主动将新的计数值发送出去。
*   **回调处理**：`packet_handler` 回调函数是核心，它负责处理 ATT 事件（如客户端读/写请求）和系统事件（如“可以发送通知”的信号），确保数据按需流动。

这个简单的流程清晰地展示了 **GATT Server、ATT 协议、定时器与事件回调** 是如何协同工作的。

##### 2. `hid_host_demo`：理解设备发现与连接策略

这个示例展示了如何实现一个 BLE 或经典蓝牙的 HID 主机（如接收器），其中包含了一个重要的设计考量：
*   **可发现性**：示例默认**不开启**主机的可发现性（即其他设备扫描不到它）。
*   **主动启用**：开发者需要调用 `gap_discoverable_control(1)` 来显式开启。
*   **设计意图**：这种设计更贴近实际产品，因为现代设备出于隐私考虑，通常默认不可见。这启示我们在开发产品时，应默认采用更保护隐私的配置。

---

#### 🍓 在 Pico 2W 上：硬件相关的示例

针对 Pico 系列，`pico-examples` 代码库提供了硬件相关的示例。

*   **BLE GATT 服务器与客户端**：`pico_w/bt/standalone/server` 和 `client` 是一个完整的**端到端示例**。
    *   **Server**：作为外设，通过板载 **ADC** 读取**内部温度传感器**，并通过一个 GATT 特性暴露温度值。
    *   **Client**：作为中心设备，扫描、连接 Server，并订阅其温度通知，最后通过串口打印出来。

*   **Wi-Fi 与蓝牙共存**：`gatt_counter_with_wifi` 和 `spp_streamer_with_wifi` 等示例，展示了如何在同一块 Pico W/2W 上**同时运行 BLE/经典蓝牙和 Wi-Fi**，是复杂 IoT 项目的重要参考。

*   **经典蓝牙音频 (A2DP)**：`PicoW_A2DP` 项目是一个很好的社区实例。它将官方 `a2dp_sink` 示例独立出来，演示了如何接收手机音乐并通过 **I2S 接口**输出到外部音频 DAC。

---

#### 🏗️ 示例的通用骨架

几乎所有 BTStack 示例都遵循一个通用模式，理解这个骨架是快速上手的关键。

1.  **初始化硬件与协议栈**：在 `main()` 函数中，初始化 stdio、CYW43 驱动（对于 Pico W/2W），然后调用用户入口 `btstack_main()`。
2.  **注册回调与配置**：在 `btstack_main()` 中，设置 `packet_handler` 回调函数，并初始化所需的协议（如 L2CAP、SM、GATT）和配置文件（如 SPP、A2DP）。
3.  **启动协议栈**：调用 `hci_power_control(HCI_POWER_ON)` 开启蓝牙电源，让整个协议栈运转起来。
4.  **事件驱动**：之后，所有操作都由事件驱动。`packet_handler` 函数会不断接收并处理各种蓝牙事件（如连接、断开、数据到达），并在其中实现应用逻辑。

#### 💎 总结与建议

BTStack 的示例系统是一个层次分明、内容丰富的宝贵资源。

*   **对于初学者**，建议从 `led_counter`或 `spp_counter`等简单示例开始，理解其基本的事件驱动模型。
*   **对于 BLE 开发者**，`gatt_counter` 和 `standalone/server` + `client`是理解 GATT 通信的必经之路。
*   **对于经典蓝牙开发者**，`spp_counter`和 `a2dp_source/sink` 示例是很好的参考。
*   **对于 Pico 2W 用户**，强烈建议直接研究 `pico-examples/pico_w/bt/` 目录下的官方示例，它们是构建项目最可靠的起点。

### zephyr蓝牙协议栈

#### zephyr工程编译

1. 安装venv模块

2. 创建venv

```shell
python3 -m venv ~/zephyrproject/.venv
```

3. 激活环境

```shell
source ~/zephyrproject/.venv/bin/activate
```

4. 安装west

```shell
pip install west
```

5. 下载代码

```shell
west init ~/zephyrproject
cd ~/zephyrproject
west update
```

6. 配置Zephyr CMake package

```shell
west zephyr-export
```

7. 安装额外的python依赖

```shell
pip install -r ~/zephyrproject/zephyr/scripts/requirements.txt
```

8. 安装SDK

下载地址: https://github.com/zephyrproject-rtos/sdk-ng.git

```shell
wget https://github.com/zephyrproject-rtos/sdk-ng/releases/download/v0.16.8/zephyr-sdk-0.16.8_linux-x86_64.tar.xz
wget -O - https://github.com/zephyrproject-rtos/sdk-ng/releases/download/v0.16.8/sha256.sum | shasum --check --ignore-missing
$ 解压sdk
cd zephyr-sdk-0.16.8
./setup.sh

$ 设置udev规则
sudo cp ~/zephyr-sdk-0.16.8/sysroots/x86_64-pokysdk-linux/usr/share/openocd/contrib/60-openocd.rules /etc/udev/rules.d
sudo udevadm control --reload
```

9. 编译例子

```shell
cd ~/zephyrproject/zephyr
west build -p always -b <your-board-name> samples/basic/blinky
```

10. 烧写程序

```shell
west flash
```

当然,我们运行一下qemu即可

```shell
west build -b qemu_x86 samples/synchronization
west build -t run
```

### nrf52840编程

#### nrf52840编译

### esp32编程

### 1. BTStack 整体分层架构图

```mermaid
graph TD
    APP[应用层 Application]
    PROF[配置文件层 Profiles<br>GATT / SPP / A2DP / HID]
    PROTO[协议层 Protocols<br>L2CAP / RFCOMM / SDP / ATT / SM]
    HCI[HCI 层]
    TRANS[传输层 Transport<br>H4 / H5 / USB / SPI]
    CTRL[蓝牙控制器 Hardware<br>CYW43439 / CSR / ...]

    APP --> PROF
    PROF --> PROTO
    PROTO --> HCI
    HCI --> TRANS
    TRANS --> CTRL

    subgraph 主机 Host
        APP
        PROF
        PROTO
        HCI
        TRANS
    end
```

---

### 2. 协议层内部模块关系图

```mermaid
graph LR
    subgraph 经典蓝牙 Classic
        RFCOMM --> L2CAP
        SDP --> L2CAP
    end
    subgraph 低功耗蓝牙 BLE
        ATT --> L2CAP
        SM --> L2CAP
    end
    L2CAP --> HCI[HCI 层]
    RFCOMM --> SPP[SPP Profile]
    SDP --> SPP
    ATT --> GATT[GATT Profile]
```

---

### 3. `gatt_counter` 示例工作流程图

```mermaid
sequenceDiagram
    participant App as 应用层
    participant Timer as 心跳定时器
    participant GATT as GATT 服务器
    participant Client as 远端客户端

    App->>GATT: btstack_main() 初始化
    GATT->>GATT: 加载 .gatt 数据库
    GATT->>App: 注册 packet_handler
    App->>Timer: 设置 1s 周期定时器

    loop 每秒触发
        Timer->>App: heartbeat_handler()
        App->>App: counter++
        alt 通知已启用
            App->>GATT: att_server_notify(值)
            GATT->>Client: 发送通知包
        end
        Timer->>Timer: 重新添加上定时器
    end

    Client->>GATT: 连接请求
    GATT->>App: HCI_EVENT_LE_META (con_handle)
    Client->>GATT: 写入 CCCD 启用通知
    GATT->>App: GATT_EVENT_NOTIFICATION_ENABLED
    App->>App: le_notification_enabled = 1
```

---

### 4. L2CAP 通道建立流程图（经典蓝牙）

```mermaid
sequenceDiagram
    participant Upper as 上层协议 (RFCOMM)
    participant L2CAP_A as L2CAP (发起端)
    participant L2CAP_B as L2CAP (响应端)
    participant HCI as HCI 层

    Upper->>L2CAP_A: l2cap_create_channel(PSM, addr)
    L2CAP_A->>L2CAP_A: 分配本地 CID
    L2CAP_A->>HCI: 发送 L2CAP_CONNECTION_REQ
    HCI-->>L2CAP_B: 递送请求
    L2CAP_B->>L2CAP_B: 查找匹配的服务
    L2CAP_B->>HCI: 回复 L2CAP_CONNECTION_RSP (成功)
    HCI-->>L2CAP_A: 收到响应
    L2CAP_A->>L2CAP_A: 状态变为 OPEN
    L2CAP_A->>Upper: 回调通知（连接成功）
    L2CAP_B->>Upper: 回调通知（新连接到达）
    Note over L2CAP_A,L2CAP_B: 通道建立，可传输数据
```

---

### 5. BTStack 数据包处理流程（接收方向）

```mermaid
flowchart TD
    Start([蓝牙控制器收到数据]) --> HCI[HCI 传输层读取]
    HCI --> Type{数据包类型?}
    Type -->|HCI_EVENT| Event[事件处理器 hci_event_handler]
    Type -->|ACL 数据| ACL[ACL 处理器 l2cap_acl_handler]
    Type -->|SCO 数据| SCO[SCO 处理器]

    Event --> EventDist{事件类型}
    EventDist -->|连接完成| Con[更新连接状态]
    EventDist -->|命令完成| Cmd[命令完成处理]

    ACL --> L2CAP[L2CAP 解析 CID]
    L2CAP --> Find{查找通道}
    Find -->|固定通道| Fixed[固定通道处理器]
    Find -->|动态通道| Dyn[动态通道处理器]

    Fixed --> Upper1[上层回调 (如 ATT/SM)]
    Dyn --> Upper2[上层回调 (如 RFCOMM)]

    Upper1 --> App1[应用层 packet_handler]
    Upper2 --> App2[应用层 packet_handler]
```

这些图表已经很好地覆盖了 BTStack 的核心架构和关键流程。不过，结合我们之前的深度分析，还可以补充一些更细粒度的图，比如 **HCI 层状态机**、**L2CAP 通道状态机**以及**初始化流程**。下面是我补充的几张图，希望能让整体视图更完整。

---

### 6. HCI 层状态机

```mermaid
stateDiagram-v2
    [*] --> OFF: 上电/复位

    OFF --> INITIALIZING: hci_power_control(ON)
    INITIALIZING --> WORKING: 初始化完成（复位、读版本等）
    INITIALIZING --> OFF: 初始化失败

    WORKING --> HALTING: hci_power_control(OFF)
    WORKING --> INITIALIZING: 发生致命错误

    HALTING --> OFF: 关闭完成

    note right of INITIALIZING
        子状态：
        - HCI_INIT_SEND_RESET
        - HCI_INIT_W4_READ_LOCAL_VERSION
        - HCI_INIT_W4_READ_BUFFER_SIZE
        - HCI_INIT_W4_SET_EVENT_MASK
        - HCI_INIT_W4_READ_BD_ADDR
        - HCI_INIT_DONE
    end note

    note right of WORKING
        可处理：
        - 查询 (Inquiry)
        - 连接 (Connection)
        - 数据传输 (ACL/SCO)
        - 配对 (Pairing)
    end note
```

---

### 7. L2CAP 通道状态机

```mermaid
stateDiagram-v2
    [*] --> CLOSED

    CLOSED --> WAIT_CONNECT_RSP: 发起连接请求
    CLOSED --> WAIT_CONFIG_REQ: 收到连接请求（服务端）

    WAIT_CONNECT_RSP --> OPEN: 收到连接响应（成功）
    WAIT_CONNECT_RSP --> CLOSED: 收到连接响应（失败）/超时

    WAIT_CONFIG_REQ --> OPEN: 收到配置请求并完成交换
    WAIT_CONFIG_REQ --> CLOSED: 配置失败/拒绝

    OPEN --> WAIT_DISCONNECT: 主动关闭通道
    OPEN --> CLOSED: 收到远端断开请求
    WAIT_DISCONNECT --> CLOSED: 收到断开响应

    note right of OPEN
        可传输数据
        支持模式：
        - 基本模式 (Basic)
        - ERTM (增强重传)
        - 信用流控 (LE Credit-Based)
    end note
```

---

### 8. BTStack 初始化启动流程图

```mermaid
sequenceDiagram
    participant Main as main()
    participant BTStack as btstack_main()
    participant L2CAP as L2CAP
    participant SM as SM
    participant ATT as ATT/GATT
    participant HCI as HCI 层
    participant HW as 蓝牙控制器

    Main->>BTStack: 进入用户初始化
    BTStack->>L2CAP: l2cap_init()
    L2CAP-->>BTStack: 完成

    BTStack->>SM: sm_init()
    SM-->>BTStack: 完成

    BTStack->>ATT: att_server_init() / gatt_client_init()
    ATT-->>BTStack: 完成

    BTStack->>BTStack: 注册 packet_handler

    BTStack->>HCI: hci_power_control(HCI_POWER_ON)

    HCI->>HW: 传输层 open()
    HCI->>HW: HCI_Reset 命令
    HW-->>HCI: 命令完成事件
    HCI->>HW: HCI_Read_Local_Version_Information
    HW-->>HCI: 版本信息
    HCI->>HW: HCI_Read_Buffer_Size
    HW-->>HCI: 缓冲区大小
    HCI->>HW: HCI_Read_BD_ADDR
    HW-->>HCI: 设备地址

    HCI->>HCI: 状态切换为 WORKING
    HCI-->>BTStack: 回调通知 (HCI_EVENT_POWER_ON)
    BTStack-->>Main: 蓝牙已就绪
```

---

### 9. 完整数据流向全景图

```mermaid
flowchart LR
    subgraph 应用层
        APP[应用代码]
    end

    subgraph 配置文件层
        GATT[GATT]
        SPP[SPP]
        A2DP[A2DP]
        HID[HID]
    end

    subgraph 协议层
        ATT[ATT]
        SM[SM]
        RFCOMM[RFCOMM]
        SDP[SDP]
        L2CAP[L2CAP]
    end

    subgraph HCI与传输
        HCI[HCI]
        TRANS[传输层<br>H4/H5/USB/SPI]
    end

    subgraph 硬件
        CTRL[蓝牙控制器]
    end

    APP --> GATT & SPP & A2DP & HID

    GATT --> ATT
    SPP --> RFCOMM & SDP
    A2DP --> RFCOMM & SDP
    HID --> L2CAP

    ATT --> L2CAP
    SM --> L2CAP
    RFCOMM --> L2CAP
    SDP --> L2CAP

    L2CAP --> HCI
    HCI --> TRANS
    TRANS --> CTRL

    APP -.->|事件回调| APP
    CTRL -.->|事件/数据| HCI
```

---

### 10. 协议层与配置文件层对应关系表（可视化）

```mermaid
graph TD
    subgraph 配置文件层
        GATT_Prof[GATT]
        SPP_Prof[SPP]
        A2DP_Prof[A2DP]
        HID_Prof[HID]
        OBEX_Prof[OBEX]
    end

    subgraph 协议层
        ATT_Proto[ATT]
        SM_Proto[SM]
        RFCOMM_Proto[RFCOMM]
        SDP_Proto[SDP]
        L2CAP_Proto[L2CAP]
    end

    GATT_Prof --> ATT_Proto
    GATT_Prof --> SM_Proto
    SPP_Prof --> RFCOMM_Proto
    SPP_Prof --> SDP_Proto
    A2DP_Prof --> RFCOMM_Proto
    A2DP_Prof --> SDP_Proto
    HID_Prof --> L2CAP_Proto
    OBEX_Prof --> RFCOMM_Proto

    ATT_Proto --> L2CAP_Proto
    SM_Proto --> L2CAP_Proto
    RFCOMM_Proto --> L2CAP_Proto
    SDP_Proto --> L2CAP_Proto
```

---

以上补充的 5 张图，连同你原有图表，共同构成了一个完整的 BTStack 可视化分析体系：

| 图表                       | 视角         |
| -------------------------- | ------------ |
| 1. 整体分层架构            | 宏观         |
| 2. 协议层内部关系          | 协议间依赖   |
| 3. `gatt_counter` 工作流程 | 具体示例     |
| 4. L2CAP 通道建立          | 经典蓝牙流程 |
| 5. 数据包接收处理          | 数据流       |
| **6. HCI 状态机**          | 状态管理     |
| **7. L2CAP 状态机**        | 通道生命周期 |
| **8. 初始化流程**          | 启动时序     |
| **9. 全景数据流向**        | 完整数据路径 |
| **10. 协议/Profile 对应**  | 层次映射     |

你可以将这些图表汇总到文档中，形成一套完整的 BTStack 源码分析可视化资料。

---



### `pico_btstack_cyw43`底层通信库

#### btstack发送到cyw43

**hci_transport_cyw43_send_packet**这个函数会执行发送到cyw43蓝牙芯片中

```c
static int hci_transport_cyw43_send_packet(uint8_t packet_type, uint8_t *packet, int size) {
    // store packet type before actual data and increase size
    // This relies on HCI_OUTGOING_PRE_BUFFER_SIZE being set
    uint8_t *buffer = &packet[-CYW43_PACKET_HEADER_SIZE];
    uint32_t buffer_size = size + CYW43_PACKET_HEADER_SIZE;
    buffer[3] = packet_type;

    CYW43_THREAD_ENTER
    int err = cyw43_bluetooth_hci_write(buffer, buffer_size);

    if (err != 0) {
        CYW43_PRINTF("Failed to send cyw43 hci packet: %d\n", err);
        assert(false);
    } else {
        BT_DEBUG("bt sent %lu\n", buffer_size);
    }
    CYW43_THREAD_EXIT
    return err;
}
```

```c
static const hci_transport_t hci_transport_cyw43 = {
        /* const char * name; */                                        "CYW43",
        /* void   (*init) (const void *transport_config); */            &hci_transport_cyw43_init,
        /* int    (*open)(void); */                                     &hci_transport_cyw43_open,
        /* int    (*close)(void); */                                    &hci_transport_cyw43_close,
        /* void   (*register_packet_handler)(void (*handler)(...); */   &hci_transport_cyw43_register_packet_handler,
        /* int    (*can_send_packet_now)(uint8_t packet_type); */       NULL,
        /* int    (*send_packet)(...); */                               &hci_transport_cyw43_send_packet,
        /* int    (*set_baudrate)(uint32_t baudrate); */                NULL,
        /* void   (*reset_link)(void); */                               NULL,
        /* void   (*set_sco_config)(uint16_t voice_setting, int num_connections); */ NULL,
};

const hci_transport_t *hci_transport_cyw43_instance(void) {
    return &hci_transport_cyw43;
}
```

`HCI`初始化调用`hci_transport_cyw43_instance`,将结构体绑定到`hci_stack_t`

#### cyw43发送到btstack

接收函数使用中断进行实现

此函数由`cyw43`中断上下文进行调用

```c
// This is called from cyw43_poll_func.
void cyw43_bluetooth_hci_process(void) {
    if (hci_transport_ready) {
        btstack_run_loop_poll_data_sources_from_irq();
    }
}
```

### `HCI`解析

基础数据结构

```c
typedef struct {
    // transport component with configuration
    const hci_transport_t * hci_transport;
    const void            * config;

    // chipset driver
    const btstack_chipset_t * chipset;

    // chipset driver requires pre-init
    bool chipset_pre_init;

    // use AIROC Download mode (same as ENABLE_AIROC_DOWNLOAD_MODE)
    bool init_airoc_download_mode;

    // hardware power controller
    const btstack_control_t * control;

#ifdef ENABLE_CLASSIC
    /* link key db */
    const btstack_link_key_db_t * link_key_db;
#endif

    // list of existing baseband connections
    btstack_linked_list_t     connections;

    /* callback to L2CAP layer */
    btstack_packet_handler_t acl_packet_handler;

    /* callback for SCO data */
    btstack_packet_handler_t sco_packet_handler;

    /* callbacks for events */
    btstack_linked_list_t event_handlers;

#ifdef ENABLE_CLASSIC
    /* callback for reject classic connection */
    int (*gap_classic_accept_callback)(bd_addr_t addr, hci_link_type_t link_type);
#endif

    // hardware error callback
    void (*hardware_error_callback)(uint8_t error);

#ifdef ENABLE_LE_ISOCHRONOUS_STREAMS
    /* callback for ISO data */
    btstack_packet_handler_t iso_packet_handler;

    /* fragmentation for ISO data */
    uint16_t  iso_fragmentation_pos;
    uint16_t  iso_fragmentation_total_size;
    bool      iso_fragmentation_tx_active;

    uint8_t   iso_packets_to_queue;
    // group id and type of active operation
    hci_iso_type_t iso_active_operation_type;
    uint8_t iso_active_operation_group_id;

    // list of iso streams
    btstack_linked_list_t iso_streams;

    // list of BIGs and BIG Syncs
    btstack_linked_list_t le_audio_bigs;
    btstack_linked_list_t le_audio_big_syncs;

    // list of CIGs
    btstack_linked_list_t le_audio_cigs;
#endif

    // basic configuration
    const char *       local_name;
    const uint8_t *    eir_data;
    uint32_t           class_of_device;
    bd_addr_t          local_bd_addr;
    uint16_t           default_link_policy_settings;
    uint8_t            allow_role_switch;
    uint8_t            ssp_enable;
    uint8_t            ssp_io_capability;
    uint8_t            ssp_authentication_requirement;
    uint8_t            ssp_auto_accept;
    bool               secure_connections_enable;
    bool               secure_connections_active;
    inquiry_mode_t     inquiry_mode;

#ifdef ENABLE_CLASSIC
    /* GAP tasks, see GAP_TASK_* */
    uint16_t           gap_tasks_classic;

    /* write page scan activity */
    uint16_t           new_page_scan_interval;
    uint16_t           new_page_scan_window;

    /* write page scan type */
    uint8_t            new_page_scan_type;

    /* write page timeout */
    uint16_t           page_timeout;

    // Errata-11838 mandates 7 bytes for GAP Security Level 1-3, we use 16 as default
    uint8_t            gap_required_encyrption_key_size;

    uint16_t           link_supervision_timeout;
    uint16_t           automatic_flush_timeout;

    gap_security_level_t gap_security_level;
    gap_security_level_t gap_minimal_service_security_level;
    gap_security_mode_t  gap_security_mode;

    uint32_t            inquiry_lap;      // GAP_IAC_GENERAL_INQUIRY or GAP_IAC_LIMITED_INQUIRY
    uint16_t            inquiry_scan_interval;
    uint16_t            inquiry_scan_window;
    int8_t              inquiry_tx_power_level;

    bool                gap_secure_connections_only_mode;
#endif

    // single buffer for HCI packet assembly + additional prebuffer for H4 drivers
    uint8_t   * hci_packet_buffer;
    uint8_t   hci_packet_buffer_data[HCI_OUTGOING_PRE_BUFFER_SIZE + HCI_OUTGOING_PACKET_BUFFER_SIZE];
    bool      hci_packet_buffer_reserved;
    uint16_t  acl_fragmentation_pos;
    uint16_t  acl_fragmentation_total_size;
    uint8_t   acl_fragmentation_tx_active;

    /* host to controller flow control */
    uint8_t  num_cmd_packets;
    uint8_t  acl_packets_total_num;
    uint16_t acl_data_packet_length;
    uint8_t  sco_packets_total_num;
    uint8_t  sco_data_packet_length;
    uint8_t  synchronous_flow_control_enabled;
    uint8_t  le_acl_packets_total_num;
    uint16_t le_data_packets_length;
    uint8_t  le_iso_packets_total_num;
    uint16_t le_iso_packets_length;
    uint8_t  sco_waiting_for_can_send_now;
    bool     sco_can_send_now;

#ifdef ENABLE_HCI_ACL_PACKET_RESERVATION
    uint8_t  acl_packets_reserved;
#endif

    /* local supported features */
    uint8_t local_supported_features[8];

    /* local supported commands summary - complete info is 64 bytes */
    uint32_t local_supported_commands;

    /* bluetooth device information from hci read local version information */
    // uint16_t hci_version;
    // uint16_t hci_revision;
    // uint16_t lmp_version;
    uint16_t manufacturer;
    // uint16_t lmp_subversion;

    // usable ACL packet types given HCI_ACL_BUFFER_SIZE and local supported features
    uint16_t usable_packet_types_acl;

    // enabled ACL packet types
    uint16_t enabled_packet_types_acl;

    // usable SCO packet types given local supported features
    uint16_t usable_packet_types_sco;

    /* hci state machine */
    HCI_STATE      state;
    hci_substate_t substate;
    btstack_timer_source_t timeout;
    btstack_chipset_result_t chipset_result;

    uint16_t  last_cmd_opcode;

    uint8_t   cmds_ready;

    /* buffer for scan enable cmd - 0xff no change */
    uint8_t   new_scan_enable_value;

    uint8_t   discoverable;
    uint8_t   connectable;
    uint8_t   bondable;

    uint8_t   inquiry_state;    // see hci.c for state defines
    uint16_t  inquiry_max_period_length;
    uint16_t  inquiry_min_period_length;

    bd_addr_t remote_name_addr;
    uint16_t  remote_name_clock_offset;
    uint8_t   remote_name_page_scan_repetition_mode;
    uint8_t   remote_name_state;    // see hci.c for state defines

    bd_addr_t gap_pairing_addr;
    uint8_t   gap_pairing_state;    // see hci.c for state defines
    uint8_t   gap_pairing_pin_len;
    union {
        const uint8_t * gap_pairing_pin;
        uint32_t     gap_pairing_passkey;
    } gap_pairing_input;

    uint16_t  sco_voice_setting;

    uint8_t   loopback_mode;

    // buffer for single connection decline
    uint8_t   decline_reason;
    bd_addr_t decline_addr;

#ifdef ENABLE_HCI_CONTROLLER_TO_HOST_FLOW_CONTROL
    uint8_t   host_completed_packets;
#endif

#ifdef ENABLE_BLE
    uint8_t   le_own_addr_type;
    bd_addr_t le_random_address;
    uint8_t   le_random_address_set;

    // LE Whitelist Management
    uint8_t               le_whitelist_capacity;
    btstack_linked_list_t le_whitelist;

    // Connection parameters
    uint16_t le_connection_scan_interval;
    uint16_t le_connection_scan_window;
    uint16_t le_connection_interval_min;
    uint16_t le_connection_interval_max;
    uint16_t le_connection_latency;
    uint16_t le_supervision_timeout;
    uint16_t le_minimum_ce_length;
    uint16_t le_maximum_ce_length;

    // GAP Privacy
    btstack_linked_list_t gap_privacy_clients;

    // track active LE LMP commands
    hci_con_handle_t le_active_command_con_handle;

#ifdef ENABLE_HCI_COMMAND_STATUS_DISCARDED_FOR_FAILED_CONNECTIONS_WORKAROUND
    hci_con_handle_t hci_command_con_handle;
#endif
#endif

#ifdef ENABLE_LE_CENTRAL
    bool   le_scanning_enabled;
    bool   le_scanning_active;

    le_connecting_state_t le_connecting_state;
    le_connecting_state_t le_connecting_request;

    bool     le_scanning_param_update;
    uint8_t  le_scan_filter_duplicates;
    uint8_t  le_scan_type;
    uint8_t  le_scan_filter_policy;
    uint8_t  le_scan_phys;
    uint16_t le_scan_interval;
    uint16_t le_scan_window;

    uint8_t  le_connection_own_addr_type;
    uint8_t  le_connection_phys;
    bd_addr_t le_connection_own_address;

#ifdef ENABLE_LE_EXTENDED_ADVERTISING
    btstack_linked_list_t le_periodic_advertiser_list;
    uint16_t        le_periodic_terminate_sync_handle;

    // Periodic Advertising Sync parameters
    uint8_t         le_periodic_sync_options;
    uint8_t         le_periodic_sync_advertising_sid;
    bd_addr_type_t  le_periodic_sync_advertiser_address_type;
    bd_addr_t       le_periodic_sync_advertiser_address;
    uint16_t        le_periodic_sync_skip;
    uint16_t        le_periodic_sync_timeout;
    uint8_t         le_periodic_sync_cte_type;
    le_connecting_state_t le_periodic_sync_state;
    le_connecting_state_t le_periodic_sync_request;

    // Periodic Advertising Sync Transfer (PAST)
    bool     le_past_set_default_params;
    uint8_t  le_past_mode;
    uint16_t le_past_skip;
    uint16_t le_past_sync_timeout;
    uint8_t  le_past_cte_type;
#endif
#endif

    le_connection_parameter_range_t le_connection_parameter_range;

    // TODO: move LE_ADVERTISEMENT_TASKS_SET_ADDRESS flag which is used for both roles into
    //       some generic gap_le variable. See also: LE_ADVERTISEMENT_TASKS_PRIVACY_NOTIFY and
    //       LE_ADVERTISEMENT_STATE_PRIVACY_PENDING
    uint16_t  le_advertisements_todo;
    uint8_t   le_advertisements_state;

#ifdef ENABLE_LE_PERIPHERAL
    uint8_t  * le_advertisements_data;
    uint8_t    le_advertisements_data_len;

    uint8_t  * le_scan_response_data;
    uint8_t    le_scan_response_data_len;

    uint16_t le_advertisements_interval_min;
    uint16_t le_advertisements_interval_max;
    uint8_t  le_advertisements_type;
    uint8_t  le_advertisements_direct_address_type;
    uint8_t  le_advertisements_channel_map;
    uint8_t  le_advertisements_filter_policy;
    bd_addr_t le_advertisements_direct_address;
    uint8_t   le_advertisements_own_addr_type;
    bd_addr_t le_advertisements_own_address;

    bool     le_advertisements_enabled_for_current_roles;
    uint8_t le_max_number_peripheral_connections;

#ifdef ENABLE_LE_EXTENDED_ADVERTISING
    btstack_linked_list_t le_advertising_sets;
    uint16_t le_maximum_advertising_data_length;
    uint8_t  le_advertising_set_in_current_command;
    uint16_t le_resolvable_private_address_update_s;
#endif
#endif

#ifdef ENABLE_LE_DATA_LENGTH_EXTENSION
    bool     le_set_data_length_max;

    // LE Data Length
    uint16_t le_supported_max_tx_octets;
    uint16_t le_supported_max_tx_time;
#endif

    // custom BD ADDR
    bd_addr_t custom_bd_addr;
    uint8_t   custom_bd_addr_set;

#ifdef ENABLE_CLASSIC
    uint8_t master_slave_policy;
#endif

    // address and address_type of active create connection command (ACL, SCO, LE)
    bd_addr_t      outgoing_addr;
    bd_addr_type_t outgoing_addr_type;

    // LE Resolving List
#ifdef ENABLE_LE_PRIVACY_ADDRESS_RESOLUTION
    le_privacy_mode_t         le_privacy_mode;
    le_resolving_list_state_t le_resolving_list_state;
    uint16_t                  le_resolving_list_size;
    uint8_t                   le_resolving_list_add_entries[(MAX_NUM_RESOLVING_LIST_ENTRIES + 7) / 8];
    uint8_t                   le_resolving_list_set_privacy_mode[(MAX_NUM_RESOLVING_LIST_ENTRIES + 7) / 8];
	uint8_t                   le_resolving_list_remove_entries[(MAX_NUM_RESOLVING_LIST_ENTRIES + 7) / 8];
#endif

#ifdef ENABLE_CLASSIC_PAIRING_OOB
	bool                      classic_read_local_oob_data;
	hci_con_handle_t          classic_oob_con_handle;
#endif

#ifdef HAVE_SCO_TRANSPORT
	const btstack_sco_transport_t * sco_transport;
#endif
} hci_stack_t;

```

好的，我来对 `hci_stack_t` 这个核心结构体进行分组解析。它是 BTStack 中 HCI 层的“总控中心”，几乎囊括了所有运行时状态、配置和资源管理。理解它的每个成员，就掌握了 HCI 层的工作机制。

---

#### 🧱 一、硬件抽象与传输层

| 成员                       | 作用                                                         |
| -------------------------- | ------------------------------------------------------------ |
| `hci_transport`            | 指向传输层接口（如 H4 UART、USB、SPI 等）的函数表，负责实际的数据收发。 |
| `config`                   | 传输层特定的配置参数（如波特率、流控设置），由具体传输实现定义。 |
| `chipset`                  | 芯片专属驱动接口，用于处理非标准 HCI 命令或特定芯片的初始化序列（如 CSR、Broadcom 等）。 |
| `chipset_pre_init`         | 标志是否需要执行芯片的预初始化（如固件下载）。               |
| `init_airoc_download_mode` | 是否启用 AIROC（Infineon/Cypress 芯片）的下载模式，用于烧录固件。 |
| `control`                  | 硬件电源控制接口（如开启/关闭蓝牙、重置芯片），独立于 HCI 传输层。 |
| `sco_transport`（可选）    | SCO（同步连接）音频数据的专用传输接口，用于语音等实时数据。  |

---

#### 🔗 二、连接管理与回调

| 成员                                      | 作用                                                         |
| ----------------------------------------- | ------------------------------------------------------------ |
| `connections`                             | 链表头，存储所有活跃的基带连接（ACL、SCO 等）的信息（`hci_connection_t`）。 |
| `acl_packet_handler`                      | 回调函数指针，由 L2CAP 层注册，用于接收 ACL 数据包。         |
| `sco_packet_handler`                      | 回调函数指针，由上层（如音频应用）注册，接收 SCO 数据。      |
| `event_handlers`                          | 事件处理器链表，允许多个模块监听 HCI 事件（如连接完成、断开）。 |
| `gap_classic_accept_callback`（经典蓝牙） | 回调函数，用于决定是否接受传入的经典蓝牙连接请求。           |
| `hardware_error_callback`                 | 硬件错误时的回调（如控制器崩溃）。                           |

---

#### ⚙️ 三、核心配置与运行参数

| 成员                                    | 作用                                                |
| --------------------------------------- | --------------------------------------------------- |
| `local_name`                            | 设备名称（用于 EIR/查询响应）。                     |
| `eir_data`                              | 扩展查询响应（EIR）数据，包含设备服务 UUID 等信息。 |
| `class_of_device`                       | 设备类别（Class of Device），用于经典蓝牙设备发现。 |
| `local_bd_addr`                         | 本机蓝牙设备地址（BD_ADDR）。                       |
| `custom_bd_addr` / `custom_bd_addr_set` | 允许覆盖默认地址（如使用自定义 OUI）。              |
| `default_link_policy_settings`          | 默认链路策略（如角色切换、嗅探模式）。              |
| `allow_role_switch`                     | 是否允许在连接建立时切换主从角色。                  |
| `ssp_enable`                            | 是否启用安全简单配对（SSP）。                       |
| `ssp_io_capability`                     | SSP 的 IO 能力（如显示、键盘）。                    |
| `ssp_authentication_requirement`        | SSP 认证要求（如是否需要 MITM 保护）。              |
| `secure_connections_enable` / `active`  | 是否启用/激活安全连接（蓝牙 4.2+）。                |
| `inquiry_mode`                          | 查询模式（标准或带 RSSI）。                         |
| `link_key_db`（经典蓝牙）               | 链接密钥数据库接口，用于存储配对密钥。              |

---

#### 📦 四、数据包缓冲区与流控

| 成员                                                  | 作用                                              |
| ----------------------------------------------------- | ------------------------------------------------- |
| `hci_packet_buffer` / `hci_packet_buffer_data`        | 用于组装 HCI 数据包的静态缓冲区（含预处理空间）。 |
| `acl_fragmentation_pos/total_size/tx_active`          | ACL 数据分片发送的状态控制（用于大包拆分）。      |
| `num_cmd_packets`                                     | 控制器允许发送的 HCI 命令包数量（流控）。         |
| `acl_packets_total_num` / `acl_data_packet_length`    | 控制器支持的 ACL 包总数和最大包长度。             |
| `sco_packets_total_num` / `sco_data_packet_length`    | SCO 包相关流控参数。                              |
| `le_acl_packets_total_num` / `le_data_packets_length` | LE ACL 包的流控参数（与经典分开）。               |
| `synchronous_flow_control_enabled`                    | 是否启用了同步（SCO）流控。                       |
| `acl_packets_reserved`（可选）                        | 预留的 ACL 包数，用于高优先级消息。               |

---

#### 🧠 五、状态机与任务管理

| 成员                                                 | 作用                                                         |
| ---------------------------------------------------- | ------------------------------------------------------------ |
| `state`                                              | HCI 主状态（`HCI_STATE_OFF`、`INITIALIZING`、`WORKING` 等）。 |
| `substate`                                           | 子状态，用于初始化过程中的细粒度步骤。                       |
| `timeout`                                            | 定时器源，用于各种超时处理（如查询超时）。                   |
| `chipset_result`                                     | 芯片初始化结果，用于异步操作。                               |
| `last_cmd_opcode`                                    | 最后发送的命令操作码，用于匹配命令完成事件。                 |
| `discoverable` / `connectable` / `bondable`          | 设备发现性、可连接性和可绑定性标志。                         |
| `inquiry_state` / `remote_name_state`                | 查询和远程名称请求的内部状态。                               |
| `gap_pairing_state`                                  | 配对流程状态。                                               |
| `le_advertisements_state` / `le_advertisements_todo` | LE 广播相关任务状态。                                        |

---

#### 📡 六、经典蓝牙（BR/EDR）专用

| 成员                                       | 作用                                    |
| ------------------------------------------ | --------------------------------------- |
| `gap_tasks_classic`                        | 经典蓝牙 GAP 任务标志（如查询、寻呼）。 |
| `new_page_scan_interval/window/type`       | 寻呼扫描参数（动态修改）。              |
| `page_timeout`                             | 寻呼超时时间。                          |
| `gap_required_encryption_key_size`         | 最小加密密钥长度要求（安全等级）。      |
| `gap_security_level` / `gap_security_mode` | 安全等级和模式。                        |
| `inquiry_lap`                              | 查询访问码（通用/受限查询）。           |
| `inquiry_scan_interval/window`             | 查询扫描参数。                          |
| `inquiry_tx_power_level`                   | 查询响应发射功率。                      |
| `gap_secure_connections_only_mode`         | 是否强制仅使用安全连接。                |
| `master_slave_policy`                      | 主从角色偏好。                          |

---

#### 🔵 七、低功耗蓝牙（BLE）专用

| 成员                                               | 作用                                        |
| -------------------------------------------------- | ------------------------------------------- |
| `le_own_addr_type` / `le_random_address`           | 本机 LE 地址类型（公共/随机）及随机地址值。 |
| `le_whitelist` / `le_whitelist_capacity`           | 白名单管理（允许连接的设备）。              |
| `le_connection_scan_interval/window`               | 连接建立时的扫描参数。                      |
| `le_connection_interval_min/max`                   | 连接间隔范围。                              |
| `le_connection_latency` / `le_supervision_timeout` | 连接延迟和监督超时。                        |
| `gap_privacy_clients`                              | 隐私功能（地址解析）客户端列表。            |
| `le_connection_parameter_range`                    | 连接参数更新范围限制。                      |
| `le_max_number_peripheral_connections`             | 作为外设允许的最大连接数。                  |

---

#### 📢 八、LE 广播（Advertiser / Scanner）相关

| 成员                                      | 作用                             |
| ----------------------------------------- | -------------------------------- |
| `le_advertisements_data` / `len`          | 广播数据载荷。                   |
| `le_scan_response_data` / `len`           | 扫描响应数据。                   |
| `le_advertisements_interval_min/max`      | 广播间隔范围。                   |
| `le_advertisements_type`                  | 广播类型（可连接、不可连接等）。 |
| `le_advertisements_filter_policy`         | 广播过滤策略。                   |
| `le_scanning_enabled` / `active`          | 扫描状态标志。                   |
| `le_scan_type` / `filter_policy` / `phys` | 扫描类型、过滤策略和物理层。     |
| `le_scan_interval` / `window`             | 扫描间隔和窗口。                 |
| `le_scan_filter_duplicates`               | 是否过滤重复广播。               |

---

#### 🧩 九、LE 扩展功能（4.0+ / 5.0+）

| 成员                                                     | 作用                                 |
| -------------------------------------------------------- | ------------------------------------ |
| `le_advertising_sets`（扩展广播）                        | 管理多个广播集（支持多组广播数据）。 |
| `le_periodic_advertiser_list` / `le_periodic_sync_state` | 周期广播同步管理。                   |
| `le_periodic_sync_*` 参数                                | 周期广播同步参数（跳过数、超时等）。 |
| `le_past_*`                                              | 周期广播同步传输（PAST）相关参数。   |
| `le_set_data_length_max`（数据长度扩展）                 | 是否启用最大数据长度。               |
| `le_supported_max_tx_octets/time`                        | 控制器支持的最大发送字节数和时间。   |
| `le_resolving_list_*`（隐私地址解析）                    | 解析列表管理，用于 RPA 地址解析。    |
| `le_privacy_mode`                                        | 隐私模式（设备地址解析策略）。       |

---

#### 🔄 十、其他辅助字段

| 成员                                    | 作用                                             |
| --------------------------------------- | ------------------------------------------------ |
| `manufacturer`                          | 制造商 ID（读取自控制器版本信息）。              |
| `local_supported_features` / `commands` | 本机支持的 LMP 特性和 HCI 命令（用于能力判断）。 |
| `usable_packet_types_acl` / `sco`       | 根据能力和缓冲区大小计算出的可用包类型。         |
| `enabled_packet_types_acl`              | 实际启用的 ACL 包类型（可配置）。                |
| `loopback_mode`                         | 回环模式（调试）。                               |
| `outgoing_addr` / `outgoing_addr_type`  | 当前正在发起的连接的目标地址和类型。             |
| `decline_reason` / `decline_addr`       | 用于拒绝连接请求时记录原因和地址。               |
| `le_active_command_con_handle`          | 当前正在执行的 LE 命令所关联的连接句柄。         |

---

#### 💡 总结

`hci_stack_t` 的设计体现了 BTStack 的 **模块化** 和 **可配置性**：

- **硬件抽象层**：通过 `transport`、`chipset`、`control` 等接口分离底层细节。
- **灵活的回调机制**：允许上层（L2CAP、GAP、应用）注册自己的处理函数。
- **完整的状态管理**：涵盖从初始化到工作、查询、配对、扫描等所有状态。
- **流控和缓冲区管理**：确保数据可靠传输，适应不同控制器能力。
- **丰富的特性支持**：通过条件编译（`ENABLE_*`）支持经典蓝牙、BLE、扩展广播、隐私等高级功能。



### 协议管理

BTStack 的**协议层**是协议栈的核心骨架，它建立在 HCI 层之上，为上层应用和配置文件提供标准化的通信服务。协议层包含 L2CAP、RFCOMM、SDP、ATT 和 SM 等模块，分别负责多路复用、串口仿真、服务发现、属性访问和安全加密。下面我将逐一深入分析各个协议模块的设计与实现。

---

#### 一、L2CAP（逻辑链路控制与适配协议）

L2CAP 是协议层最基础、最重要的模块，它承上启下，为上层协议提供可靠的数据通道。

##### 1.1 核心职责

- **协议多路复用**：通过通道标识符（CID）区分不同的上层协议（如 RFCOMM 使用固定 CID `0x0001`，ATT 使用 `0x0004`，SDP 使用 `0x0001`（经典）或动态分配的 CID）。
- **分段与重组（SAR）**：将上层的大数据包（如 SDP 查询）拆分为符合 HCI ACL 包最大长度的片段发送，并在接收端重组。
- **流控与拥塞控制**：基于信用的流控机制（在 BLE 中为 LE 信用流控），防止数据溢出。
- **连接参数管理**：负责连接参数更新请求、通道建立与释放。

##### 1.2 关键数据结构

**通道管理**：每个 L2CAP 通道由 `l2cap_channel_t` 结构体表示，其中包含：

- `local_cid`、`remote_cid`：本地和远端通道标识符。
- `psm`：协议/服务多路复用器（上层协议标识，如 RFCOMM 的 PSM=0x0003）。
- `state`：通道状态（`CLOSED`、`WAIT_CONNECT_RSP`、`OPEN`、`WAIT_DISCONNECT` 等）。
- `configuration`：MTU、流控模式、重传参数等。
- 指向上层协议的回调函数 `packet_handler`。

全局维护 `l2cap_single` 结构体（实质上是 `l2cap_stack_t`），管理所有通道列表、固定通道映射、配置参数等。

##### 1.3 状态机与关键流程

**通道建立（以经典蓝牙为例）**：
1. 上层调用 `l2cap_create_channel()`，指定 PSM 和远端地址。
2. L2CAP 发送 `L2CAP_CONNECTION_REQ` 命令，状态转为 `WAIT_CONNECT_RSP`。
3. 收到远端 `L2CAP_CONNECTION_RSP` 响应（成功），状态转为 `OPEN`，并回调上层通知。
4. 若连接失败，则回调错误码。

**数据发送**：`l2cap_send()` 将数据按 MTU 分片，通过 `hci_send_acl_packet()` 下发。接收时，`l2cap_acl_handler()` 将分片重组后再回调上层。

**LE 增强功能**：支持 LE 信用流控（`L2CAP_CREDIT_BASED_CONNECTION_REQ`），允许接收方告知发送方可用的缓存数量，避免丢包。

##### 1.4 主要 API 与交互

- `l2cap_init()`：初始化 L2CAP 栈，注册固定通道。
- `l2cap_create_channel()`：发起连接请求。
- `l2cap_send()`：发送数据。
- `l2cap_close_channel()`：关闭通道。

##### 源码分析

好的，接下来我们深入 `l2cap.c` 的源码，剖析 BTStack 中 L2CAP（逻辑链路控制与适配协议）层的实现。

`l2cap.c` 是 BTStack 协议层的“交通枢纽”，位于 HCI 层之上，为上层协议（RFCOMM、SDP、ATT 等）提供标准化的数据通道服务。它屏蔽了底层 HCI 和物理链路的复杂性，负责**协议多路复用**、**数据包的分片与重组 (SAR)** 以及**流控**等核心功能。

---

#### 🧱 核心数据结构

L2CAP 层的运作围绕几个核心数据结构展开。

*   **`l2cap_channel_t`**：核心结构体，代表一个 L2CAP 逻辑通道。它包含了通道的所有信息，如本地和远端的通道标识符 (CID)、状态 (`state`)、配置 (MTU 等)、以及各种模式（ERTM、CBM）下的特定状态变量。`l2cap.c` 中维护着一个全局链表 `l2cap_channels` 来管理所有活跃通道。
*   **`l2cap_service_t`**：代表一个 L2CAP 服务，用于监听和接受来自远端的传入连接请求。
*   **`l2cap_fixed_channel_t`**：代表固定通道。这类通道在 ACL 连接建立后即自动可用，无需经过复杂的建立流程。例如，ATT 和 SM 就使用固定的 LE 通道。
*   **信令 (Signaling) 相关**：通道的建立、配置和释放由 L2CAP 的信令协议处理，这部分逻辑主要在 `l2cap_signaling.c` 中实现。

#### 📡 核心功能与源码分析

L2CAP 的主要功能是通过一系列关键函数实现的。

##### 1. 通道管理与多路复用

*   **通道创建**：上层协议（如 RFCOMM）通过调用 `l2cap_create_channel()` 来发起连接。该函数会创建一个新的 `l2cap_channel_t` 实例，分配本地 CID，并向远端设备发送 L2CAP 连接请求信令包。
*   **服务注册**：一个作为服务端的设备通过 `l2cap_register_service()` 来注册一个 `l2cap_service_t`。这相当于告诉 L2CAP 层：“如果远端请求连接某个 PSM（协议/服务多路复用器），请接受并通知我”。
*   **固定通道注册**：`l2cap_register_fixed_channel()` 函数用于注册一个固定通道。它主要是将一个 `packet_handler` 回调函数与一个特定的 CID 绑定。

##### 2. 数据包的分片与重组 (SAR)

*   **分片 (Tx)**：当上层协议通过 `l2cap_send()` 发送一个大于当前通道 MTU 的数据包时，L2CAP 层会将其拆分成多个更小的“段”（Segment）。每个段都会被封装成独立的 L2CAP 数据包，并通过 HCI 层发送。
*   **重组 (Rx)**：在接收端，`l2cap_acl_handler()` 函数是处理来自 HCI 层 ACL 数据的入口。它会解析 L2CAP 包头，根据 CID 查找对应的通道。如果是分片包，L2CAP 层会将其暂存，直到收到所有分片，然后重组为完整的 SDU（服务数据单元），再通过通道的 `packet_handler` 回调上报给上层协议。

##### 3. 状态机管理

每个 `l2cap_channel_t` 都拥有一个状态机，管理其生命周期。主要状态包括：
*   `L2CAP_STATE_CLOSED`：初始关闭状态。
*   `L2CAP_STATE_WILL_SEND_CONNECTION_REQUEST`：即将发送连接请求。
*   `L2CAP_STATE_WAIT_CONNECT_RSP`：等待远端回应连接请求。
*   `L2CAP_STATE_CONFIG`：正在交换配置选项（如 MTU）。
*   `L2CAP_STATE_OPEN`：通道已建立，可以传输数据。

通道的状态转换由信令事件（如收到 `L2CAP_CONNECTION_RSP`）驱动。

##### 4. 多模式支持

为了适应不同场景，L2CAP 支持多种工作模式。

*   **基本模式 (Basic Mode)**：最简单的模式，提供不可靠的数据传输服务。
*   **增强重传模式 (ERTM)**：提供可靠的数据传输，通过重传机制纠正丢失或损坏的数据包。源码中可以看到 `l2cap_ertm_retransmit_unacknowledged_frames()` 等函数来处理重传逻辑。
*   **LE 信用流控模式 (LE Credit-Based Flow Control)**：专为 BLE 设计的高效流控机制。通信双方通过交换“信用”来控制数据发送速率，每个信用代表可以发送一个 L2CAP 数据包的权限。在 BLE 中，ATT 协议就运行在此类通道上。
*   **增强信用流控模式 (ECBM)**：将信用流控的概念扩展到经典蓝牙。

#### 🔄 关键数据流

*   **发送路径 (Tx)**：上层调用 `l2cap_send()` -> L2CAP 进行分片（如需）-> 调用 HCI 层的 `hci_send_acl_packet()` 或 `hci_send_le_acl_packet()` -> HCI 层通过传输层发送给蓝牙控制器。
*   **接收路径 (Rx)**：HCI 层从控制器收到 ACL 数据包 -> 调用 `l2cap_acl_handler()` -> L2CAP 解析包头，根据 CID 查找通道 -> 重组（如需）-> 通过通道的 `packet_handler` 回调上报给上层。

#### 📝 关键配置与资源管理

BTStack 采用静态内存分配策略，L2CAP 层的资源（如通道数量）在编译时确定。开发者可以在 `btstack_config.h` 中通过宏定义来配置：

```c
// 定义系统允许的最大 L2CAP 通道数量
#define MAX_NR_L2CAP_CHANNELS 4
```

#### 💎 总结

`l2cap.c` 的实现体现了几个关键设计思想：

*   **分层与解耦**：L2CAP 层作为承上启下的核心，为上层提供了统一的通道抽象，屏蔽了底层 HCI 和物理链路的细节。
*   **通道抽象**：一切通信都围绕 `l2cap_channel_t` 进行，通过 CID 实现多路复用，管理清晰。
*   **状态机驱动**：通道的生命周期通过有限状态机管理，确保了协议交互的正确性。
*   **模式多样化**：通过支持基本模式、ERTM、LE 信用流控等多种模式，兼顾了不同应用场景对可靠性和效率的需求。
*   **资源高效**：采用静态内存分配和可配置的资源上限，使其能很好地运行在资源受限的嵌入式设备上。

###### 初始化过程

```c
void l2cap_init(void){
#ifdef L2CAP_USES_CHANNELS
    l2cap_local_source_cid  = 0x40;
#endif
    l2cap_sig_seq_nr  = 0xff;

#ifdef ENABLE_CLASSIC
    // Setup Connectionless Channel
    l2cap_fixed_channel_classic_connectionless.local_cid     = L2CAP_CID_CONNECTIONLESS_CHANNEL;
    l2cap_fixed_channel_classic_connectionless.channel_type  = L2CAP_CHANNEL_TYPE_CONNECTIONLESS;
    btstack_linked_list_add(&l2cap_channels, (btstack_linked_item_t *) &l2cap_fixed_channel_classic_connectionless);
#endif

#ifdef ENABLE_BLE
    // Setup fixed ATT Channel
    l2cap_fixed_channel_le_att.local_cid    = L2CAP_CID_ATTRIBUTE_PROTOCOL;
    l2cap_fixed_channel_le_att.channel_type = L2CAP_CHANNEL_TYPE_FIXED_LE;
    btstack_linked_list_add(&l2cap_channels, (btstack_linked_item_t *) &l2cap_fixed_channel_le_att);

    // Setup fixed SM Channel
    l2cap_fixed_channel_le_sm.local_cid     = L2CAP_CID_SECURITY_MANAGER_PROTOCOL;
    l2cap_fixed_channel_le_sm.channel_type  = L2CAP_CHANNEL_TYPE_FIXED_LE;
    btstack_linked_list_add(&l2cap_channels, (btstack_linked_item_t *) &l2cap_fixed_channel_le_sm);
#endif
#ifdef ENABLE_CLASSIC
    // Setup fixed SM Channel
    l2cap_fixed_channel_classic_sm.local_cid     = L2CAP_CID_BR_EDR_SECURITY_MANAGER;
    l2cap_fixed_channel_classic_sm.channel_type  = L2CAP_CHANNEL_TYPE_FIXED_CLASSIC;
    btstack_linked_list_add(&l2cap_channels, (btstack_linked_item_t *) &l2cap_fixed_channel_classic_sm);
#endif

#ifdef ENABLE_L2CAP_ENHANCED_CREDIT_BASED_FLOW_CONTROL_MODE
    l2cap_enhanced_mps_min = 0x0001;
    l2cap_enhanced_mps_max = 0xffff;
    l2cap_trigger_run_registration.callback = &l2cap_run_trigger_callback;
#endif

    //
    // register callback with HCI
    //
    l2cap_hci_event_callback_registration.callback = &l2cap_hci_event_handler;
    hci_add_event_handler(&l2cap_hci_event_callback_registration);

    hci_register_acl_packet_handler(&l2cap_acl_handler);

#ifndef ENABLE_EXPLICIT_CONNECTABLE_MODE_CONTROL
#ifdef ENABLE_CLASSIC
    gap_connectable_control(0); // no services yet
#endif
#endif
}
```



---

#### 二、RFCOMM（串口仿真协议）

RFCOMM 是经典蓝牙中常用的协议，用于模拟 RS-232 串口通信，是 SPP（串口配置文件）的基础。

##### 2.1 工作原理

RFCOMM 基于 L2CAP 之上，在一条 L2CAP 通道上复用多个“数据链路”，每个链路由 **数据链路连接标识符（DLCI）** 区分（1~30）。它通过帧结构模拟串口控制信号（如 DTR、RTS）。

##### 2.2 关键结构

- `rfc_session_t`：管理一个 RFCOMM 会话（对应一条 L2CAP 通道），包含 L2CAP 通道句柄、状态、DLCI 映射表等。
- `rfc_channel_t`：表示一个 DLCI 通道，包含发送/接收缓冲区、状态、回调函数。

##### 2.3 状态机

RFCOMM 会话和通道都有状态机。典型通道建立流程：
1. 服务端注册 SPP 服务（通过 `spp_service_add()`，内部会初始化 RFCOMM）。
2. 客户端调用 `rfc_channel_create()`，指定 DLCI 和远端地址。
3. RFCOMM 发送 `SABM` 帧（设置异步平衡模式）请求建立 DLCI。
4. 服务端回复 `UA` 帧（无编号确认），通道建立。
5. 此后通过 `UIH` 帧传输数据。

##### 2.4 源码实现

主要实现位于 `src/rfcomm.c` 和 `src/rfcomm_service.c`。服务端通过注册服务回调，监听传入连接请求。

---

### 三、SDP（服务发现协议）

SDP 是经典蓝牙的目录服务，允许设备查询对端支持的服务和属性。

#### 3.1 协议模型

SDP 采用客户端-服务器模式。服务器维护一个服务记录列表，每个服务记录包含若干属性（如服务名称、UUID、协议参数等）。客户端通过发送 SDP 请求（如服务搜索、属性搜索）来获取信息。

#### 3.2 数据结构

- `sdp_record_t`：服务记录，包含服务句柄、属性列表。
- `sdp_data_t`：属性数据，支持多种数据类型（UUID、整数、字符串、列表等）。

#### 3.3 操作流程

服务端：
1. 使用 `sdp_create_record()` 构建服务记录，填充必要的属性。
2. 调用 `sdp_register_record()` 将记录注册到 SDP 服务器。

客户端：
1. 发送 `SDP_SERVICE_SEARCH_REQ` 或 `SDP_ATTRIBUTE_SEARCH_REQ`。
2. 收到响应后解析结果。

#### 3.4 实现特点

BTStack 将 SDP 服务器集成在 `src/sdp_server.c` 中，并提供了 `sdp_util.c` 作为工具函数，方便构造和解析服务记录。许多 Profile（如 A2DP、HFP）会通过 SDP 注册服务。

---

### 四、ATT（属性协议）

ATT 是 BLE 的基础数据交互协议，采用客户端-服务器模型，服务器维护一个属性数据库，客户端通过读写、通知等操作访问这些属性。

#### 4.1 核心概念

- **属性**：由句柄（Handle）、UUID（类型）、值（Value）和权限（Permissions）组成。
- **属性数据库**：服务端将多个属性组织成表，每个属性有唯一句柄。
- **操作**：客户端请求包括 `Read Request`、`Write Request`、`Exchange MTU`、`Prepare Write` 等；服务器可发送 `Notification` 和 `Indication` 推送数据。

#### 4.2 关键结构

- `att_server_t`：ATT 服务器实例，包含数据库指针、回调函数、MTU 等。
- `att_client_t`：ATT 客户端实例，维护正在进行的请求状态。
- `att_db_*` 系列函数用于构建数据库。

#### 4.3 实现模块

- **服务端**：`att_server.c` 实现服务器逻辑，处理客户端的各种请求，通过回调通知应用层（例如 GATT 层）。
- **客户端**：`att_client.c` 实现客户端请求发送和响应处理。
- **数据库构建**：`att_db.c` 提供便捷的 API 来创建服务和特性。

#### 4.4 关键流程

客户端发起读取：
1. `att_client_read_request()` 发送 ATT Read Request。
2. 服务器收到后，查找数据库，返回 ATT Read Response。
3. 客户端收到响应后通过回调返回数据。

服务器主动推送：
1. 应用层调用 `att_server_notify()`。
2. 服务器发送 ATT Notification 或 Indication。
3. 客户端收到后返回确认（Indication 需要确认）。

ATT 固定使用 L2CAP CID `0x0004`（BLE）。

---

### 五、SM（安全管理器）

SM 负责 BLE 的配对、绑定和加密，支持 LE Secure Connections。

#### 5.1 功能概述

- **配对方法**：Just Works、Passkey Entry、Numeric Comparison、Out-of-Band。
- **密钥分发**：生成并交换 LTK（长期密钥）、IRK（身份解析密钥）、CSRK（连接签名解析密钥）等。
- **绑定**：将配对信息持久化，以便后续重连时快速加密。
- **隐私**：支持私密地址（RPA）解析。

#### 5.2 核心结构

- `sm_t`（或 `sm_stack_t`）：管理每个连接的配对状态，包括当前阶段、密钥、认证要求等。
- 密钥存储：通过 `btstack_link_key_db_t` 接口保存到持久化介质（如 Flash）。

#### 5.3 状态机

SM 状态机包含多个阶段（例如 `SM_PHASE1`、`SM_PHASE2`、`SM_PHASE3`），根据配对方法执行不同的流程。

#### 5.4 交互流程

1. 连接建立后，触发配对请求（可由主机或从机发起）。
2. 交换配对特性（IO 能力、认证要求、密钥分发需求）。
3. 根据配对方法执行密钥生成和交换。
4. 生成长期密钥（LTK）并加密链路。
5. 若绑定，将密钥存储至数据库。

#### 5.5 实现特点

- `sm.c` 实现了完整的配对状态机。
- 与 HCI 层交互（通过发送 HCI LE 加密命令）来完成加密启动。
- 支持 LE Secure Connections（通过 ECDH 密钥交换），由 `sm_crypto.c` 提供加密计算支持。

---

### 六、协议层与 HCI 的交互接口

协议层所有模块最终都通过 HCI 层与控制器通信。交互方式为：

- **下行**：调用 `hci_send_cmd()` 发送 HCI 命令，或 `hci_send_acl_packet()` 发送 ACL 数据。
- **上行**：HCI 层接收到控制器的事件或 ACL 数据后，通过注册的回调函数（如 `acl_packet_handler`）传递给上层协议。例如，L2CAP 的 `l2cap_acl_handler()` 被设为 HCI 层的 ACL 数据处理器。

这种设计将协议层与硬件完全解耦，使 BTStack 易于移植。

---

### 七、总结

BTStack 的协议层是一个结构清晰、功能完备的蓝牙协议栈核心，其设计特点如下：

1. **分层解耦**：L2CAP 作为底层基础，提供多路复用和分段重组；RFCOMM 和 SDP 面向经典蓝牙，ATT 和 SM 面向 BLE，各司其职。
2. **状态机驱动**：每个协议都采用有限状态机管理复杂流程，确保异步操作的正确性。
3. **资源优化**：静态内存分配，避免动态分配开销；通过 `btstack_config.h` 可配置最大通道数、MTU 等。
4. **事件驱动**：所有 API 非阻塞，结果通过回调通知，非常适合嵌入式实时系统。
5. **双模支持**：同时支持经典蓝牙和 BLE，共享同一套 HCI 和调度框架。

### 配置文件



BTStack 的**配置文件层（Profile Layer）**是构建在协议层之上的功能实现层。它将底层协议（L2CAP、RFCOMM、ATT、SDP 等）的能力封装成标准化的应用接口，让开发者可以快速实现特定蓝牙场景（如串口透传、音频播放、人机交互等）。配置文件层与协议层共同协作，并通过统一的回调机制与应用层通信。

---

### 一、配置文件层概述

#### 1.1 定义与职责

- **标准化功能**：每个 Profile 定义了蓝牙设备在特定应用场景下的行为规范（如数据格式、通信流程、状态机），确保不同厂商设备的互操作性。
- **协议封装**：Profile 利用底层协议提供的服务，屏蔽了复杂的协议细节。例如，GATT Profile 封装了 ATT 协议的读写、通知等操作，提供更高级的服务发现和特性访问接口。
- **服务注册与发现**：在经典蓝牙中，Profile 需要向 SDP 注册服务记录；在 BLE 中，则通过 GATT 数据库暴露服务。
- **应用层接口**：Profile 提供面向应用的 API（如 `spp_send_data()`, `gatt_client_read_characteristic_value()`），并通过回调函数将事件（如数据到达、连接状态变化）通知应用层。

#### 1.2 分类

BTStack 支持以下常见 Profile（部分列举）：

| 类别        | Profile                                    | 用途                                  | 依赖协议                 |
| :---------- | :----------------------------------------- | :------------------------------------ | :----------------------- |
| **BLE**     | GATT (Generic Attribute Profile)           | BLE 数据交互的基础，定义服务/特性结构 | ATT                      |
| **BLE**     | GAP (Generic Access Profile)               | 设备发现、连接、广播等基础过程        | HCI, L2CAP, SM           |
| **BLE**     | LESC (LE Secure Connections)               | 安全连接管理                          | SM                       |
| **BLE**     | HIDS (Human Interface Device Service)      | 蓝牙键盘/鼠标等 HID 设备              | GATT                     |
| **BLE**     | BAS (Battery Service)                      | 电池电量服务                          | GATT                     |
| **BLE**     | DIS (Device Information Service)           | 设备信息（制造商、型号等）            | GATT                     |
| **Classic** | SPP (Serial Port Profile)                  | 模拟串口通信                          | RFCOMM, L2CAP, SDP       |
| **Classic** | A2DP (Advanced Audio Distribution Profile) | 音频播放（耳机/音箱）                 | AVDTP, AVRCP, L2CAP, SDP |
| **Classic** | HFP (Hands-Free Profile)                   | 免提通话                              | RFCOMM, SDP              |
| **Classic** | HID (Human Interface Device Profile)       | 鼠标/键盘等                           | L2CAP, SDP               |
| **Classic** | OBEX (Object Exchange)                     | 文件传输                              | RFCOMM                   |

---

### 二、关键 Profile 分析

#### 2.1 GATT（通用属性配置文件）

GATT 是 BLE 通信的基石。它在 ATT 协议之上，定义了**服务（Service）**、**特性（Characteristic）**和**描述符（Descriptor）**的层级结构。

##### 2.1.1 角色与模型

- **GATT Server**：提供属性数据库，包含一个或多个服务，每个服务包含特性和描述符。典型实现为外设（如传感器）。
- **GATT Client**：访问 Server 的属性数据，可执行读取、写入、订阅通知等操作。典型实现为中心（如手机）。

##### 2.1.2 关键数据结构

- **服务**：由 UUID（16/128 位）、特性列表组成。
- **特性**：包含一个值（Value）和若干个描述符，具有属性（读/写/通知等）。
- **描述符**：包括客户端特性配置描述符（CCCD）、用户描述符等。

在源码中，数据库通过 `att_db_util_*` 系列函数构建。例如：
```c
// 创建自定义服务
att_db_util_add_service_uuid16(0x1234);
att_db_util_add_characteristic_uuid16(0x5678, ATT_PROPERTY_READ | ATT_PROPERTY_NOTIFY);
att_db_util_add_characteristic_value_uuid16(0x5678, 0, NULL, 0);
```

##### 2.1.3 工作流程

**Server 侧**：
1. 使用 `att_server_init()` 初始化服务器，传入数据库和回调。
2. 当客户端读取/写入特性值时，回调函数被触发，应用层执行相应处理。
3. 主动通知客户端：调用 `att_server_notify()` 发送通知。

**Client 侧**：
1. 使用 `gatt_client_init()` 初始化客户端。
2. 发现服务：调用 `gatt_client_discover_primary_services()`。
3. 发现特性：调用 `gatt_client_discover_characteristics_for_service()`。
4. 读写操作：调用 `gatt_client_read_value_of_characteristic()`、`gatt_client_write_value_of_characteristic()` 等。
5. 订阅通知：启用 CCCD。

##### 2.1.4 源码实现

- `src/ble/gatt_client.c`：GATT Client 的实现，包含服务发现、特征操作等。
- `src/ble/att_server.c`：ATT 服务端，处理请求并调用 GATT 回调。
- `src/ble/gatt-service/` 目录下预置了 BAS、DIS、HIDS 等标准服务的实现。

#### 2.2 SPP（串口配置文件）

SPP 是经典蓝牙中最常用的 Profile，用于实现两个设备之间的虚拟串口通信，常用于蓝牙转串口模块。

##### 2.2.1 依赖协议

SPP 基于 RFCOMM 协议，并通过 SDP 注册服务，以便对端发现。

##### 2.2.2 角色与流程

SPP 定义了两个角色：
- **SPP Server**：监听来自客户端的连接请求。
- **SPP Client**：主动发起连接。

连接建立流程：
1. Server 注册 SPP 服务（指定 RFCOMM 通道号，或自动分配）。
2. Client 通过 SDP 查询 Server 的 RFCOMM 通道号。
3. Client 使用该通道号发起 RFCOMM 连接。
4. 连接成功后，双方即可通过 RFCOMM 通道收发数据。

##### 2.2.3 API 使用示例

```c
// 注册 SPP 服务（Server 端）
spp_service_t spp;
spp.max_mtu = 40;
spp.packet_handler = &spp_packet_handler;
spp_add_service(&spp);

// Client 端连接
spp_connect(&address, channel, &spp_client);

// 数据发送
spp_send_data(channel_id, data, len);
```

##### 2.2.4 源码实现

- `src/spp_server.c` 和 `src/spp_client.c` 提供了高层封装，内部操作 RFCOMM 和 SDP。
- 通过回调 `SPP_EVENT_DATA_RECEIVED` 通知应用层接收数据。

#### 2.3 A2DP（高级音频分发配置文件）

A2DP 用于传输高质量立体声音频流（如蓝牙耳机、音箱）。

##### 2.3.1 依赖协议

A2DP 使用 **AVDTP（Audio/Video Distribution Transport Protocol）** 协议建立音频流传输通道。AVDTP 运行在 L2CAP 之上。

##### 2.3.2 角色

- **Source**：音频源（如手机）。
- **Sink**：音频接收端（如耳机）。

##### 2.3.3 流程概览

1. Sink 注册 A2DP Sink 服务（通过 SDP）。
2. Source 发现服务并建立 AVDTP 信令通道。
3. 双方协商音频编码（如 SBC、AAC）和参数。
4. 建立 AVDTP 数据通道，开始传输音频数据。
5. 音频数据以 RTP 包形式传输。

##### 2.3.4 源码实现

BTStack 提供 `a2dp_source` 和 `a2dp_sink` 模块，并包含 SBC 编解码器。开发者需实现音频数据回调，将 PCM 数据送入 A2DP 发送队列。

#### 2.4 HFP（免提配置文件）

HFP 实现车载免提通话功能，支持电话接听、挂断、音量调节等。

##### 2.4.1 依赖协议

基于 RFCOMM，并使用 AT 命令集进行控制信令交换。

##### 2.4.2 角色

- **HF（Hands-Free）**：免提设备（如汽车）。
- **AG（Audio Gateway）**：音频网关（如手机）。

##### 2.4.3 关键功能

- 建立 RFCOMM 通道，发送 AT 命令。
- 支持 SCO 链路建立用于语音传输。
- 处理来电、拨号、音量控制等。

##### 2.4.4 源码实现

`src/hfp.c` 和 `src/hfp_hf.c` 实现 HF 设备端的逻辑。应用层通过回调接收事件（如来电指示），并调用 API 发送 AT 命令。

#### 2.5 HID（人机接口配置文件）

HID 支持蓝牙键盘、鼠标、游戏手柄等设备。

##### 2.5.1 经典蓝牙 HID

使用 L2CAP 建立 HID 控制通道和中断通道。HID 报告通过中断通道传输。

##### 2.5.2 BLE HID（HIDS）

基于 GATT，通过 HID Service 和 Report Characteristic 传输数据。

##### 2.5.3 源码实现

- 经典 HID：`src/hid_device.c`、`src/hid_host.c`。
- BLE HIDS：`src/ble/gatt-service/hids_service.c`。

---

### 三、配置文件层的管理机制

#### 3.1 服务注册与发现

- **经典蓝牙**：Profile 在启动时通过 `sdp_create_record()` 构建服务记录，并调用 `sdp_register_record()` 注册到 SDP 服务器。客户端通过 SDP 查询获取服务参数（如 RFCOMM 通道号）。
- **BLE**：Profile 通过 GATT 服务器构建属性数据库，服务 UUID 会通过广播或扫描响应暴露，客户端通过发现服务流程获取服务内容。

#### 3.2 连接建立与回调

大多数 Profile 都遵循类似的连接模式：
1. **服务端**：调用 `xxx_listen()` 或 `xxx_register()` 启动监听，等待客户端连接。
2. **客户端**：调用 `xxx_connect()` 发起连接，并指定回调函数。
3. **连接事件**：无论成功或失败，均通过回调通知应用层（如 `XXX_EVENT_CHANNEL_OPENED`、`XXX_EVENT_CHANNEL_CLOSED`）。
4. **数据收发**：数据到达时，通过 `XXX_EVENT_DATA_RECEIVED` 或类似事件上报。

#### 3.3 配置与资源管理

- 每个 Profile 的配置（如 MTU、超时、缓冲区大小）可通过 API 参数或编译时宏（如 `MAX_SPP_MTU`）调整。
- 内存管理：Profile 使用静态分配，通过 `btstack_config.h` 中的宏控制最大实例数（如 `MAX_NUM_SPP_CHANNELS`）。

---

### 四、Pico 2 W SDK 中的 Profile 集成

在 Pico SDK 中，Profile 的支持通过链接对应的库启用：

- **BLE GATT/GAP**：链接 `pico_btstack_ble`。
- **Classic SPP/A2DP**：链接 `pico_btstack_classic`。

示例 `CMakeLists.txt` 片段：
```cmake
target_link_libraries(my_app
    pico_stdlib
    pico_btstack_cyw43
    pico_btstack_ble
    pico_btstack_classic
)
```

SDK 会自动定义 `ENABLE_BLE` / `ENABLE_CLASSIC` 宏，并包含相应头文件。开发者可直接使用 Profile API，无需关心底层移植细节。

---

### 五、自定义 Profile 的开发方法

#### 5.1 基于 GATT 的自定义服务（BLE）

1. 定义服务 UUID、特性 UUID 和属性权限。
2. 使用 `att_db_util_*` 函数构建数据库。
3. 在 `packet_handler` 中处理 ATT 读写请求，并实现业务逻辑。
4. 使用 `att_server_notify()` 主动推送数据。

示例代码片段：
```c
// 自定义服务数据库
void custom_service_setup(void) {
    att_db_util_add_service_uuid16(0xABCD);
    att_db_util_add_characteristic_uuid16(0x1234, ATT_PROPERTY_READ | ATT_PROPERTY_NOTIFY);
    att_db_util_add_characteristic_value_uuid16(0x1234, 0, NULL, 0);
    att_server_init(att_db_util_get_address(), &custom_service_callback, NULL);
}

// 回调处理
static int custom_service_callback(hci_con_handle_t con_handle, att_operation_t op, uint16_t att_handle, uint16_t offset, uint8_t *buffer, uint16_t buffer_size) {
    if (op == ATT_OP_READ) {
        // 填充数据到 buffer
        return ATT_ERROR_SUCCESS;
    } else if (op == ATT_OP_WRITE_REQUEST) {
        // 处理写请求
        // 可能触发通知
        att_server_notify(con_handle, att_handle, data, len);
        return 0;
    }
    return ATT_ERROR_REQUEST_NOT_SUPPORTED;
}
```

#### 5.2 基于 RFCOMM 的自定义 Profile（经典蓝牙）

1. 定义 RFCOMM 服务 ID。
2. 注册 SDP 记录（可选，用于服务发现）。
3. 使用 `rfcomm_register_service()` 或 `spp_add_service()` 监听连接。
4. 在回调中处理连接和数据。

---

### 六、总结

BTStack 的配置文件层具有以下特点：

- **标准化**：实现了蓝牙规范中定义的多个常用 Profile，确保设备互操作性。
- **层次清晰**：每个 Profile 独立模块，依赖协议层提供的服务，并通过回调与应用层交互。
- **高度可配置**：支持通过编译时宏和运行时参数调整资源占用和行为。
- **易于扩展**：开发者可以基于现有协议（ATT、RFCOMM）实现自定义 Profile，快速构建特定应用。



### 例子分析



BTStack 的 Demo 示例是一个精心设计的“学习工具箱”，它通过大量具体的、可运行的代码，将之前讨论的协议层和配置文件层的理论知识，转化为实际的应用。

这些示例主要分为两部分：一部分是 BTStack 官方提供的通用示例，另一部分是针对 Raspberry Pi Pico W / 2W 硬件平台优化的特定示例。

---

#### 🧭 示例全景：从“Hello World”到复杂应用

BTStack 官方文档列出了丰富的示例，覆盖了从基础到高级的各种场景。

| 类别                  | 示例名称                        | 功能描述                                                     |
| :-------------------- | :------------------------------ | :----------------------------------------------------------- |
| **基础框架**          | `led_counter`                   | 最基本的“Hello World”，演示如何在不依赖蓝牙的情况下，使用 BTStack 的**定时器**和**运行循环**机制。 |
| **经典蓝牙 (BR/EDR)** | `gap_inquiry`                   | 演示如何执行**设备查询**，扫描周围的经典蓝牙设备。           |
|                       | `spp_counter`                   | **串口配置文件 (SPP)** 的经典示例，演示了基于 RFCOMM 的**双向数据通信**。 |
|                       | `a2dp_source_demo`              | **高级音频分发配置文件 (A2DP)**，演示如何作为**音频源**（如手机）发送音乐流。 |
|                       | `hid_host_demo`                 | **人机接口设备 (HID)** 主机示例，演示如何连接和控制蓝牙键盘、鼠标等。 |
| **低功耗蓝牙 (BLE)**  | `gap_le_advertisements`         | 演示如何**扫描**和**广播** BLE 广告包。                      |
|                       | `gatt_counter`                  | **GATT 服务器**示例，实现一个简单的“心跳计数器”，展示如何通过 GATT 特性暴露数据。 |
|                       | `gatt_browser`                  | **GATT 客户端**示例，演示如何连接设备并**发现**其所有的服务和特性。 |
|                       | `sm_pairing_peripheral/central` | 专注于**安全管理 (SM)**，演示了 BLE 配对和绑定的不同方法。   |
| **高级与特定**        | `ancs_client_demo`              | 演示了**Apple 通知中心服务 (ANCS)** 客户端，可接收 iPhone 的通知。 |
|                       | `le_data_channel_server/client` | 演示如何通过 L2CAP 的**面向连接通道**直接发送数据。          |

---

#### 🎯 重点示例分析：以 `gatt_counter` 和 `hid_host_demo` 为例

##### 1. `gatt_counter`：理解 GATT 服务器的运作

这个经典示例是理解 BLE 如何工作的绝佳起点。它的核心逻辑如下：
*   **定时触发**：程序会设置一个 BTStack 定时器，每隔一定时间（如1秒）触发一次。
*   **更新数据**：定时器回调函数会将一个内部计数器（`counter`）的值加1。
*   **通知客户端**：如果已连接的 GATT 客户端（如手机 App）订阅了该“通知”，服务器会通过 `att_server_notify()` 函数主动将新的计数值发送出去。
*   **回调处理**：`packet_handler` 回调函数是核心，它负责处理 ATT 事件（如客户端读/写请求）和系统事件（如“可以发送通知”的信号），确保数据按需流动。

这个简单的流程清晰地展示了 **GATT Server、ATT 协议、定时器与事件回调** 是如何协同工作的。

##### 2. `hid_host_demo`：理解设备发现与连接策略

这个示例展示了如何实现一个 BLE 或经典蓝牙的 HID 主机（如接收器），其中包含了一个重要的设计考量：
*   **可发现性**：示例默认**不开启**主机的可发现性（即其他设备扫描不到它）。
*   **主动启用**：开发者需要调用 `gap_discoverable_control(1)` 来显式开启。
*   **设计意图**：这种设计更贴近实际产品，因为现代设备出于隐私考虑，通常默认不可见。这启示我们在开发产品时，应默认采用更保护隐私的配置。

---

#### 🍓 在 Pico 2W 上：硬件相关的示例

针对 Pico 系列，`pico-examples` 代码库提供了硬件相关的示例。

*   **BLE GATT 服务器与客户端**：`pico_w/bt/standalone/server` 和 `client` 是一个完整的**端到端示例**。
    *   **Server**：作为外设，通过板载 **ADC** 读取**内部温度传感器**，并通过一个 GATT 特性暴露温度值。
    *   **Client**：作为中心设备，扫描、连接 Server，并订阅其温度通知，最后通过串口打印出来。

*   **Wi-Fi 与蓝牙共存**：`gatt_counter_with_wifi` 和 `spp_streamer_with_wifi` 等示例，展示了如何在同一块 Pico W/2W 上**同时运行 BLE/经典蓝牙和 Wi-Fi**，是复杂 IoT 项目的重要参考。

*   **经典蓝牙音频 (A2DP)**：`PicoW_A2DP` 项目是一个很好的社区实例。它将官方 `a2dp_sink` 示例独立出来，演示了如何接收手机音乐并通过 **I2S 接口**输出到外部音频 DAC。

---

#### 🏗️ 示例的通用骨架

几乎所有 BTStack 示例都遵循一个通用模式，理解这个骨架是快速上手的关键。

1.  **初始化硬件与协议栈**：在 `main()` 函数中，初始化 stdio、CYW43 驱动（对于 Pico W/2W），然后调用用户入口 `btstack_main()`。
2.  **注册回调与配置**：在 `btstack_main()` 中，设置 `packet_handler` 回调函数，并初始化所需的协议（如 L2CAP、SM、GATT）和配置文件（如 SPP、A2DP）。
3.  **启动协议栈**：调用 `hci_power_control(HCI_POWER_ON)` 开启蓝牙电源，让整个协议栈运转起来。
4.  **事件驱动**：之后，所有操作都由事件驱动。`packet_handler` 函数会不断接收并处理各种蓝牙事件（如连接、断开、数据到达），并在其中实现应用逻辑。

#### 💎 总结与建议

BTStack 的示例系统是一个层次分明、内容丰富的宝贵资源。

*   **对于初学者**，建议从 `led_counter`或 `spp_counter`等简单示例开始，理解其基本的事件驱动模型。
*   **对于 BLE 开发者**，`gatt_counter` 和 `standalone/server` + `client`是理解 GATT 通信的必经之路。
*   **对于经典蓝牙开发者**，`spp_counter`和 `a2dp_source/sink` 示例是很好的参考。
*   **对于 Pico 2W 用户**，强烈建议直接研究 `pico-examples/pico_w/bt/` 目录下的官方示例，它们是构建项目最可靠的起点。

## BTstack 源码分析

> 分析对象：`bluekitchen/btstack`，commit `9edb5d82`（2026-10-30，develop 分支合并提交）
>
> 方法：全量浅克隆后按模块统计，再对 HCI / L2CAP / ATT / SM / 经典蓝牙的关键路径做静态精读。文中行号均指该 commit。单测依赖 CppUTest，本机未编译，结论来自源码本身。

### 一、结论先行

- BTstack 是面向 MCU 与桌面仿真的**双模协议栈**（BR/EDR + BLE），并把 Mesh、LE Audio 也做进了同一个代码库；资源占用可通过宏裁剪到几十 KB 级。
- 架构骨架是“Profile/应用 → ATT/L2CAP → HCI → HAL”，但 **GAP 没有独立实现文件**，`gap.h` 只是声明，实体长在 12,014 行的 `hci.c` 里。
- 运行模型是**单线程、事件驱动、非阻塞**：每个协议层都是“显式状态机 + 下半部 run 函数”，没有内部线程、没有阻塞 API。
- 资源模型是**默认零堆分配**：所有连接、通道、ATT 连接都来自编译期确定的静态对象池；**HCI 只有一块全局 packet buffer**，同一时刻最多一个 ACL 包在途。
- 代价也很清楚：吞吐受单包在途限制，`can-send-now` 握手会侵入应用逻辑，`#ifdef` 密度高，`hci.c` 是巨石。
- 工程质量高：HAL 四件套边界干净，事件格式“自描述 + 代码生成”，50 组单测 + PTS + fuzz，日志可导出 btsnoop 直接用 Wireshark 看。许可证为双轨：个人/非商业免费，**商业使用需向 BlueKitchen 授权**（LICENSE 第 4 条）。

### 二、代码库画像

`src/` 下共 **199,371 行** `.c/.h`、**365 个文件**，按层拆开：

| 层 | 目录 | 行数 | 文件数 | 说明 |
|---|---|---:|---:|---|
| 核心 / HCI / 基础设施 | `src/*.c *.h` | 77,353 | 111 | 含 19,769 行生成头 `btstack_event.h`、5,722 行 `btstack_defines.h` |
| 经典蓝牙 | `src/classic` | 57,940 | 109 | SDP、RFCOMM、AVDTP/A2DP、AVRCP、HFP、BNEP、HID、OBEX |
| BLE | `src/ble` | 38,151 | 70 | ATT/GATT、SM、24 个 gatt-service |
| Mesh | `src/mesh` | 23,565 | 65 | 广播/GATT bearer、配网、foundation、各 model |
| LE Audio | `src/le-audio` | 2,362 | 10 | BASE、broadcast URI、LC3 封装 |

外围：**44 个 port**、**14 个 chipset 驱动**、**63 个示例**、**24 个 GATT service 实现**、**50 个测试目录**、20 个 `.gatt` 数据库描述文件。

单文件体量最大的几个（行数即复杂度信号）：

| 文件 | 行数 | 角色 |
|---|---:|---|
| `hci.c` | 12,014 | HCI 状态机 + 命令/事件 + ACL/SCO/ISO + 连接表 + GAP + LE 控制器策略 |
| `l2cap.c` | 6,308 | 通道状态机 + 信令 + ERTM + CBM/ECBM |
| `ble/sm.c` | 5,748 | LE Legacy/SC 配对 + BR/EDR SSP |
| `ble/gatt_client.c` | 4,440 | GATT 客户端查询状态机 |
| `classic/hfp_ag.c` | 3,596 | HFP AG |
| `hci_cmd.c` | 3,206 | 301 条 HCI 命令模板 + varargs 编码 |

### 三、总体架构

![BTstack 分层架构](diagrams/arch.svg)

逐层职责：

- **Profile / 应用层**：Classic 侧是 SDP/RFCOMM/AVDTP/AVRCP/HFP/BNEP/HID/OBEX；BLE 侧是 GATT server/client、24 个 `gatt-service`、Mesh、LE Audio。它们只依赖下层 API 和回调，不碰 HCI 细节。
- **GAP / 安全**：`gap.h` 定义广播、扫描、连接、参数更新等门面 API，实现在 `hci.c`（如 `gap_discoverable_control` 在 `hci.c:6583`、`gap_set_local_name` 在 `hci.c:9418`）；`sm.c` 则统一处理 LE Legacy、LE Secure Connections 和 BR/EDR SSP 三种配对。
- **ATT / GATT**：`att_db` 是纯数据 + 解析层（打包的二进制属性库），`att_server` 是服务端状态机，`gatt_client` 是客户端查询状态机，`att_dispatch` 负责在同一 ATT 固定通道上复用 client 与 server。
- **L2CAP**：整个栈唯一的多路复用点。ATT、SM、RFCOMM、AVDTP、BNEP 都挂在它上面，支持 Basic、ERTM、LE Credit Based、Enhanced Credit Based 和固定通道。
- **HCI**：所有控制器交互的唯一出口。既管命令队列、事件分发、ACL/SCO/ISO 分片和流控，也顺手实现了 GAP 和 LE 控制器策略，因此成为最大的单文件。
- **HAL**：`hci_transport`（H4/H5/USB/VHCI）、`btstack_control`（电源/睡眠）、`btstack_chipset`（厂商初始化脚本）、`btstack_uart_block`（UART 块设备）。移植工作基本就是实现这四个接口 + run loop。

一个容易忽略的耦合点：`hci_connection_t` 把 `sm_connection`、`att_connection`、`att_server`、`l2cap_state`、SCO/ISO 状态全部内嵌（`hci.h:522-774`）。好处是“一条连接一个上下文”，查表即得；代价是 HCI 层头文件反向依赖了 BLE/Classic 各层的类型，编译耦合重。

### 四、三个决定全局的设计

#### 4.1 单线程 run loop 与“下半部”

`btstack_run_loop_t` 是一张虚表（`btstack_run_loop.h:110-125`），核心只有四类能力：

1. **data source**：把 fd/handle 的 READ/WRITE/ERROR/POLL 事件映射成回调；
2. **单次定时器**：有序链表，插入 O(n)、取下一个 O(1)，用 `btstack_time_delta` 处理 32 位回绕（`btstack_run_loop.c:97-140`）；
3. **`execute_on_main_thread`**：跨线程投递回调；
4. **`poll_data_sources_from_irq`**：中断上下文只做“踢一下”，实际处理回主循环。

平台实现只填这张表：POSIX 用 `select()`（`platform/posix/btstack_run_loop_posix.c:160`），FreeRTOS/Zephyr 则把定时器和事件映射到 RTOS 原语。`btstack_run_loop_base.c` 已经是 8 行占位文件，实现并入了 `btstack_run_loop.c`。

协议层统一采用“状态变量 + 位标志 + 下半部”的写法：

- `hci_run()`（`hci.c:8484`）在每个入站包处理完、每次发送完成后被调用，按固定优先级推进：ACL 续片 → ISO 续片 → Host Number Of Completed Packets → Classic GAP → LE GAP → ISO 任务 → 待发命令。
- `l2cap_run()`（`l2cap.c:2462`）先发积压的信令响应，再逐个通道推进状态机。
- `sm_run()` 同理，由事件或定时器驱动。

这套模型的关键约束：**API 非线程安全**，只能在 run loop 线程或 BTstack 回调里调用（`port/esp32/main/main.c` 的注释写得很直白）。外部线程要发数据，必须用 `btstack_run_loop_execute_on_main_thread()` 把动作搬回主线程；中断里则注册 `DATA_SOURCE_CALLBACK_POLL` 数据源再调用 `poll_data_sources_from_irq()`。

还有一个细节体现了维护者的经验：**同步 transport 会引发深递归**。Zephyr/ESP32 的 VHCI 在 `send_packet()` 里立刻回调“发送完成”，上层收到后马上再发一包，栈深随控制器缓冲数成倍增长。项目用 ADR 记录了这个决策（`doc/adr/hci-synchronous-transport.md`），实现上在 `hci_send_acl_packet_fragments` 里判断 `can_send_packet_now == NULL`，把 `HCI_EVENT_TRANSPORT_PACKET_SENT` 丢到 `execute_on_main_thread` 延后触发（`hci.c:1020-1030`），从而把同步/异步两条路径的时序拉平。

#### 4.2 单 packet buffer + can-send-now

这是 BTstack 最“嵌入式”的地方：**整个 HCI 层只有一块发送缓冲**（`hci_stack->hci_packet_buffer`），命令和 ACL 数据共用。

发送一条 L2CAP 数据的完整路径：

1. `l2cap_send()` 检查 remote MTU、ACL 可用性（`l2cap.c:1658`）；
2. `hci_reserve_packet_buffer()` 把全局缓冲“占住”；
3. 把 payload 直接 `memcpy` 到 offset 8——前 8 字节留给 4 字节 ACL 头 + 4 字节 L2CAP 头（`l2cap.c:1682-1688`）；
4. `l2cap_send_prepared()` → `hci_send_acl_packet_buffer()`，按控制器 `Max ACL Packet Length`、LE DLE 的 `le_max_tx_octets`、`HCI_ACL_PAYLOAD_SIZE` 三者最小值分片，续片把 PB 标志改成 `01`，长度按 `HCI_ACL_CHUNK_SIZE_ALIGNMENT` 对齐；
5. transport 发完回 `HCI_EVENT_TRANSPORT_PACKET_SENT`，HCI 才释放缓冲，并触发 `hci_run()` 继续下一包（`hci.c:5261-5280`）。

因此应用侧必须配合 **can-send-now 协议**：先 `l2cap_request_can_send_now_event(cid)`，收到 `L2CAP_EVENT_CAN_SEND_NOW` 再 `l2cap_send()`。没等到就发，会拿到 `BTSTACK_ACL_BUFFERS_FULL`。同理，ATT 通知、RFCOMM、AVDTP 都有自己的 can-send-now 事件。

这套设计的收益是 RAM 恒定、无队列管理、时序可预测；代价是**单包在途**：吞吐上限约等于 `MTU / 往返时间`，多连接高并发时会互相阻塞。`hci_acl_reserve_packets()` 只能预留控制器的 ACL 槽位，突破不了 host 侧的单缓冲。EATT 增加了 ATT bearer 的并发度，但底层仍共享这一块缓冲。

#### 4.3 静态内存与编译期裁剪

`btstack_memory.c` 由 `tool/btstack_memory_generator.py` 生成，结构非常直白：

```c
static hci_connection_t hci_connection_storage[MAX_NR_HCI_CONNECTIONS];
static btstack_memory_pool_t hci_connection_pool;
```

- 每个 `MAX_NR_*` 对应一段静态数组 + 定长块池；`btstack_memory_*_get()` 取块时清零，耗尽返回 `NULL`。
- 只有定义 `HAVE_MALLOC` 才走堆。
- 链表是侵入式的：`btstack_linked_item_t` 必须是结构体第一个字段，插入/删除零分配；迭代器支持“删除当前元素后继续遍历”（`btstack_linked_list.h:157-186`）。
- 配置即内存预算：`MAX_NR_HCI_CONNECTIONS`、`MAX_NR_L2CAP_CHANNELS`、`MAX_NR_RFCOMM_CHANNELS`、`HCI_ACL_PAYLOAD_SIZE`、`NVM_NUM_DEVICE_DB_ENTRIES` 等直接决定 RAM；`ENABLE_*` 决定 ROM。

代价是“池大小靠估”。连接数配小了，表现为创建失败或错误码不直观；配大了，MCU 上直接吃掉几十 KB。工程上建议按“最大并发连接 × 每连接结构体 + GATT DB + 广播数据”估算，再留 20% 余量。

### 五、逐层剖析

#### 5.1 平台抽象：四个 driver 接口

| 接口 | 关键方法 | 职责 |
|---|---|---|
| `hci_transport_t` | `init` / `open` / `close` / `register_packet_handler` / `can_send_packet_now` / `send_packet` / `set_baudrate` / `reset_link` / `set_sco_config` | HCI 字节流的收发与流控 |
| `btstack_control_t` | `on` / `off` / `sleep` | 芯片电源、复位、休眠 |
| `btstack_chipset_t` | `init` / `next_command` / `set_baudrate_command` / `set_bd_addr_command` | 厂商私有初始化脚本（下载固件、改波特率、写 BD_ADDR） |
| `btstack_uart_block_t` | `open` / `close` / `set_baudrate` / `set_parity` / `set_flowcontrol` / `receive_block` / `send_block` | UART 块设备；上面可套 SLIP 与 eHCILL |

几个实现要点：

- **H4**：1 字节 packet type + HCI 包（事件 2 字节头、ACL 4 字节头），最简单；可选 `btstack_uart_slip_wrapper` 做 SLIP 转义，以及 TI 系芯片的 **eHCILL** 低功耗握手（`hci_transport_h4.c` 里独立的 `EHCILL_STATE_*` 状态机）。
- **H5（BCSP）**：不是简单封装，而是完整可靠链路——CRC、序号/ACK、超时重传（配置注释里滑窗默认为 1）、sleep 协商，状态为 `LINK_UNINITIALIZED / LINK_INITIALIZED / LINK_ACTIVE`（`hci_transport_h5.c:71,564`）。调试 H5 时先看 link state，再看包。
- **USB**：走 H2（`platform/libusb/hci_transport_h2_libusb.c`，对外头文件 `hci_transport_usb.h`），控制/批量端点传 HCI，SCO 走 isochronous 端点。
- **同步 transport**：`can_send_packet_now == NULL` 即视为同步实现（VHCI），发送完成事件由栈自己调度。
- 另有 `btstack_sco_transport_t`：SCO 不走 HCI、直接走 I2S/PCM 时使用，HFP 音频依赖它。

#### 5.2 HCI 层：一个文件里的四件事

`hci.c` 同时承担 HCI 驱动、GAP、控制器策略、连接管理，必须按状态机分块读，不能线性读。

**生命周期状态机**（`hci.c:5996` 的注释表）：

```
OFF → INITIALIZING → WORKING → HALTING → OFF
                  ↘ FALLING_ASLEEP → SLEEPING → INITIALIZING
```

![HCI 生命周期](diagrams/hci.svg)

**初始化序列**是精髓：`hci_initializing_run()`（`hci.c:2003`）用一个巨大的 fall-through `switch` 逐步推进，每一步先判断 `hci_command_supported()` / `hci_le_supported()` / `hci_classic_supported()`，不支持就 `break` 落到下一步。顺序大致是：

`Reset → Read Local Version → Read Buffer Size → Set Event Mask → Set Event Mask 2 → Write SSP Mode → Write Inquiry Mode → Write Secure Connections Host Support → Set Min Encryption Key Size → LE Read Buffer Size → LE Read Supported Features → LE Set Event Mask → ... → chipset init script → WORKING`

这种写法的优点是“一条命令一个 substate”，任何控制器差异都能用条件跳过；缺点是这个函数近千行，新增命令容易插错位置。调控制器兼容问题，基本都在这里下断点。

**命令与事件**：

- `hci_cmd.c` 定义 301 条命令模板，`hci_cmd_create_from_template()` 用类 printf 的 format 字符（`1/2/3/4` 定长、`H` 连接句柄、`B` BD_ADDR、`A` 31 字节广播数据、`V` 变长、`[...]` 数组）把 varargs 编码成 HCI 包（`hci_cmd.c:60-130`）。所以上层 API 是 `hci_send_cmd(&hci_le_set_advertising_data, len, data)`，不用手拼字节。
- 事件方向相反：`hci_event.c` 按 format 构造事件；`btstack_event.h` 由 `btstack_defines.h` 里的 `@format/@param/@array` 注解生成（文件头明确写着“不要手改”，生成器是 `tool/btstack_event_generator.py`）。19,769 行几乎全是 inline getter，既省 ROM 又保证偏移不错。
- 事件分发是单链表遍历（`hci.c:8876`）。SM 用 `hci_add_event_handler_for_security_manager()` 插到**队首**，确保加密状态先于应用更新；这也意味着应用 handler 里看到的 `conn->sm_connection` 已是最新。

**连接上下文**：`hci_connection_t` 一条连接一把梭（`hci.h:522-774`），包含地址、角色、链路密钥、LE 参数、`sm_connection`、`att_connection`、`att_server`、`l2cap_state`、SCO/ISO 状态。查找靠句柄/地址遍历链表，连接数不多时可以接受。

**流控**分三层：

1. 命令：`num_cmd_packets`，由 Command Complete / Command Status 更新，为 0 时不允许发命令；
2. ACL：`acl_packets_total_num` 与 `le_acl_packets_total_num` 分开统计，另有 `acl_packets_reserved` 给需要预留槽位的上层；
3. 可选 Controller-to-Host Flow Control：`Host Buffer Size` + `Host Number Of Completed Packets`。

**LE 控制器策略**也在这里：legacy 与 extended advertising sets、periodic advertising + PAST、whitelist、resolving list、DLE、PHY update、connection subrating、ISO 的 CIG/BIG。`hci_run_general_gap_le()`（`hci.c:6974`）是这些广播/扫描子状态机的总入口。

#### 5.3 L2CAP：六种通道与一个下半部

通道类型（`l2cap.h:128-135`）：

1. `CLASSIC`：Basic 或 ERTM；
2. `CONNECTIONLESS`：Classic 无连接；
3. `CHANNEL_CBM`：LE Credit Based；
4. `FIXED_LE`：ATT(0x04)、SM(0x06)；
5. `FIXED_CLASSIC`：BR/EDR SMP(0x07)；
6. `CHANNEL_ECBM`：Enhanced Credit Based，Classic + LE。

`l2cap_fixed_channel_t` 与 `l2cap_channel_t` **共享结构前缀**（item / channel_type / local_cid / packet_handler / waiting_for_can_send_now），所以“按 CID 找通道”一套代码通吃固定与动态通道，这是很务实的设计。

状态机用 `L2CAP_STATE_*` + `state_var` 位标志表达组合（收到/待发 CONF REQ/RSP、ERTM 协商、pending、incoming…），避免为每个组合建一个状态。信令解析只在 `l2cap_signaling.c`（164 行，做命令码/长度校验），业务处理全在 `l2cap.c`，每连接维护 `remote_sig_id/local_sig_id` 以支持延迟响应。

`l2cap_run()`（`l2cap.c:2462`）是下半部：先清积压的信令响应，再发 information request（Extended Features / Fixed Channels），然后逐通道推进 Basic/ERTM/CBM/ECBM，最后触发 can-send-now。

复杂模式的具体实现：

- **ERTM**：SAR 分片/重组、TxWindow、TxSeq/ReqSeq、SREJ、监控定时器与重传定时器、`tx_packets_state[]` 数组存每一帧状态；接收缓冲由 `l2cap_ertm_accept_connection()` 由应用传入。这是全栈最复杂的链路层逻辑，主要服务 AVRCP Browsing 等场景。
- **CBM/ECBM**：`credits_outgoing/incoming`、`local_mps/remote_mps`、SDU 重组到应用提供的 `receive_sdu_buffer`；`L2CAP_LE_AUTOMATIC_CREDITS (0xffff)` 表示自动给信用；ECBM 还支持一次创建多通道与重协商。
- **固定通道**：`l2cap_register_fixed_channel(handler, cid)`（`l2cap.c:5288`），ATT 和 SM 就是这样挂上去的。

接收侧 `l2cap_acl_handler()`（`l2cap.c:5267`）只做三件事：取连接句柄、按 Classic/LE 分流、调 `l2cap_run()`。真正的 CID 分发在 `l2cap_acl_classic_handler` / `l2cap_acl_le_handler` 里。

安全闸门也在 L2CAP：通道打开前按 `required_security_level` 等待加密/认证完成（`L2CAP_STATE_WAIT_INCOMING/OUTGOING_SECURITY_LEVEL_UPDATE`），所以 profile 层不用自己判断“现在能不能读”。

#### 5.4 ATT / GATT：打包数据库 + 双角色复用

**属性库是“序列化的二进制数组”**，不是结构体链表（`att_db_util.c:167` 注释）：

```
record = size(2) | flags(2) | handle(2) | uuid(2 或 16) | value(n)
db     = record... 00 00
```

- `size` 让遍历可以“跳记录”，`handle` 在构建时自增分配。
- `flags` 同时编码 ATT 属性（read/write/notify/indicate）与权限：读/写各 2 bit（开放、加密、认证、授权），再叠加 SC、最小密钥长度、UUID128、dynamic 等标志（`att_db.h:96-107`）。
- 生成方式两条：编译期用 `.gatt` 文件经 `tool/compile_gatt.py` 生成 `profile_data[]`（20 个示例、24 个 service 都这么做）；运行期用 `att_db_util_*` 动态拼（`HAVE_MALLOC` 或静态 `MAX_ATT_DB_SIZE`）。
- 查找是**线性扫描**：`att_find_handle()`（`att_db.c:199`）从 DB 头逐条比对 handle。几十到几百个属性没问题；OTS 这类大 DB 要注意热路径开销。

**服务端**：`att_server_init(db, read_cb, write_cb)`（`att_server.c:1424`）注册库与回调；`att_handle_request()`（`att_db.c:1418`）是唯一入口，覆盖 Find Information、Read By Type、Read、Read Blob、Read Multiple、Prepare/Execute Write、Write Command 等全部 ATT 操作。动态属性走 `att_read_callback` / `att_write_callback`，语义是“buffer 为 NULL 时只返回长度，否则拷贝并返回字节数”，天然支持长属性分段读；定义 `ENABLE_ATT_DELAYED_RESPONSE` 后可返回 `ATT_READ_RESPONSE_PENDING`，稍后用 `att_server_response_ready()` 续上。

每连接状态由 `att_connection_t`（MTU、加密密钥长度、authenticated/authorized/SC 标志）+ `att_server_t`（请求状态机、prepared write 事务队列、EATT bearer）组成。CCC 的持久化由 `att_is_persistent_ccc()` 识别出“这个 handle 该持久化”，实际存取交给应用（通常写进 `btstack_tlv_t`），重连时由应用或服务恢复订阅。BTstack 只提供识别与 TLV 抽象，不替应用做主。

**双角色复用**：`att_dispatch` 把同一个 ATT 固定通道上的 PDU 分给 client 或 server，并各自维护 can-send-now 与发送缓冲。没有它，GATT client 和 server 不能在同一条连接上共存。

**客户端**：`gatt_client` 每连接一个对象，内部有 `query_requests` 队列和 `write_without_response_requests` 队列，状态机 `P_W2_SEND_* → P_W4_*` 串行执行一次 ATT 事务（`gatt_client.c` 开头的枚举列了全部查询类型）。EATT 下按 bearer 增加并发。API 风格是“发起查询 + 回调收结果”，例如 `gatt_client_discover_primary_services()`（`gatt_client.c:2920`），结果以 `GATT_EVENT_*` 事件逐条推送，最后 `GATT_EVENT_QUERY_COMPLETE`。

**GATT DB Hash**（0x2B2A，Bluetooth 5.1 缓存特性）在构建数据库时增量做 AES-CMAC（`att_db_util.c:362` 起），避免运行时全库哈希。

#### 5.5 SM：一个枚举打通三种配对

安全管理的状态枚举在 `hci.h:337-465`，responder 与 initiator 各一套，再叠加 `SM_SC_*`（Secure Connections）与 `SM_BR_EDR_*`（经典 SSP）。所以“LE Legacy / LE SC / BR/EDR”不是三份代码，而是一张状态机表，按角色和特性分支。

阶段划分与代码里的注释一致：

- **PH1**：Pairing Feature Exchange，交换 IO Capability、AuthReq、密钥长度；
- **PH2**：Authentication and Encryption，两者合并。Legacy 走 Confirm/Random 与 c1 算 STK；SC 走 Public Key、Confirm、Random、DHKey，再算 f5(LTK)、f6(DHKey Check)、g2(数字比较)、h6/h7(跨传输密钥)，最后 Start Encryption；
- **PH3**：Transport Specific Key Distribution，把 LTK/EDIV/RAND、IRK、CSRK + counter 分发给对端并写入 bond DB；
- **PH4**：只用于已绑定设备的再次连接——响应 LTK Request、用已有 LTK 重新加密（`SM_INITIATOR_PH4_HAS_LTK`、`SM_RESPONDER_PH4_*`）。

关键实现特征是**密码学全异步**：`btstack_crypto` 把 AES-128、AES-CMAC、P-256 ECDH、CCM 封装成“提交操作 + context 回调”的形式，SM 侧对应 `SM_SC_W2_* / SM_SC_W4_*` 状态等待结果，不阻塞 run loop。软件实现（`ENABLE_SOFTWARE_AES128`、`ENABLE_MICRO_ECC_FOR_LE_SECURE_CONNECTIONS`）与硬件加速可切换。

存储分两套：LE 用 `le_device_db`（内存版或 TLV 版），保存 IRK、LTK+EDIV/RAND、CSRK+计数器；Classic 用 link key DB。两者都架在 `btstack_tlv_t` 抽象上（get/store/delete tag），flash 移植只需实现这三个方法。隐私功能（RPA、resolving list）由 `hci.c` 的列表管理 + SM 的 `IRK_LOOKUP_*` 状态共同完成。

#### 5.6 GAP 与广播

`gap.h` 是门面，实际都在 `hci.c`。广播数据用标准 AD 结构，配套 `ad_parser.c` 解析、`btstack_ltv_builder` 构造 LTV。两条路径：

- **Legacy**：`gap_advertisements_set_params()` → `gap_advertisements_set_data()` → `gap_advertisements_enable(1)`（`example/gatt_counter.c:139`）；
- **Extended**：`gap_extended_advertising_setup()` 传入调用者持有的 `le_advertising_set_t` 存储，返回 handle，之后按 handle 设置参数/数据/随机地址/启停，支持多广播集、周期广播与 PAST。

扫描、连接参数更新、PHY 更新、白名单、连接子速率（Connection Subrating） 等也都是薄封装，真正的状态机在 `hci_run_general_gap_le()` 里。

#### 5.7 经典蓝牙：协议多，但套路一致

| 模块 | 主要文件 | 关键机制 |
|---|---|---|
| SDP | `sdp_server.c` / `sdp_client.c` / `sdp_util.c` / `des_iterator.c` | 二进制 SDP 记录；DES 属性遍历；服务按 UUID 匹配 |
| RFCOMM | `rfcomm.c` | Multiplexer（SABM/UA）+ PN 协商 + DLC + credit 流控 + 多 DLC 聚合进 ACL |
| AVDTP/A2DP | `avdtp_*.c` / `a2dp_*.c` | SEP 发现、Get Capabilities、Set Config、Open/Start；媒体走独立 L2CAP 通道；SBC/AAC |
| AVRCP | `avrcp_*.c` | Controller/Target；Browsing 依赖 ERTM |
| HFP | `hfp.c` / `hfp_ag.c` / `hfp_hf.c` | SLC 建立、codec 协商、SCO/eSCO、mSBC 宽频 |
| BNEP | `bnep.c` | 以太网帧 over L2CAP，PAN |
| GOEP/OBEX | `goep_*.c` / `obex_*.c` | OPP、PBAP 等对象交换 |
| HID | `hid_host.c` / `hid_device.c` / `btstack_hid_parser.c` | 报告描述符解析、报告收发 |

RFCOMM 值得单独说一句：它实现了 multiplexer 的 SABM/UA 建链、PN 参数协商、DLC 的 credit 流控，以及把多个 DLC 的数据聚合到同一个 ACL 包发送（`rfcomm.c` 里的聚合逻辑）。这也是为什么经典蓝牙的吞吐比 BLE 好做——上层有真正的流控与聚合。

#### 5.8 Mesh 与 LE Audio

- **Mesh**：`adv_bearer` 与 `gatt_bearer` 两条承载，PB-ADV/PB-GATT 配网，`mesh_foundation`/`mesh_access` 分层，`mesh_crypto` 做 AES-CMAC 与网络/应用密钥派生；配置服务器 2,292 行，是 Mesh 里最大的单文件。
- **LE Audio**：`le_audio_base_builder/parser` 处理 BASE（BIG 的广播源描述），`broadcast_audio_uri_builder` 生成广播 URI，LC3 编解码有 Google 与 Fraunhofer 两套封装（`btstack_lc3_google.c` / `btstack_lc3plus_fraunhofer.c`），ISO 流由 `hci.c` 的 CIG/BIG 状态机管理。

这两块是可选大模块，编译开关一关就完全不进 ROM，示例默认也未必全开。

### 六、关键数据流

#### 6.1 发送路径

![发送路径](diagrams/tx.svg)

要点：`reserve → memcpy → prepared → 分片 → PACKET_SENT → 释放 → hci_run()`。应用看到的 `l2cap_send()` 是同步拷贝，函数返回后源数据可以释放；但全局缓冲要等到 `PACKET_SENT` 才解锁。

#### 6.2 接收与分发

![接收分发](diagrams/rx.svg)

要点：事件走 handler 链表（SM 在队首），ACL 走 CID 分发，固定通道 0x04/0x06 分别落到 ATT 与 SM，动态 CID 落到 RFCOMM/AVDTP/BNEP 等。所有上层回调都在同一个 run loop 线程里同步执行。

#### 6.3 配对路径

![配对阶段](diagrams/sm.svg)

要点：应用只看到 `SM_EVENT_*`（Pairing Complete、Identity Resolving、Numeric Comparison 等），中间的公钥交换、Confirm、DHKey、f5/f6 全在 `sm.c` 的状态机 + `btstack_crypto` 回调里完成。

### 七、内存、配置与裁剪

核心宏分三类：

1. **功能开关**：`ENABLE_CLASSIC`、`ENABLE_BLE`、`ENABLE_LE_SECURE_CONNECTIONS`、`ENABLE_L2CAP_ENHANCED_RETRANSMISSION_MODE`、`ENABLE_L2CAP_LE_CREDIT_BASED_FLOW_CONTROL_MODE`、`ENABLE_GATT_OVER_EATT`、`ENABLE_MESH`、`ENABLE_LE_AUDIO_*`。
2. **池容量**：`MAX_NR_HCI_CONNECTIONS`、`MAX_NR_L2CAP_CHANNELS`、`MAX_NR_L2CAP_SERVICES`、`MAX_NR_RFCOMM_CHANNELS`、`MAX_NR_ATT_SERVER_EATT_BEARERS`、`NVM_NUM_DEVICE_DB_ENTRIES`、`NVM_NUM_LINK_KEYS`。
3. **缓冲尺寸**：`HCI_ACL_PAYLOAD_SIZE`、`HCI_HOST_ACL_PACKET_LEN/NUM`、`MAX_ATT_DB_SIZE`。

两个容易踩的换算：

- `l2cap_max_mtu() = HCI_ACL_PAYLOAD_SIZE - 4`（L2CAP 头），所以想跑 512 字节 MTU，`HCI_ACL_PAYLOAD_SIZE` 至少要 516；想跑 1024，则要 1028。
- `HCI_ACL_PAYLOAD_SIZE` 同时决定 `hci_packet_buffer` 大小，是 RAM 里最显眼的一块。

典型配置可参考 ESP32 port（`port/esp32/components/btstack_config/include/btstack_config.h`）：Classic + BLE + Mesh 全开时 `HCI_ACL_PAYLOAD_SIZE = 1691 + 4`，16 个 bonding entry、16 个 link key，并显式打开 `ENABLE_ATT_DELAYED_RESPONSE`、`ENABLE_L2CAP_LE_CREDIT_BASED_FLOW_CONTROL_MODE`、`ENABLE_LE_SECURE_CONNECTIONS`、`ENABLE_MESH`。

### 八、构建、测试与工具链

- **构建**：`src/Makefile.inc` 按 feature 宏列源文件，CMake 负责 examples/tests/port；每个 port 提供 `btstack_config.h`、transport 实例、run loop 与 UART 实现，应用只写 `btstack_main()`。
- **生成器**（`tool/`）：`btstack_memory_generator.py` 生成内存池，`btstack_event_generator.py` 生成事件 getter 与文档，`compile_gatt.py` 生成属性库，`bluetooth_gatt.py`/`bluetooth_sdp.py` 生成常量，`python_binding.py` 生成 Python 绑定。
- **测试**：50 个测试目录，CppUTest 单测（`l2cap-cbm`、`security_manager_sc`、`att_db`、`gatt_client` 等），PTS 互操作脚本，`test/fuzz` 模糊测试，coverage 脚本。单测依赖 CppUTest（本机未装，故未执行）。
- **调试**：`hci_dump` 支持 btsnoop / PacketLogger / BlueZ 三种格式，嵌入式可输出到 stdout 或文件；配合 Wireshark 能直接看 HCI 层时序。日志级别用 `ENABLE_LOG_ERROR/INFO/DEBUG` 控制，`ENABLE_PRINTF_HEXDUMP` 打十六进制。

### 九、设计评价

**优点**

1. **资源可预测**：静态池 + 单缓冲，RAM 曲线是平的，没有堆碎片，适合长期运行的嵌入式设备。
2. **HAL 边界干净**：四个接口 + run loop，44 个 port 就是最好的证明；换芯片主要写 chipset 脚本，换板子主要写 UART/transport。
3. **协议覆盖罕见地全**：同一套代码里 Classic + BLE + Mesh + LE Audio，对双模产品很省事。
4. **单一真源 + 代码生成**：事件格式写在 `btstack_defines.h`，getter、文档、绑定全生成，偏移错位这类低级 bug 基本绝迹。
5. **可观测性好**：btsnoop + PTS + 单测 + 分级日志，定位协议问题时比裸调寄存器舒服得多。

**代价**

1. **单包在途限制吞吐**：持续大流量（音频/文件传输）需要仔细设计 MTU、连接间隔、DLE、EATT，否则很容易被 `BTSTACK_ACL_BUFFERS_FULL` 卡住。
2. **can-send-now 侵入应用**：每个发送点都要维护“待发队列 + 事件等待”，比阻塞式 API 啰嗦；写惯了 Linux BlueZ 的开发者会不适应。
3. **`hci.c` 巨石 + GAP 混入**：12k 行里既有 HCI 又有 GAP 还有控制器策略，`#ifdef` 组合多，阅读和裁剪都费劲。
4. **静态池调优靠经验**：池耗尽往往在压力测试时才暴露，错误码也不够直观。
5. **ERTM/ECBM 复杂度高**：实现完整，但维护成本高、使用者少，出问题时可参考的案例不多。
6. **许可证约束**：商业产品必须走 BlueKitchen 授权，不是“拿来做产品就免费”。

**适用/不适用**

- 适合：MCU/穿戴/音频/HDI/医疗/工业网关，需要 Classic + BLE 双模、资源受限、要求确定性。
- 不适合：需要持续几 Mbps 以上吞吐、强多线程模型、或希望复用 Zephyr/ESP-IDF 原生协议栈 API 的项目。

### 十、阅读与二次开发路线

建议按“一条最小链路”读，而不是从 `hci.c` 第一行开始：

| 步骤 | 入口 | 关注点 |
|---|---|---|
| 1 | `example/gatt_counter.c:107` | 初始化顺序：`l2cap_init → sm_init → att_server_init → 广播 → hci_power_control(ON)` |
| 2 | `btstack_run_loop.h:110` + `platform/posix/btstack_run_loop_posix.c:160` | 事件循环、定时器、数据源、跨线程投递 |
| 3 | `hci.c:5684 / 6008 / 2003 / 8484` | `hci_init` → 上电 → 初始化序列 → 运行调度 |
| 4 | `hci_cmd.c:60` + `hci.c:8076` | 命令模板与待发命令队列 |
| 5 | `l2cap.c:1028 / 2693 / 5267 / 2462 / 1658` | 初始化、建通道、收包、下半部、发送 |
| 6 | `ble/att_db.c:199 / 1418` + `ble/att_server.c:1424` | 属性库布局与请求处理 |
| 7 | `ble/gatt_client.c:2920` | 客户端查询状态机 |
| 8 | `ble/sm.c:5220` + `hci.h:337-465` | 配对状态机与密钥流程 |
| 9 | `classic/rfcomm.c` / `classic/sdp_server.c` | 经典 profile 的通用范式 |
| 10 | `port/esp32/components/btstack/btstack_port_esp32.c:167` | 移植模板（run loop 选择、hci_init、UART/VHCI） |

**二次开发的四类工作**

1. **加 GATT 服务**：写 `.gatt` → `compile_gatt.py` 生成 `profile_data[]`（或运行时 `att_db_util_*`）→ `att_server_init` → 在 `att_read/write_callback` 里按 handle 处理 → 需要通知时走 `att_server_request_can_send_now_event` + `att_server_notify`。
2. **加 transport**：实现 `hci_transport_t` 的 6 个方法，定义自己的 `hci_transport_config_*`，在 `hci_init()` 传入；异步实现要提供 `can_send_packet_now` 并在发送完成后回调 `HCI_EVENT_TRANSPORT_PACKET_SENT`。
3. **加 chipset**：实现 `next_command()` 状态机，返回 `BTSTACK_CHIPSET_VALID_COMMAND` / `VALID_COMMAND_WITHOUT_EVENT` / `DONE`；波特率、BD_ADDR 用现成回调。
4. **加 profile**：仿 `gatt-service` 的“注册服务 + 回调 + 状态机”结构；经典 profile 则挂在 RFCOMM/L2CAP 上，参照 HFP 的 SLC 状态机写法。

### 十一、常见坑

1. **在 packet handler 里阻塞/睡眠**：整个栈停摆，看门狗直接复位。
2. **没等 `CAN_SEND_NOW` 就发**：返回 `BTSTACK_ACL_BUFFERS_FULL`，数据不会自动排队。
3. **误以为 `l2cap_send` 会入队**：它是同步占用全局缓冲；`send_prepared` 之后到 `PACKET_SENT` 之前不能再发。
4. **多连接高并发**：共享单缓冲，连接之间会互相饿死；要么控制发送节奏，要么上 EATT/多控制器。
5. **改 `.gatt` 顺序**：handle 在构建期分配，插入服务会改变后续 handle；已缓存的服务/CCC 可能错位，需要 DB Hash 或服务变更通知。
6. **CCC 未持久化**：重连后订阅丢失，表现为“通知突然不来”。
7. **池配太小**：连接/通道创建失败，错误码不直观；建议压力测试时打印池使用峰值。
8. **混淆两套事件编号**：HCI 事件是控制器原生码，BTstack 自有事件从 `0x60` 起（`BTSTACK_EVENT_STATE`），不要用同一套 switch 硬套。
9. **同步 transport 深递归**：VHCI 下若在发送完成回调里立刻再发，栈会爆；用官方 ADR 的 `execute_on_main_thread` 方案。
10. **许可证**：商业项目直接集成前先确认 BlueKitchen 授权，避免法务风险。

### 附录 A：关键 API 速查

| 层 | API | 作用 |
|---|---|---|
| 生命周期 | `hci_init()` / `hci_power_control()` | 绑定 transport、上下电 |
| 连接 | `gap_connect()` / `gap_disconnect()` / `gap_advertisements_*` | 经典/BLE 连接与广播 |
| L2CAP | `l2cap_create_channel()` / `l2cap_register_service()` / `l2cap_send()` | 动态通道与服务注册 |
| L2CAP LE | `l2cap_cbm_*` / `l2cap_ecbm_*` | 信用制通道 |
| ATT 服务端 | `att_server_init()` / `att_server_notify()` / `att_server_indicate()` | 属性库与通知 |
| GATT 客户端 | `gatt_client_discover_*` / `gatt_client_read_*` / `gatt_client_write_*` | 远程服务发现与读写 |
| 安全 | `sm_init()` / `gap_request_security_level()` / `sm_set_io_capabilities()` | 配对与安全等级 |
| 经典 | `sdp_register_service()` / `rfcomm_create_channel()` / `avdtp_*` / `hfp_*` | SDP/RFCOMM/音频/HFP |

### 附录 B：术语

- **GAP**：Generic Access Profile，广播/扫描/连接/安全模式的门面。
- **ATT/GATT**：属性协议与通用属性规范；ATT 是 PDU 层，GATT 是服务/特征的组织方式。
- **SM**：Security Manager，LE 配对与密钥分发；同时兼容 BR/EDR SSP。
- **L2CAP**：逻辑链路控制与适配协议，负责多路复用、分片重组、流控。
- **ERTM**：Enhanced Retransmission Mode，带重传的可靠 L2CAP 模式。
- **CBM/ECBM**：LE Credit Based Mode / Enhanced Credit Based Mode，信用制流控。
- **ISO/CIG/BIG**：LE 同步等时通道、连接式等时组、广播式等时组，LE Audio 的承载。
- **PAST**：Periodic Advertising Sync Transfer，周期广播同步转移。
- **DLE**：Data Length Extension，LE 数据长度扩展。

## wireshark抓包

在 Ubuntu 上搭建 nRF52840 Sniffer，核心流程和 Arch Linux 类似，但**权限和用户组的配置是 Ubuntu 下最关键、也最容易出错的一步**。只要把用户组和 udev 规则设置好，后续的固件烧录和 extcap 插件配置就会顺畅很多。

---

### 📦 第一步：安装 Wireshark 与配置用户权限

这是 Ubuntu 环境下的重中之重，直接决定了 Wireshark 能否识别并使用 Sniffer 设备。

**1. 安装 Wireshark 并允许非 root 抓包**

建议通过官方 PPA 安装最新稳定版。安装过程中，当系统询问“**Should non-superusers be able to capture packets?**”时，务必选择 **`Yes`**。这会将普通用户自动加入 `wireshark` 用户组，获得抓包权限。

```bash
sudo add-apt-repository ppa:wireshark-dev/stable
sudo apt update
sudo apt install wireshark
```

**2. 将用户加入必要的用户组**

除了 `wireshark` 组，Sniffer 作为串行设备，还需要访问 `/dev/ttyACM*` 的权限，这通常由 `dialout` 组管理。

```bash
# 将当前用户加入 wireshark 和 dialout 组
sudo usermod -a -G wireshark $USER
sudo usermod -a -G dialout $USER
```
**关键**：执行上述命令后，必须**完全注销并重新登录，或重启系统**，用户组的变更才会生效。

**3. 应用 udev 规则（可选但推荐）**

如果重新登录后仍出现权限问题（例如 Wireshark 提示无法打开设备），可以安装 Nordic 官方的 udev 规则，确保设备节点被正确识别。

```bash
# 从 Nordic 官方仓库获取规则文件
git clone https://github.com/NordicSemiconductor/nrf-udev.git
sudo cp nrf-udev/nrf-udev_1.0.1-all/lib/udev/rules.d/*.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules && sudo udevadm trigger
```
这能帮助系统在插入 Dongle 时，自动设置正确的设备权限。

---

### 💾 第二步：烧录 Sniffer 固件

Ubuntu 下推荐使用 Nordic 官方的 **`nrfutil`** 工具链来烧录，过程清晰且与后续的 extcap 插件管理能保持一致。

**1. 安装 nrfutil**
```bash
# 下载 Nordic 官方的 nrfutil 二进制文件
wget https://developer.nordicsemi.com/.pc-tools/nrfutil/x64-linux/nrfutil
chmod +x nrfutil
sudo mv nrfutil /usr/local/bin/
```

**2. 安装 `device` 子命令并烧录**
```bash
nrfutil install device
```
让 nRF52840 Dongle 进入 **DFU Bootloader 模式**（按住按钮插入 USB，或按 RESET 键直到 LED 呈红色脉冲）。然后执行烧录。注意，需要的是 **`.hex` 文件**，而不是 `.zip` 或 `.bin`。

```bash
nrfutil device program --firmware sniffer_nrf52840dongle_nrf52840_*.hex
```
如果同时连接了多个 Nordic 设备，可以用 `--serial-number` 参数指定 bootloader 模式下的串口。

---

### ⚙️ 第三步：配置 Wireshark 的 extcap 插件

nRF Sniffer 通过 extcap 插件集成到 Wireshark。推荐使用 `nrfutil` 自动管理，以避免手动复制文件时可能出现的路径问题。

**1. 安装 ble-sniffer 插件**
```bash
nrfutil install ble-sniffer
```

**2. 运行 bootstrap 配置 extcap**

这是将插件链接到 Wireshark 的关键一步。在 Ubuntu 上，建议显式指定**个人 extcap 目录**，以避免权限问题。

```bash
# 确保个人 extcap 目录存在
mkdir -p ~/.local/lib/wireshark/extcap

# 运行 bootstrap 并指定目录
nrfutil ble-sniffer bootstrap --extcap-dir ~/.local/lib/wireshark/extcap
```
`bootstrap` 命令会生成必要的 shim 文件（如 `nrfutil-ble-sniffer-shim`）到指定目录，Wireshark 在启动时会扫描该路径。

---

### ✅ 验证与抓包

配置完成后，可以通过命令行快速验证 extcap 接口是否已被系统识别。

```bash
tshark -D | grep -i sniffer
```
如果配置正确，应该能看到 **“nRF Sniffer for Bluetooth LE”** 相关的接口

