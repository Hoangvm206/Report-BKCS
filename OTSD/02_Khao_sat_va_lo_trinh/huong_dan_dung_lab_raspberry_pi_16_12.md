# Cẩm nang dựng Lab OT trên Raspberry Pi tại trung tâm (Sáng thứ Tư 16/12)

> [!IMPORTANT]
> **Mục tiêu duy nhất của buổi sáng mai:** Dựng một mạng OT thật tối giản gồm **2 Raspberry Pi + 1 OPNsense (OTSA) + 1 Caldera**, bắn 1 chuỗi tấn công ngắn để **Suricata trên OPNsense bắt được & gắn tag MITRE → đẩy về Wazuh (`10.30.20.25`) → giao diện `otsd-graph` tự vẽ đồ thị kết nối và chuỗi tấn công**.

---

## 1. Hiểu nhanh: Tại sao bắt buộc phải tách `LAN1` và `LAN2`?

Hãy tưởng tượng **OPNsense (OTSA)** giống như **cổng bảo vệ có gắn camera (Suricata)** nằm giữa 2 phòng riêng biệt:

- **Cách cũ (chung 1 mạng — giống lab Docker trước đây):**
  HMI và PLC ở chung một phòng (`172.30.50.0/24`). Kẻ tấn công từ HMI đi thẳng sang PLC qua switch/bridge nội bộ, **không hề đi qua cổng bảo vệ OPNsense**. Kết quả:
  - Camera **Suricata không nhìn thấy gói Modbus** (trừ khi phải cấu hình Port Mirror/SPAN rất rắc rối hoặc ép NAT).
  - Hệ thống `otsd-graph` không thấy được hành vi **nhảy từ vùng này sang vùng khác (`3.1 Pivot`)** vì cả hai máy cùng 1 dải `/24`.

- **Cách mới tại trung tâm (tách 2 cổng `LAN1` và `LAN2` trên OPNsense):**
  `LAN1` là **Phòng Điều hành (HMI + Caldera)**, `LAN2` là **Phòng Máy móc (OpenPLC)**. Muốn từ `LAN1` sang `LAN2`, **100% gói tin bắt buộc phải đi xuyên qua OPNsense**.

```mermaid
flowchart LR
  subgraph LAN1["LAN1 - Vùng HMI / Vận hành (192.168.10.0/24)"]
    CAL["Caldera Server (192.168.10.30)"]
    HMI["Pi 2 - HMI FUXA (192.168.10.20)"]
  end

  subgraph OTSA["OPNsense / OTSA (Cổng kiểm soát giữa 2 vùng)"]
    FW["Firewall + Suricata IDS/IPS"]
    L1["Card LAN1 (192.168.10.1)"]
    L2["Card LAN2 (192.168.20.1)"]
    WAN["Card WAN (10.30.20.x)"]
    L1 --- FW --- L2
    FW --- WAN
  end

  subgraph LAN2["LAN2 - Vùng Thiết bị OT (192.168.20.0/24)"]
    PLC["Pi 1 - OpenPLC :502 (192.168.20.10)"]
  end

  WAZ["Wazuh Manager & Indexer (10.30.20.25)"]

  CAL -->|"1. Dò quét & SSH vào HMI"| HMI
  HMI -->|"2. Gọi Modbus :502"| L1
  L2 -->|"3. Đi qua Suricata sang PLC"| PLC
  WAN -->|"4. Đẩy log pf + Suricata eve.json"| WAZ
```

**Lợi ích ngay lập tức cho đồ án của bạn:**
1. **Không cần switch cấu hình Mirror/SPAN phức tạp** — OPNsense tự làm cầu định tuyến nên Suricata thấy sạch mọi gói tin.
2. **Thấy rõ bước `3.1 Pivot` (`LAN1 → LAN2`)** trên `Sơ đồ trạng thái` và bảng `Diễn biến` (tính năng B3 vừa code xong).
3. **Cấu hình hoàn toàn tự động:** OPNsense gửi telemetry giao diện `LAN1`/`LAN2` + 2 con Pi gắn nhãn `ot.role` → `otsd-graph` tự nhận ra 2 phân vùng và tự gắn vai trò HMI/PLC.

---

## 2. Việc cần chuẩn bị NGAY TỐI NAY (trước khi lên trung tâm)

Làm gọn 4 việc này ở nhà để sáng mai lên trung tâm không bị đứng chờ mạng hay thiếu thông tin:

### Việc 1 — Nhắn hỏi anh Đồng 2 câu ngắn gọn
1. *"Anh gửi lại giúp em link GitHub tập luật Suricata OT/MITRE với ạ."*
2. *"Trong tập luật đó, tag MITRE nằm ở trường `metadata` là `mitre_technique_id` hay tên trường nào khác ạ?"*

### Việc 2 — Kiểm tra nhanh trên Wazuh trung tâm (`10.30.20.25`)
- Mở giao diện Discover của `.25`, lọc thử trong 7–30 ngày:
  ```text
  rule.groups:suricata
  ```
- **Nếu đã có log:** Tốt, nghĩa là Manager `.25` đã bật sẵn decoder/rule cho Suricata. Mở 1 bản ghi lên xem tên trường `data.alert.signature` và `rule.mitre.id`.
- **Nếu chưa có log nào:** Ghi chú lại — mai chỉ cần kiểm tra file `/var/ossec/etc/ossec.conf` trên OTSA đã trỏ `<localfile>` tới `/var/log/suricata/eve.json` chưa.

### Việc 3 — Tải sẵn bộ cài vào laptop/USB (phòng Wi-Fi trung tâm chậm)
- [ ] **Raspberry Pi Imager** (cài sẵn trên laptop) + file ảnh **Raspberry Pi OS Lite (64-bit)** (nếu Pi 3/4/5) hoặc **Ubuntu Server 22.04 ARM64**.
- [ ] **Wazuh Agent `4.14.9`** bản ARM64 (`.deb`): tải sẵn từ trang releases của Wazuh hoặc cài trực tiếp bằng `apt` nếu trung tâm có mạng.
- [ ] **Caldera** (trên laptop bạn đã có sẵn bản chạy được kèm plugin `sandcat` và `modbus` — sáng mai có thể dùng luôn laptop của bạn cắm dây LAN vào `LAN1` làm máy Caldera, khỏi phải cài lại!).
- [ ] Mang theo: **laptop + sạc + đầu đọc thẻ nhớ microSD** (để nạp OS cho Pi nếu thẻ nhớ ở trung tâm chưa có OS) + **cáp mạng LAN (nếu có)**.

### Việc 4 — Bảng IP mẫu mang theo (có thể chỉnh theo dải trung tâm)

| Thiết bị | Vùng mạng | IP tĩnh dự kiến | Gateway | Dịch vụ / Vai trò |
|---|---|---|---|---|
| **OPNsense (OTSA)** | WAN | `10.30.20.x` (DHCP/tĩnh trung tâm) | GW trung tâm | Đẩy log về `10.30.20.25` |
| **OPNsense (OTSA)** | **LAN1** | `192.168.10.1/24` | — | Cổng nối vùng HMI + Caldera |
| **OPNsense (OTSA)** | **LAN2** | `192.168.20.1/24` | — | Cổng nối vùng PLC |
| **Pi 2 — HMI** | **LAN1** | `192.168.10.20/24` | `192.168.10.1` | FUXA HMI (`:1881`), SSH (`:22`), Wazuh Agent |
| **Caldera Server** *(laptop)* | **LAN1** | `192.168.10.30/24` | `192.168.10.1` | Caldera UI (`:8888`) tấn công HMI → PLC |
| **Pi 1 — OpenPLC** | **LAN2** | `192.168.20.10/24` | `192.168.20.1` | OpenPLC Web (`:8080`), **Modbus/TCP (`:502`)**, Wazuh Agent |

---

## 3. Cắm dây vật lý & "Đặt máy Caldera vào LAN1" là làm như nào?

Nhiều bạn đọc sơ đồ hay bị bỡ ngỡ đoạn *"đặt Caldera vào LAN1"*. Thực chất chỉ gồm **2 việc: cắm dây + đặt IP tĩnh**.

### 3.1. Cắm dây mạng vật lý tại bàn lab
Trên hộp/máy **OPNsense (OTSA)** sẽ có ít nhất **3 cổng mạng**: `WAN`, `LAN1`, `LAN2`.

```text
                       [Mạng trung tâm 10.30.20.x (có Wazuh .25)]
                                         │
                                  (cắm vào cổng WAN)
                                ┌────────▼────────┐
                                │ OPNsense (OTSA) │
                                └────┬───────┬────┘
                     (cổng LAN1)     │       │     (cổng LAN2)
                                     ▼       ▼
                            [Switch nhỏ]    (cắm thẳng dây LAN, hoặc qua switch 2)
                             ┌────┴────┐                │
                             ▼         ▼                ▼
                      [Pi 2: HMI]  [Laptop:        [Pi 1: OpenPLC]
                                    Caldera]
```

- **Nhánh `LAN1`:** Cắm 1 dây từ cổng `LAN1` của OPNsense vào một cục **Switch nhỏ** (4–8 cổng). Sau đó cắm **Pi 2 (HMI)** và **Laptop chạy Caldera** vào cùng cục switch đó. *(Nếu OPNsense có sẵn nhiều cổng hoặc trung tâm dùng VLAN/switch riêng thì nhờ thầy/anh Đồng chỉ đúng 2 lỗ mạng thuộc `LAN1` và 1 lỗ thuộc `LAN2`).*
- **Nhánh `LAN2`:** Cắm dây từ cổng `LAN2` của OPNsense nối thẳng vào cổng mạng của **Pi 1 (OpenPLC)**.

### 3.2. Cách đặt IP cho Laptop (máy Caldera) vào `LAN1`
Sau khi cắm dây mạng từ Laptop vào switch của `LAN1`:
1. Trên **Windows**: mở **Settings → Network & Internet → Ethernet** → mục **IP assignment** bấm **Edit** → chọn **Manual** → bật **IPv4**:
   - **IP address:** `192.168.10.30`
   - **Subnet mask:** `255.255.255.0`
   - **Gateway:** `192.168.10.1`
   - Bấm **Save**.
2. Mở PowerShell trên laptop, test xem đã vào đúng `LAN1` chưa:
   ```powershell
   ping 192.168.10.1   # ping tới cổng LAN1 của OPNsense
   ping 192.168.10.20  # ping tới Pi 2 (HMI)
   ```
   Cả hai đều có `Reply from ...` là **Laptop đã nằm trong `LAN1`**!
   *(Lưu ý: nếu chạy Caldera trong **WSL** trên laptop Windows, bật `netsh interface portproxy` hoặc tốt nhất chạy Caldera trực tiếp trên Ubuntu/VM có card mạng bridge vào cổng Ethernet để Pi 2 gọi thẳng được `http://192.168.10.30:8888`)*.

---

## 4. Lộ trình thực hiện SÁNG MAI (cầm tay chỉ việc từng máy, từng lệnh)

> [!TIP]
> **Ghi nhớ cách mở & lưu file ở 2 hệ điều hành khác nhau:**
> - **Trên Raspberry Pi (Linux):** dùng `sudo nano <đường_dẫn_file>`. Sửa xong bấm **`Ctrl + O`** → **`Enter`** (để lưu) → **`Ctrl + X`** (để thoát).
> - **Trên OPNsense (FreeBSD):** không có sẵn `nano`, dùng lệnh **`ee <đường_dẫn_file>`** (rất dễ dùng). Sửa xong bấm **`Esc`** → chọn **`a) leave editor`** → chọn **`a) save changes`**. Hoặc đơn giản hơn là dùng lệnh `cat << 'EOF'` (có sẵn bên dưới để copy-paste).

---

### Chặng 1 — Cài 2 con Raspberry Pi (khoảng 30–45 phút)

#### 1A. Đứng trên **Pi 1 — OpenPLC** (`192.168.20.10`, cắm ở `LAN2`)
*Cách vào:* cắm màn hình/bàn phím vào Pi 1, hoặc từ máy khác SSH vào (`ssh pi@192.168.20.10`).

1. **Đặt IP tĩnh cho Pi 1** (nếu trung tâm chưa cấp sẵn qua DHCP tĩnh):
   ```bash
   # Xem tên kết nối mạng (thường là "Wired connection 1")
   nmcli con show
   sudo nmcli con mod "Wired connection 1" ipv4.addresses 192.168.20.10/24 ipv4.gateway 192.168.20.1 ipv4.dns 8.8.8.8 ipv4.method manual
   sudo nmcli con up "Wired connection 1"
   ```
2. **Cài OpenPLC Runtime:**
   ```bash
   sudo apt update && sudo apt install -y git
   git clone https://github.com/thiagoralves/OpenPLC_v3.git
   cd OpenPLC_v3
   ./install.sh linux
   ```
   *(Chọn `./install.sh linux` để chạy Modbus/TCP thuần phần mềm, không cần dây GPIO thật).*
3. **Bật OpenPLC & mở cổng Modbus 502:**
   - Mở trình duyệt vào `http://192.168.20.10:8080` (user/pass mặc định: `openplc` / `openplc`).
   - Vào **Programs** → chọn chương trình mẫu (vd `Blank Program`) → bấm **Start PLC**.
   - Vào **Settings** → kiểm tra mục **Modbus Server (Port 502)** đang **Enabled**.
4. **Kiểm tra cổng 502 đã mở:**
   ```bash
   ss -tlnp | grep 502
   ```

#### 1B. Đứng trên **Pi 2 — HMI FUXA** (`192.168.10.20`, cắm ở `LAN1`)
*Cách vào:* từ laptop (đã ở `LAN1`) SSH vào `ssh pi@192.168.10.20`.

1. **Đặt IP tĩnh cho Pi 2** (`192.168.10.20`, Gateway `192.168.10.1`):
   ```bash
   sudo nmcli con mod "Wired connection 1" ipv4.addresses 192.168.10.20/24 ipv4.gateway 192.168.10.1 ipv4.dns 8.8.8.8 ipv4.method manual
   sudo nmcli con up "Wired connection 1"
   ```
2. **Cài FUXA HMI** (chọn 1 trong 2 cách):
   ```bash
   # Cách 1 (nếu Pi có sẵn Docker):
   docker run -d --name fuxa --restart unless-stopped -p 1881:1881 frangoteam/fuxa:latest

   # Cách 2 (dùng Node.js 18+ nếu không có Docker):
   sudo npm install -g @frangoteam/fuxa
   fuxa
   ```
3. Mở trình duyệt trên laptop vào `http://192.168.10.20:1881` → vào **Connections** → bấm `+` thêm thiết bị **ModbusTCP** trỏ tới `192.168.20.10`, port `502`, polling `1000 ms`, thêm 1–2 tag thanh ghi/coil (địa chỉ `0`, `1`).

---

### Chặng 2 — Cấu hình OPNsense (OTSA) + Suricata + `eve.json` (khoảng 30 phút)

#### 2A. Vào **Web UI OPNsense** (`https://192.168.10.1` hoặc IP WAN của OPNsense)
1. **Gán 2 cổng LAN:** vào **Interfaces → Assignments** → gán 2 card thành `LAN1` (`192.168.10.1/24`) và `LAN2` (`192.168.20.1/24`) → vào từng interface tích **Enable Interface** → **Save & Apply**.
2. **Mở luật Firewall:**
   - Vào **Firewall → Rules → LAN1** → bấm **+** (Add):
     - Action: `Pass` · Protocol: `TCP` · Source: `LAN1 net` · Destination: `LAN2 net` · Destination port: `502`
     - **Tích vào ô `Log` (`Log packets that are handled by this rule`)** để ghi log cho `otsd-graph`.
     - Thêm 1 luật `Pass` cho `LAN1 net` → `10.30.20.25` cổng `1514–1515` (TCP) để Wazuh Agent trên Pi 2 gửi log về `.25`.
   - Vào **Firewall → Rules → LAN2**: thêm luật `Pass` cho `LAN2 net` → `10.30.20.25` cổng `1514–1515` (TCP) cho Wazuh Agent trên Pi 1.
   - Bấm **Apply Changes**.
3. **Test thông mạng ngay:** đứng trên **Pi 2** gõ:
   ```bash
   nc -zv 192.168.20.10 502
   ```
   Thấy `succeeded` và đèn PLC trên FUXA chuyển **xanh** là thông!
4. **Bật Suricata trên Web UI OPNsense:**
   - Vào **Services → Intrusion Detection → Administration**:
     - Tích **Enabled**.
     - **IPS mode:** giai đoạn đầu **BỎ TÍCH** (chạy chế độ IDS để bắt log mà không chặn mất gói).
     - **Interfaces:** chọn cả **`LAN1`** và **`LAN2`**.
     - Bấm **Apply**.
   - Vào **Services → Intrusion Detection → Download** (hoặc tab Rules): nạp link/bộ luật Suricata anh Đồng gửi và bấm **Download & Update Rules**.

#### 2B. Cách vào **Shell của OPNsense** để mở file `.yaml`, đọc `eve.json`, sửa `ossec.conf`
Có **2 cách vào Shell OPNsense**:
- **Cách 1 (SSH từ laptop):** bật SSH trong Web UI OPNsense (**System → Settings → Administration → Enable Secure Shell + Permit root user login**), rồi trên laptop gõ:
  ```powershell
  ssh root@192.168.10.1
  ```
- **Cách 2 (Trực tiếp màn hình OPNsense):** đăng nhập `root` trực tiếp trên máy OPNsense.

Sau khi đăng nhập, OPNsense hiện menu đánh số `0) Logout ... 8) Shell`. **Gõ số `8` rồi bấm `Enter`** để vào dòng lệnh `#` của OPNsense!

Từ dấu nhắc `#` của OPNsense, làm lần lượt 3 việc sau:

1. **Mở / tạo file YAML bật parser Modbus cho Suricata:**
   - Xem cấu hình gốc nằm ở đâu:
     ```sh
     ls -la /usr/local/etc/suricata/
     grep -n -A 6 "modbus:" /usr/local/etc/suricata/suricata.yaml
     ```
   - Nếu thấy `enabled: no` (hoặc muốn bật chắc chắn mà không sợ Web UI ghi đè), tạo file cấu hình phụ bằng lệnh copy-paste này (không cần mở trình soạn thảo):
     ```sh
     mkdir -p /usr/local/etc/suricata/conf.d
     cat << 'EOF' > /usr/local/etc/suricata/conf.d/otsa-ot.yaml
     %YAML 1.1
     ---
     app-layer:
       protocols:
         modbus:
           enabled: yes
           detection-enabled: yes
     EOF
     ```
   - Nếu muốn tự mở file YAML lên xem/sửa bằng tay:
     ```sh
     ee /usr/local/etc/suricata/suricata.yaml
     ```
     *(Sửa xong bấm `Esc` → `a` → `a` để lưu và thoát).*
   - Nếu anh Đồng gửi file `.rules` riêng (chưa nạp qua Web UI), copy vào `/usr/local/etc/suricata/opnsense.rules/` rồi khởi động lại Suricata:
     ```sh
     configctl ids restart
     ```

2. **Đọc trực tiếp file `eve.json` trên Shell OPNsense để kiểm tra Suricata có bắt được không:**
   ```sh
   # Xem log eve.json chảy realtime (Ctrl+C để dừng)
   tail -f /var/log/suricata/eve.json

   # Chỉ lọc các dòng alert hoặc modbus cho đỡ rối mắt
   tail -f /var/log/suricata/eve.json | grep -E '"event_type":"alert"|"modbus"'
   ```
   Cho FUXA (Pi 2) đọc/ghi PLC (Pi 1) — nếu thấy dòng JSON có `"event_type":"alert"` và `"signature":"..."` chạy ra trên màn hình là **Suricata đã bắt trúng**!

3. **Mở file `ossec.conf` TRÊN OPNSENSE để đẩy `eve.json` về Wazuh (`.25`):**
   - Kiểm tra xem `ossec.conf` của OPNsense đã có dòng đọc `eve.json` chưa:
     ```sh
     grep -n -C 3 "eve.json" /var/ossec/etc/ossec.conf
     ```
   - Nếu **chưa thấy gì**, mở file bằng `ee`:
     ```sh
     ee /var/ossec/etc/ossec.conf
     ```
     Kéo xuống gần cuối (ngay phía trên dòng `</ossec_config>`), chèn đoạn sau rồi bấm `Esc` → `a` → `a` để lưu:
     ```xml
     <localfile>
       <log_format>json</log_format>
       <location>/var/log/suricata/eve.json</location>
     </localfile>
     ```
   - Khởi động lại Wazuh Agent trên OPNsense và kiểm tra log kết nối:
     ```sh
     service wazuh-agent restart
     tail -n 20 /var/ossec/logs/ossec.log
     ```
   - Mở trình duyệt vào **Wazuh `.25` → Discover** gõ `rule.groups:suricata` → xác nhận alert đã lên giao diện `.25` kèm `data.alert.signature` và tag MITRE.

---

### Chặng 3 — Cài Wazuh Agent `4.14.9` & mở `ossec.conf` TRÊN 2 CON PI (khoảng 15 phút)

> [!NOTE]
> Phân biệt rõ: ở Chặng 2B ta sửa `ossec.conf` **trên OPNsense** để đọc `eve.json`. Còn ở Chặng 3 ta sửa `ossec.conf` **trên Pi 1 và Pi 2** để gắn nhãn vai trò (`ot.role`).

Chạy lần lượt trên **Pi 1** (`pi-plc-l1`) và **Pi 2** (`pi-hmi-l2`):

1. **Cài Wazuh Agent `4.14.9`:**
   ```bash
   curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo gpg --no-default-keyring --keyring /usr/share/keyrings/wazuh.gpg --import
   echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" | sudo tee /etc/apt/sources.list.d/wazuh.list
   sudo apt update
   # Trên Pi 1 dùng pi-plc-l1; trên Pi 2 đổi thành pi-hmi-l2
   sudo WAZUH_MANAGER="10.30.20.25" WAZUH_AGENT_NAME="pi-plc-l1" apt install -y wazuh-agent=4.14.9-1
   ```
2. **Mở file `ossec.conf` trên Pi bằng `nano`:**
   ```bash
   sudo nano /var/ossec/etc/ossec.conf
   ```
   Kéo xuống ngay phía trên dòng `</ossec_config>` ở cuối file, dán đoạn tương ứng:
   - **Trên Pi 1 (OpenPLC):**
     ```xml
     <labels>
       <label key="ot.role">plc</label>
       <label key="ot.purdue">1</label>
     </labels>
     ```
   - **Trên Pi 2 (HMI):**
     ```xml
     <labels>
       <label key="ot.role">hmi</label>
       <label key="ot.purdue">2</label>
     </labels>
     ```
   Bấm **`Ctrl + O`** → **`Enter`** → **`Ctrl + X`** để lưu và thoát.
3. **Bật agent và kiểm tra:**
   ```bash
   sudo systemctl enable --now wazuh-agent
   sudo systemctl status wazuh-agent
   ```
   Mở Wazuh `.25` → **Endpoints Summary** thấy `pi-plc-l1` và `pi-hmi-l2` đều xanh **Active** là xong!

---

### Chặng 4 — Bắn chuỗi Caldera & lấy file đối chiếu JSON (khoảng 20 phút)

1. Trên **Laptop (đã đặt IP `192.168.10.30` ở `LAN1`)**, bật Caldera Server rồi mở UI tại `http://192.168.10.30:8888`.
2. Vào tab **Agents → Deploy an agent → Sandcat → Linux** (nhớ chọn kiến trúc ARM nếu Pi chạy ARM64, hoặc đặt `app.contact.http` = `http://192.168.10.30:8888`) → copy lệnh `curl ...` dán vào terminal của **Pi 2 (HMI)** để Pi 2 kết nối về Caldera.
3. Chạy một **Operation** ngắn (3–5 bước chuẩn MITRE):
   - Dò cổng `22` vào HMI / `502` sang PLC (`192.168.20.10`).
   - Đăng nhập SSH vào HMI (`192.168.10.20`).
   - Chạy ability của plugin `modbus` từ Pi 2 đọc & ghi thanh ghi/coil sang `192.168.20.10:502`.
4. Kiểm tra trên `.25` (Discover): xác nhận có đủ alert SSH từ `pi-hmi-l2` và alert Suricata Modbus từ OPNsense.
5. Trên UI Caldera → tab **Operations** → bấm **Download Event Logs** (JSON) và **Download Report** (JSON) → lưu lại để nạp vào tab **Đối chiếu Caldera** trên `otsd-graph`.

---

## 5. Checklist xử lý nhanh nếu gặp sự cố tại trung tâm

| Triệu chứng | Chỗ kiểm tra ngay |
|---|---|
| Pi 2 không kết nối được `192.168.20.10:502` | Kiểm tra Gateway trên cả 2 Pi đã trỏ về `.1` của OPNsense chưa; kiểm tra luật Firewall `LAN1 → LAN2 :502` trên OPNsense. |
| Mạng thông nhưng `eve.json` trống | Trên Shell OPNsense (`8) Shell`) chạy `tail -f /var/log/suricata/eve.json`. Nếu trống → kiểm tra Web UI **Intrusion Detection** đã tích `Enabled` + chọn cả `LAN1`, `LAN2` + bật `modbus` trong YAML chưa. |
| `eve.json` có alert nhưng trên `.25` không thấy | Trên Shell OPNsense xem `tail -n 30 /var/ossec/logs/ossec.log` xem agent có kết nối `.25` không, và kiểm tra `<localfile>` trong `/var/ossec/etc/ossec.conf`. |
| Wazuh Agent trên Pi không lên Active ở `.25` | Kiểm tra luật Firewall trên OPNsense đã mở `LAN1`/`LAN2` → `10.30.20.25` cổng `1514–1515/TCP` chưa. |
| Tag MITRE trên `.25` lệch tên trường so với `otsd-graph` | Copy 1 bản ghi JSON thật từ Discover của `.25` mang về — chỉ mất 5 phút chỉnh parser trong `otsd-graph` cho khớp 100%. |
