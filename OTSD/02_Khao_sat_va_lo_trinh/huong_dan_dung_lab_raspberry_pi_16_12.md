# Hướng dẫn lab 2 vòng: Caldera → HMI → OPNsense → PLC

Cập nhật ngày 16/12/2026. Làm theo thứ tự từ trên xuống, đánh dấu ☐ → ☑ khi xong.

**Mục tiêu**
- **Vòng 1:** chạy tấn công Caldera với bộ luật Suricata *chưa* có mã MITRE, ghi lại những gì bắt được.
- **Vòng 2:** nạp bộ luật *có* mã MITRE trong `metadata`, chạy **lại đúng** tấn công đó, so sánh.

**Cách đưa luật xuống OTSA (đã chốt):** gắn MITRE ngay trong luật Suricata (cách 1), phát hành từ OTSD qua trang **Tập luật phát hiện tấn công** của otsd-orchestration. Kênh này gửi **nguyên văn** file luật, nên `metadata` đi qua nguyên vẹn, không phải sửa kênh. Lý do không dùng thẻ `<mitre>` trong luật Wazuh: cơ sở dữ liệu MITRE của Wazuh chỉ có Enterprise, không có mã ICS T08xx.

**Code đã sẵn sàng:**
- otsd-graph đọc được cả hai vòng: vòng 1 tra `stage_map.json`, vòng 2 đọc `metadata` của luật.
- otsd-orchestration lưu nguyên văn nội dung luật loại `detection/suricata`.
- **Chưa kiểm:** cú pháp luật trên Suricata thật. Bước nạp trên OPNsense (`suricata -T`) sẽ kiểm, xem bước 4.3.

---

## 0. Các máy trong lab

| Máy | Vai trò | IP (điền vào) |
|---|---|---|
| Raspberry Pi 1 | HMI (không có agent Wazuh) | `__________` |
| Raspberry Pi 2 | PLC (Modbus/TCP cổng 502) | `__________` |
| Raspberry Pi 3 | Kẻ tấn công, chạy agent Caldera | `__________` |
| OTSA (OPNsense) | Tường lửa + Suricata, agent Wazuh `otsa-sa01`. Web quản trị chính, đầu nhận luật của kênh truyền | `10.30.20.35` (cổng quản trị; HMI/PLC đi qua các cổng khác của nó) |
| OTSD + Wazuh | Wazuh Manager/Indexer/Dashboard, otsd-orchestration (đầu gửi luật, kênh .25 → .35), otsd-graph | `10.30.20.25` |
| Laptop | Máy chủ Caldera; máy quản trị (SSH vào HMI) | `__________` |

---

## 1. Chuẩn bị (làm một lần)

### 1.0 Cắm dây, cấu hình OPNsense và các Pi ☐
OPNsense **cấu hình qua giao diện web** (không có lệnh để gõ thay). Dưới đây ghi đúng từng menu và từng ô cần điền. Lệnh shell chỉ dùng để **kiểm tra**. Các Pi và laptop thì có lệnh đầy đủ.

> **Nếu dùng .35 (SA01, cách 2):** mỗi lần pipeline CI chạy, SA01 bị đưa về snapshot và **mất hết** cấu hình dưới đây. Làm xong, báo mọi người không chạy CI vào SA01 trong buổi lab. Phần card mạng ảo (vmx1, vmx2) do quản trị ESXi thêm.

#### 1.0.1 Sơ đồ và bảng IP
```
 Mạng lab 10.30.20.0/24 (switch 1: .25, laptop, Pi attacker, router .1)
        │
   [cổng IT  10.30.20.40]
      OPNsense
   [cổng HMI 10.30.10.1]──switch 2── Pi HMI 10.30.10.11
   [cổng PLC 10.30.30.1]──switch 3── Pi PLC 10.30.30.21
```

| Máy / cổng | IP | Gateway |
|---|---|---|
| OPNsense cổng IT | `10.30.20.40/24` (SA01: `10.30.20.35`) | `10.30.20.1` |
| OPNsense cổng HMI | `10.30.10.1/24` | — |
| OPNsense cổng PLC | `10.30.30.1/24` | — |
| Pi HMI | `10.30.10.11/24` | `10.30.10.1` |
| Pi PLC | `10.30.30.21/24` | `10.30.30.1` |
| Pi attacker | `10.30.20.50/24` | `10.30.20.1` + 2 route qua `10.30.20.40` |
| Laptop Caldera | `10.30.20.60/24` (hoặc DHCP của lab) | `10.30.20.1` + 2 route qua `10.30.20.40` |

Đổi IP thì đổi đồng bộ ở 3 chỗ: bảng này, mục 1.5 và `ot-assets.env` (bước 2.1).

**Cắm dây:** mỗi switch chỉ nối **một** dây về đúng một cổng OPNsense. Không nối switch 2 với switch 3, hay với mạng lab.

#### 1.0.2 OPNsense: lần đầu (chỉ hộp mới cài, chưa vào được web)
Cắm màn hình và bàn phím vào hộp, đăng nhập console, dùng menu chữ:
1. Chọn **1) Assign interfaces**: chọn cổng nối mạng lab làm **WAN**, một cổng còn lại làm **LAN**.
2. Chọn **2) Set interface IP address**: chọn WAN, static `10.30.20.40`, subnet `24`, gateway `10.30.20.1`.
3. Cắm laptop vào cổng LAN (DHCP 192.168.1.x), mở `https://192.168.1.1` để làm tiếp. Đừng mở web từ cổng WAN, vì WAN mặc định chặn web quản trị.

#### 1.0.3 OPNsense: các bước trên web (làm theo thứ tự)
**a. Gán cổng.** Vào **Interfaces → Assignments**:
- thêm 2 cổng còn trống (ví dụ `igb1`, `igb2`, SA01 là `vmx1`, `vmx2`) bằng nút **+**;
- bấm **Save**.

**b. Cổng HMI.** Vào **Interfaces → [OPT1]**:
- tick **Enable**;
- **Description** = `HMI`;
- **IPv4 Configuration Type** = `Static IPv4`;
- **IPv4 address** = `10.30.10.1` / `24`;
- **Save** → **Apply changes**.

**c. Cổng PLC.** Vào **Interfaces → [OPT2]**: giống bước b, Description `PLC`, IP `10.30.30.1/24`.

**d. Cổng IT (WAN).** Vào **Interfaces → [WAN]**:
- **bỏ tick** *Block private networks*;
- **bỏ tick** *Block bogon networks*;
- **Save** → **Apply**.

Nếu không bỏ, mọi gói từ dải 10.x vào sẽ bị chặn.

**e. Tắt NAT giữa lab và vùng OT** (để giữ IP thật của HMI và PLC trong log). Vào **Firewall → NAT → Outbound**:
- **Mode** = `Hybrid` → **Save**;
- bấm **+** thêm luật:
  - tick **Do not NAT**;
  - Interface `WAN`;
  - Source `10.30.0.0/16`;
  - Destination `10.30.20.0/24`;
  - Description `lab: giữ IP thật`;
  - **Save** → **Apply**.

**f. Luật firewall.** Lab cần quan sát, không cần chặn, nên mở rộng. Vào **Firewall → Rules → [tên cổng]** → **+**, Action `Pass`, tick **Log packets that are handled by this rule** (D1, D2, D4 cần log này), mỗi dòng bấm **Save** rồi **Apply** ở cuối:

| Tab | Protocol | Source | Destination | Ghi chú |
|---|---|---|---|---|
| HMI | any | `HMI net` | any | HMI đi PLC (502), đi laptop (8888) |
| PLC | any | `PLC net` | any | PLC trả lời, NTP |
| WAN | any | `10.30.20.0/24` | `10.30.10.0/24` | attacker, laptop vào HMI |
| WAN | any | `10.30.20.0/24` | `10.30.30.0/24` | attacker vào PLC |
| WAN | TCP | `<IP laptop>` | `This Firewall`, cổng 443, 22 | quản trị OPNsense từ mạng lab |

Sau khi có dòng cuối, mở được `https://10.30.20.40` từ laptop trong mạng lab và rút dây LAN tạm ra.

**g. Giờ hệ thống.** Vào **Services → Network Time → General**:
- server `pool.ntp.org` (hoặc NTP của lab);
- **Interfaces**: tick `HMI`, `PLC` để các Pi lấy giờ từ OPNsense;
- **Save**.

**h. Suricata.** Vào **Services → Intrusion Detection → Administration**, tab **Settings**:
- tick **Enabled**;
- **IPS mode**: **không** tick (chỉ báo, không chặn);
- **Promiscuous mode**: tick;
- **Interfaces**: chọn `HMI` và `PLC`;
- **Home networks**: giữ mặc định (đã gồm 10.0.0.0/8);
- **Apply**.

Bộ luật **không** chọn ở tab *Download*. Luật do OTSD đẩy xuống ở bước 3–5.

**i. Agent Wazuh** (chỉ cách 1, hộp mới). Cài plugin `os-wazuh-agent` trong **System → Firmware → Plugins**, nối về manager `10.30.20.25`, đặt tên agent `otsa-lab01`. Đăng ký thiết bị với kênh truyền OTSD (chứng chỉ thiết bị) **hỏi anh phụ trách**. SA01 đã có sẵn agent `otsa-sa01`.

#### 1.0.4 Kiểm tra OPNsense bằng shell
SSH vào OPNsense (hoặc console, chọn **8) Shell**):
```
ifconfig | grep -E '^[a-z]|inet '
netstat -rn -f inet | head -20
pgrep -lf suricata
tail -n 3 /var/log/suricata/eve.json
```
Kết quả đúng:
- có 3 card với IP `10.30.20.40`, `10.30.10.1`, `10.30.30.1`;
- có tiến trình `suricata`;
- `eve.json` có dòng mới.

#### 1.0.5 Đặt IP cho các Pi (Raspberry Pi OS Bookworm, NetworkManager)
Tên kết nối thường là `Wired connection 1`. Xem tên bằng `nmcli con show`.

Pi HMI:
```
sudo nmcli con mod "Wired connection 1" ipv4.method manual ipv4.addresses 10.30.10.11/24 ipv4.gateway 10.30.10.1 ipv4.dns 10.30.10.1
sudo nmcli con up "Wired connection 1"
```

Pi PLC:
```
sudo nmcli con mod "Wired connection 1" ipv4.method manual ipv4.addresses 10.30.30.21/24 ipv4.gateway 10.30.30.1 ipv4.dns 10.30.30.1
sudo nmcli con up "Wired connection 1"
```

Pi attacker: giữ IP mạng lab, thêm 2 route cố định qua OPNsense.
```
sudo nmcli con mod "Wired connection 1" ipv4.method manual ipv4.addresses 10.30.20.50/24 ipv4.gateway 10.30.20.1 ipv4.dns 10.30.20.1 +ipv4.routes "10.30.10.0/24 10.30.20.40, 10.30.30.0/24 10.30.20.40"
sudo nmcli con up "Wired connection 1"
```

Pi chạy bản cũ (Bullseye, `dhcpcd`): thêm vào cuối `/etc/dhcpcd.conf`
```
interface eth0
static ip_address=10.30.10.11/24
static routers=10.30.10.1
static domain_name_servers=10.30.10.1
```
rồi `sudo reboot`. Pi attacker thêm route bằng `sudo ip route add 10.30.10.0/24 via 10.30.20.40` và `sudo ip route add 10.30.30.0/24 via 10.30.20.40` (mất khi khởi động lại).

Bật đồng bộ giờ trên cả 3 Pi:
```
sudo timedatectl set-ntp true && timedatectl
```
Dòng `System clock synchronized: yes` là đạt.

#### 1.0.6 Laptop Caldera (Windows, PowerShell quyền Administrator)
`-p` để route còn sau khi khởi động lại:
```powershell
route -p add 10.30.10.0 mask 255.255.255.0 10.30.20.40
```
```powershell
route -p add 10.30.30.0 mask 255.255.255.0 10.30.20.40
```
Mở cổng Caldera cho HMI và attacker gọi về:
```powershell
New-NetFirewallRule -DisplayName "Caldera 8888" -Direction Inbound -Protocol TCP -LocalPort 8888 -Action Allow
```

#### 1.0.7 Kiểm tra thông mạng
Từ Pi attacker:
```
ping -c2 10.30.10.11 && ping -c2 10.30.30.21 && traceroute -n 10.30.30.21
```
`traceroute` phải đi qua `10.30.20.40`.

Từ Pi HMI:
```
nc -zv 10.30.30.21 502 && nc -zv <IP laptop> 8888
```
Cả hai báo `succeeded` là đạt. Cổng 8888 chỉ thông khi Caldera đang chạy. Sau đó làm tiếp 1.1 để xác nhận Suricata thấy traffic.

### 1.1 Kiểm tra traffic có đi qua OPNsense không ☐
Đây là điều kiện **quan trọng nhất**. Suricata chỉ thấy gói tin đi qua OPNsense.
- HMI và PLC phải ở **hai cổng / hai VLAN khác nhau** của OPNsense, hoặc OPNsense nhận cổng mirror từ switch.
- Cách thử: từ HMI ping PLC, đồng thời trên OPNsense chạy
  ```
  tcpdump -ni <card_PLC, ví dụ igb2 hoặc vmx2> host 10.30.30.21 and port 502
  ```
  rồi cho HMI đọc Modbus. Thấy gói tin là đạt.
- Kẻ tấn công (Pi 3) cũng phải đi qua OPNsense khi tới HMI và PLC.

### 1.2 Đồng bộ giờ ☐
OPNsense, Wazuh và các Pi phải chung nguồn NTP. otsd-graph ghép chuỗi theo thời gian (cửa sổ 30 phút), lệch giờ thì chuỗi bị đứt.

### 1.3 Kiểm tra OPNsense gửi log Suricata về Wazuh ☐
Trên Wazuh Dashboard → **Threat Hunting**, index `wazuh-alerts-*`, tìm `rule.groups:suricata`. Đã thấy alert "test-threat" từ `otsa-sa01` là đạt.

### 1.4 Kiểm tra Suricata xuất metadata ra eve.json ☐
Trên OPNsense (SSH → Shell):
```
grep -n -A12 "types:" /usr/local/etc/suricata/suricata.yaml | grep -n -i "metadata"
```
Phần `alert:` của eve-log cần có `metadata: yes`. Suricata mặc định có bật; nếu thấy `metadata: no` thì phải bật. Bước 5.4 sẽ kiểm lại bằng alert thật.

### 1.5 Khai báo lab cho otsd-graph (làm tay, phải điền IP) ☐
otsd-graph không tự biết sơ đồ mạng. Nó đọc tệp cấu hình để biết:
- tên và bậc Purdue của từng máy;
- vùng mạng nào nằm sau OPNsense nào (dùng để xác định hướng traffic: internal, cross-zone…);
- luồng nào là bình thường (D5 dựa vào đây để báo luồng lạ).

Không khai thì sơ đồ vẫn chạy, nhưng máy chỉ hiện bằng IP, bậc Purdue bị đoán, và D5 chỉ dựa vào baseline.

**Quy ước IP trong mục này** (sửa theo lab thật, và phải **khớp với `ot-assets.env` ở bước 2.1**):

| Ký hiệu | Ý nghĩa | Ví dụ |
|---|---|---|
| `<HMI>` | IP Pi HMI | 10.30.10.11 |
| `<PLC>` | IP Pi PLC | 10.30.30.21 |
| `<ATK>` | IP Pi attacker | 10.30.20.50 |
| `<LAPTOP>` | IP laptop Caldera | 10.30.20.60 |
| `<OPN_IT>` | IP cổng IT của OPNsense | 10.30.20.40 (cách 1) hoặc 10.30.20.35 (cách 2, dùng SA01) |
| `<OTSA>` | Tên agent Wazuh của OPNsense | `otsa-lab01` (cách 1) hoặc `otsa-sa01` (cách 2) |

**Trên .25, otsd-graph chạy ở đâu.** Theo tài liệu CI (`hosts/otsd-dev-live/otsd-live`):
- Dashboards chạy trong Docker, compose project `otsd-live`, thư mục `/opt/otsd-live/stack`, service `wazuh.dashboard`, image `otsd-dashboard:current`.
- Plugin nằm sẵn **bên trong image**, thư mục `plugins/otsdGraph`.
- Tệp `docker-compose.otsd.yml` do script sinh lại ở mỗi lần chạy, ghi rõ "không sửa tay". Vì vậy không gắn được thư mục cấu hình riêng nếu không sửa OT-CI.

Cách làm cho lab: **chép cấu hình vào container đang chạy rồi khởi động lại container**. Thay đổi tồn tại tới khi pipeline CI dựng lại dashboard (`otsd-live dashboard-run`), sau đó phải làm lại các bước dưới. Trong buổi lab, nhắc mọi người **không chạy pipeline OTSD** nhắm vào .25. Muốn giữ lâu dài thì đề nghị anh phụ trách thêm vào `otsd-live` một volume `/etc/otsd-graph` và biến `OTSD_GRAPH_CONFIG_DIR=/etc/otsd-graph`.

#### Bước 1: SSH vào .25 (từ laptop)
```powershell
ssh <tài khoản>@10.30.20.25
```
Các lệnh sau chạy trên .25. Lệnh `docker` cần `sudo`.

#### Bước 2: Khai IP một lần, dùng lại cho các bước sau
Sửa giá trị cho đúng lab rồi dán cả khối:
```bash
HMI=10.30.10.11
PLC=10.30.30.21
ATK=10.30.20.50
LAPTOP=10.30.20.60
OPN_IT=10.30.20.40      # cách 2 (SA01) thì để 10.30.20.35
OTSA=otsa-lab01         # cách 2 thì để otsa-sa01
CACH=1                  # 1 = OPNsense riêng, 2 = dùng SA01
```

#### Bước 3: Tìm container và thư mục cấu hình, chép ra để sửa
```bash
C=$(sudo docker ps --format '{{.Names}}' | grep -m1 'wazuh.dashboard')
D=$(sudo docker exec "$C" find /usr/share/wazuh-dashboard/plugins -path '*otsdGraph*' -name config.lab.json -printf '%h\n' | head -1)
echo "container=$C  thư mục=$D"
mkdir -p ~/otsd-graph-cfg && cd ~/otsd-graph-cfg
sudo docker cp "$C:$D/config.json" ./config.json
cp config.json config.json.bak-$(date +%Y%m%d-%H%M)
```
Nếu `container` hoặc `thư mục` in ra trống thì dừng lại: otsd-graph chưa được deploy lên .25, hoặc tên khác. Báo anh phụ trách.

#### Bước 4: Sửa `config.json` (đổi overlay; cách 2 thì sửa thêm SA01)
```bash
CACH=$CACH python3 - <<'PY'
import json, os
p = 'config.json'
c = json.load(open(p, encoding='utf-8'))
c['overlays'] = ['./config.pilab.json']
if os.environ['CACH'] == '2':
    for n in c.get('otsaNodes', []):
        if n.get('name') == 'otsa-sa01':
            n['lanCidrs'] = ['10.30.10.0/24', '10.30.30.0/24']
json.dump(c, open(p, 'w', encoding='utf-8'), ensure_ascii=False, indent=2)
print('overlays =', c['overlays'])
PY
```

#### Bước 5: Tạo `config.pilab.json` từ IP đã khai
```bash
NODE=""
[ "$CACH" = 1 ] && NODE="\"otsaNodes\": [ { \"ip\": \"$OPN_IT\", \"name\": \"$OTSA\", \"group\": \"default\", \"purdueLevel\": 3.5, \"wanIps\": [\"$OPN_IT\"], \"lanCidrs\": [\"10.30.10.0/24\", \"10.30.30.0/24\"] } ],"
cat > config.pilab.json <<EOF2
{
  "\$comment": "Lab Raspberry Pi 2 vòng",
  "zones": [
    { "cidr": "10.30.10.0/24", "name": "Vùng HMI (lab Pi)", "otsa": "$OTSA", "otsaIp": "$OPN_IT", "purdueLevel": 2 },
    { "cidr": "10.30.30.0/24", "name": "Vùng PLC (lab Pi)", "otsa": "$OTSA", "otsaIp": "$OPN_IT", "purdueLevel": 1 }
  ],
  $NODE
  "attackChain": {
    "gatewayIgnoreIps": ["10.30.10.1", "10.30.30.1"],
    "allowedConduits": [
      { "srcCidr": "$HMI/32", "dstCidr": "$PLC/32", "ports": [502], "allowWrite": false, "note": "HMI đọc Modbus PLC" },
      { "srcCidr": "$LAPTOP/32", "dstCidr": "$HMI/32", "ports": [22], "note": "Quản trị SSH vào HMI" }
    ],
    "assetOverrides": [
      { "ip": "$HMI", "name": "pi-hmi", "purdueLevel": 2 },
      { "ip": "$PLC", "name": "pi-plc", "purdueLevel": 1 },
      { "ip": "$ATK", "name": "pi-attacker", "purdueLevel": 4 },
      { "ip": "$LAPTOP", "name": "laptop-caldera", "purdueLevel": 4 }
    ]
  }
}
EOF2
python3 -m json.tool config.json >/dev/null && python3 -m json.tool config.pilab.json >/dev/null && echo "JSON OK" && cat config.pilab.json
```
Phải in ra `JSON OK`. Đọc lại nội dung xem IP đã đúng chưa.

#### Bước 6: Chép vào container và khởi động lại
```bash
sudo docker cp config.json "$C:$D/config.json"
sudo docker cp config.pilab.json "$C:$D/config.pilab.json"
sudo docker exec -u 0 "$C" chmod 644 "$D/config.json" "$D/config.pilab.json"
sudo docker restart "$C"
for i in $(seq 1 60); do code=$(curl -sk -m 5 -o /dev/null -w '%{http_code}' https://127.0.0.1/); case $code in 200|302) echo "Dashboard lên (HTTP $code)"; break;; esac; sleep 5; done
sudo docker logs --since 5m "$C" 2>&1 | grep -iE 'otsd.?graph|config' | grep -iE 'error|lỗi|invalid' || echo "Không thấy lỗi cấu hình"
```
Dùng `docker restart` chứ **không** dùng `docker compose up`, vì `up` dựng lại container từ image và mất tệp vừa chép.

#### Bước 7: Kiểm tra
Mở otsd-graph và chọn khoảng thời gian có traffic từ bước 1.1. Các máy phải hiện tên `pi-hmi`, `pi-plc`… và nằm đúng tầng Purdue.

**Quay lại như cũ** (khi cấu hình làm hỏng trang):
```bash
cd ~/otsd-graph-cfg && sudo docker cp "$(ls -t config.json.bak-* | head -1)" "$C:$D/config.json" && sudo docker restart "$C"
```
Mở SSH mới thì biến `C` và `D` mất: chạy lại 2 dòng đầu của bước 3.

**Không khai** những thứ sau, nếu khai thì chính cuộc tấn công thành "bình thường":
- luồng HMI → laptop cổng 8888 (beacon C2 cần bắt);
- dải `10.30.20.0/24` vào `managementCidrs` (attacker nằm trong dải này);
- `allowWrite: true` cho HMI → PLC (vòng tấn công có lệnh ghi Modbus).

---

## 2. Dựng 2 file luật (trên máy dev, WSL)

Thư mục kit: `/home/hoangvm/Documents/OT/otsd/caldera-ot-spike/step3a-otsa-kit/opnsense/`

### 2.1 Điền IP ☐
```
cd /home/hoangvm/Documents/OT/otsd/caldera-ot-spike/step3a-otsa-kit/opnsense
cp ot-assets.env.example ot-assets.env
nano ot-assets.env
```
- `OT_HMI` = IP Pi HMI
- `OT_PLC` = IP Pi PLC
- `OT_ENG` = máy được phép SSH vào HMI và ghi PLC (laptop quản trị). **Không** điền IP Pi tấn công hay máy Caldera.
- `OT_ALLOWED_SERVERS` = máy HMI được phép gọi HTTP tới (ví dụ `[10.30.20.25,<gateway>]`). **Không** điền máy Caldera, nếu không luật 9100011 (beacon C2) sẽ không bắt được.

### 2.2 Dựng và lưu riêng từng vòng ☐
Script ghi đè cùng một file `otsa-modbus.rules`, nên chép ra tên riêng sau mỗi lần chạy:
```
./render_rules.sh round1 && cp otsa-modbus.rules /tmp/ot-modbus-round1.rules
./render_rules.sh round2 && cp otsa-modbus.rules /tmp/ot-modbus-round2.rules
grep -c "^alert" /tmp/ot-modbus-round1.rules /tmp/ot-modbus-round2.rules
grep -c "OT_" /tmp/ot-modbus-round2.rules
```
Kết quả đúng:
- round1 có **7** luật;
- round2 có **12** luật;
- lệnh cuối ra **0** (không còn biến chưa thay).

Hai file mở được từ Windows tại `\\wsl.localhost\Ubuntu-24.04\tmp\`.

**Hai vòng khác nhau những gì** (ghi vào báo cáo):

| | Vòng 1 (7 luật) | Vòng 2 (12 luật) |
|---|---|---|
| Luật Modbus FC1/3/5/6/15/16/43 | Có, bắt mọi nguồn → mọi đích | Có, chỉ nhắm PLC; lệnh ghi chỉ từ HMI/ENG |
| Mã MITRE trong luật | Không | Có (`metadata: mitre_technique_id …`) |
| Giới hạn tần suất | Không | Có (`threshold`) |
| Luật mới | | 9100008 quét cổng, 9100009 dò mật khẩu SSH, 9100010 SSH từ máy lạ, 9100011 HMI gọi máy lạ (C2), 9100012 ghi PLC từ máy lạ |

Vì vòng 2 vừa thêm MITRE vừa thêm luật, trong bảng so sánh (mục 7) nhớ đánh dấu kỹ thuật nào bắt được **nhờ luật mới**, kỹ thuật nào bắt được **cả hai vòng** mà chỉ khác ở nguồn MITRE.

> **Lưu ý vòng 1:** luật vòng 1 không giới hạn tần suất. Nếu HMI đọc PLC liên tục, mỗi lần đọc là một alert, có thể vài nghìn alert mỗi giờ. Nên chạy vòng 1 ngắn, hoặc tạm dừng chương trình polling của HMI ngoài lúc thí nghiệm.

---

## 3. Tạo danh mục luật trên OTSD (làm một lần)

1. Mở OpenSearch Dashboards của OTSD (`https://10.30.20.25`), đăng nhập tài khoản có quyền **Vận hành viên** (operator) trở lên.
2. Vào trang **Tập luật phát hiện tấn công** (Attack detection rule set).
3. Bấm **Tạo danh mục mới** ☐
   - Mã danh mục: `ot-modbus`. **Mã không đổi được sau khi tạo.**
   - Mô tả: "Luật OT Modbus/SSH cho thí nghiệm Caldera (OTSD)".

---

## 4. Vòng 1

### 4.1 Tạo phiên bản 1.0.0 ☐
- Trong danh mục `ot-modbus` → **Tạo phiên bản**.
- Số phiên bản: `1.0.0`. Mô tả: "Vòng 1 – 7 luật Modbus, chưa gắn MITRE".
- Dán (hoặc nhập file) nội dung `/tmp/ot-modbus-round1.rules`.
- Bấm **Kiểm tra**. Không được có **lỗi** đỏ. Cảnh báo "trùng sid với danh mục khác" thì phải xử lý: SID 91000xx không được nằm ở danh mục nào khác. Rồi **Lưu**.

### 4.2 Phát hành cho OTSA ☐
- Chọn phiên bản `1.0.0` → **Phát hành**.
- Đối tượng: chọn **thiết bị** `otsa-sa01` (hoặc nhóm chứa nó).
- Thời điểm: áp dụng ngay. Ghi chú: "Lab vòng 1".
- Theo dõi trạng thái thiết bị: Chờ thiết bị nhận → đang tải → đã tải → **đã áp dụng**. Nếu ra **thất bại**, xem mục 8.

> **Phiên bản chỉ được đi lên.** Dịch vụ phát hành chặn giao bản **thấp hơn** bản thiết bị đang chạy. Sau vòng 2 (2.0.0), muốn quay lại vòng 1 thì tạo bản mới `3.0.0` với nội dung round1, không phát hành lại `1.0.0`.

### 4.3 Kiểm tra trên OPNsense ☐
SSH vào OPNsense → Shell. Kênh cũ đang chạy gộp các danh mục được giao vào một tệp `otsd-detection.rules`:
```
find /usr/local/etc/suricata -name "*.rules" | xargs grep -l "sid:9100001" 2>/dev/null
grep -c "sid:91000" $(find /usr/local/etc/suricata -name "otsd-detection.rules" | head -1)
```
Ra **7** là đã nạp. Nếu tìm không thấy, xem nhật ký nạp luật của OTSA (mục 8).

### 4.4 Thử nhanh một alert trước khi chạy Caldera ☐
Từ HMI (hoặc bất kỳ máy nào đi qua OPNsense tới PLC) gửi một lệnh đọc Modbus FC3 tới PLC. Sau khoảng 1 phút, trên Wazuh **Threat Hunting**:
```
rule.groups:suricata and data.alert.signature_id:91000*
```
Có alert "OTSD-OT Modbus Read Holding Registers (FC 3)" là cả đường ống đã thông.

### 4.5 Chạy Caldera ☐
- Trên Caldera: chọn adversary profile dùng cho đề tài, agent trên Pi tấn công, tạo operation tên `lab-vong1`.
- **Ghi lại:** giờ bắt đầu, giờ kết thúc, ID operation.
- Xong thì tải báo cáo operation (Operations → `lab-vong1` → Download report / Event logs). Báo cáo có danh sách ability đã chạy, kèm mã kỹ thuật MITRE.

### 4.6 Thu kết quả vòng 1 ☐
1. Wazuh **Threat Hunting**, đặt khoảng thời gian đúng lúc chạy:
   ```
   rule.groups:suricata and data.alert.signature_id:91000*
   ```
   Ghi lại các SID xuất hiện và số lượng (tab Events → bấm trường `data.alert.signature_id`). Xác nhận alert **không có** `data.alert.metadata.mitre_technique_id`.
2. otsd-graph → **Chuỗi tấn công**, chọn đúng khoảng thời gian:
   - chụp tab **State diagram** (sơ đồ KCSM/NKCSM) và bảng Timeline;
   - rê chuột vào cột Technique: nguồn MITRE phải là "stage_map.json", **không có dấu ●**;
   - tab **Raw logs**: xuất hoặc chụp vài log gốc làm bằng chứng;
   - nếu có cảnh báo vàng "luật chưa gắn MITRE" thì ghi lại SID.
3. Điền cột "Vòng 1" của bảng ở mục 7.

---

## 5. Vòng 2

### 5.1 Tạo phiên bản 2.0.0 ☐
- Trong `ot-modbus`: chọn bản `1.0.0` → **Tạo bản mới từ bản này** (hoặc **Tạo phiên bản** mới).
- Số phiên bản: `2.0.0`. Mô tả: "Vòng 2 – 12 luật, có MITRE trong metadata".
- Thay toàn bộ nội dung bằng `/tmp/ot-modbus-round2.rules` → **Kiểm tra** → **Lưu**.
- Mở lại xem nội dung đã lưu: các dòng phải còn nguyên `metadata: mitre_technique_id …`.

### 5.2 Phát hành 2.0.0 ☐
Cùng đối tượng với vòng 1 (`otsa-sa01`). Chờ tới trạng thái **đã áp dụng**.

### 5.3 Kiểm tra trên OPNsense ☐
```
F=$(find /usr/local/etc/suricata -name "otsd-detection.rules" | head -1)
grep -c "sid:91000" "$F"
grep -c "mitre_technique_id" "$F"
```
Cả hai lệnh phải ra **12**.

### 5.4 Thử nhanh ☐
Gửi lại một lệnh đọc FC3 tới PLC, rồi tìm trên Wazuh:
```
rule.groups:suricata and data.alert.metadata.mitre_technique_id:*
```
Có kết quả, mở ra thấy `mitre_technique_id: T0801` là đạt.

Nếu bước 5.3 đạt mà bước 5.4 không có metadata, kiểm tra theo thứ tự:
1. Chạy `grep -c mitre_technique_id /var/log/suricata/eve.json` trên OPNsense.
   - Ra 0 → Suricata chưa xuất metadata (bước 1.4).
2. eve.json có mà Wazuh không có → lỗi ở khâu Wazuh đọc eve.json.

### 5.5 Chạy lại Caldera ☐
Dùng **đúng** adversary profile và agent của vòng 1, đặt tên operation `lab-vong2`. Ghi giờ bắt đầu/kết thúc, tải báo cáo.

### 5.6 Thu kết quả vòng 2 ☐
- Làm như 4.6. Khác biệt cần thấy:
  - cột Technique có dấu **●** (MITRE lấy từ luật Suricata);
  - có thêm các bước từ luật mới: quét cổng, dò mật khẩu SSH, C2.
- Rê chuột vào dải số liệu, xem dòng **Direction check**. Có huy hiệu đỏ "Check direction" thì ghi lại luật đó.
- Kiểm tra luật quét 9100008: Timeline chỉ có **một** sự kiện quét, không kèm sự kiện D1 trùng; "Score factors" có `multi_sensor`.

---

## 6. Truy vấn hay dùng (Wazuh Threat Hunting, DQL)

| Mục đích | Truy vấn |
|---|---|
| Mọi alert Suricata | `rule.groups:suricata` |
| Alert của luật OTSD | `rule.groups:suricata and data.alert.signature_id:91000*` |
| Alert có MITRE từ luật (vòng 2) | `data.alert.metadata.mitre_technique_id:*` |
| Một kỹ thuật cụ thể | `data.alert.metadata.mitre_technique_id:T0836` |
| Alert của luật mới vòng 2 | `data.alert.signature_id:(9100008 or 9100009 or 9100010 or 9100011 or 9100012)` |

---

## 7. Bảng so sánh (điền sau mỗi vòng)

Mỗi dòng là một ability Caldera đã chạy (lấy từ báo cáo operation).

| # | Ability Caldera | Kỹ thuật (Caldera) | Vòng 1: bắt được? SID | Vòng 1: MITRE trên dashboard (nguồn) | Vòng 2: bắt được? SID | Vòng 2: MITRE trong alert | Khớp kỹ thuật Caldera? | Ghi chú (luật mới / chỉ khác nguồn MITRE) |
|---|---|---|---|---|---|---|---|---|
| 1 | | | | | | | | |
| 2 | | | | | | | | |
| 3 | | | | | | | | |

Tổng hợp cuối:
- Tỉ lệ ability bắt được: vòng 1 = __/__, vòng 2 = __/__.
- Tỉ lệ khớp kỹ thuật MITRE: vòng 1 = __, vòng 2 = __.
- Đường đi KCSM (ghi chuỗi bước): vòng 1 = __________, vòng 2 = __________.

---

## 8. Xử lý sự cố

| Hiện tượng | Nguyên nhân hay gặp | Cách xử lý |
|---|---|---|
| Phát hành báo **thất bại** | Suricata từ chối file luật (`suricata -T` lỗi) | Xem chi tiết lỗi ở trạng thái thiết bị. Thường do còn biến `$OT_…` (quên chạy render) hoặc sai dấu `;`. Sửa, tạo phiên bản mới (ví dụ `2.0.1`), phát hành lại |
| Không phát hành được bản thấp hơn | Dịch vụ chặn hạ phiên bản | Tạo bản số cao hơn với nội dung mong muốn |
| Cảnh báo trùng SID | SID 91000xx đã có ở danh mục khác | Gỡ khỏi danh mục kia; mỗi SID chỉ ở một danh mục |
| Đã nạp mà không có alert | Traffic không đi qua OPNsense; hoặc luật vòng 2 lọc theo IP sai | Làm lại bước 1.1; kiểm IP trong `ot-assets.env` |
| Alert có trên OPNsense nhưng không lên Wazuh | Agent Wazuh trên OPNsense không đọc eve.json | Xem `alerts.json` trên Manager; kiểm agent `otsa-sa01` đang kết nối |
| Vòng 2 có alert nhưng không có `metadata` | eve-log tắt metadata | Bước 1.4 |
| Sơ đồ otsd-graph trống hoặc không có chuỗi | Sai khoảng thời gian; chuỗi < 2 giai đoạn | Chọn đúng giờ chạy Caldera; một hành động đơn lẻ không đủ thành chuỗi |
| Cảnh báo vàng "luật chưa gắn MITRE" | Luật mới chưa có metadata và chưa có trong `stage_map.json` | Thêm metadata vào luật, tạo phiên bản mới |
| Vòng 1 ngập alert | Luật vòng 1 không giới hạn tần suất | Chạy ngắn; tạm dừng polling của HMI |

---

## 9. Checklist cuối buổi

- ☐ Ảnh sơ đồ trạng thái + Timeline của **cả hai vòng**
- ☐ Báo cáo operation Caldera `lab-vong1`, `lab-vong2`
- ☐ Bảng mục 7 đã điền
- ☐ Vài log thô (tab Raw logs) chứng minh bước Modbus là log thật
- ☐ Bằng chứng vòng 2: một alert có `data.alert.metadata.mitre_technique_id` (ảnh chụp từ Wazuh)
- ☐ Ghi lại các sự cố gặp phải và cách sửa

---

## 10. Hiệu chỉnh ngưỡng D1–D3 (sau khi đã có dữ liệu)

Ngưỡng mặc định của D1 (20 cổng / 5 phút), D2 (10 máy / 5 phút) và D3 (3 lần sai / 2 phút) chỉ là giá trị kinh nghiệm. Mục này đo chúng trên dữ liệu thật.

Cách làm: máy chủ chạy lại **đúng mã** bộ phát hiện với nhiều mức ngưỡng trên cùng một khoảng dữ liệu, so với nhãn "giờ nào, máy nào tấn công". Mỗi mức ngưỡng ra hai con số:
- **tỉ lệ phát hiện:** số đợt tấn công bắt được / số đợt có nhãn;
- **số báo nhầm mỗi ngày:** cảnh báo nằm ngoài mọi nhãn.

D4–D6 không có ngưỡng số (dựa vào baseline và luồng được phép), nên không hiệu chỉnh ở đây.

**Điều kiện:** bản otsd-graph trên .25 phải có API `POST /api/otsd_graph/chains/calibrate`, tức bản mới đã được deploy.

### 10.1 Thu traffic bình thường ☐
- Để lab chạy **không tấn công** ít nhất 1 ngày (nhà máy thật: 1–2 tuần). HMI vẫn đọc PLC như thường.
- Ghi lại khoảng thời gian. Khoảng này cho biết traffic bình thường cao tới đâu, tức ngưỡng thấp nhất không báo nhầm.
- D1, D2 đếm từ **log tường lửa pf**. Các luật firewall ở bước 1.0.3 f phải bật ghi log, nếu không D1, D2 không có dữ liệu.

### 10.2 Chạy tấn công có ghi nhãn ☐
Mỗi đợt ghi một dòng: giờ bắt đầu, giờ kết thúc, IP nguồn, D nào lẽ ra phải báo. Nên có cả đợt nhanh và đợt chậm, để biết ngưỡng cao quá thì sót gì. Ví dụ chạy từ Pi attacker:

| Đợt | Lệnh | D mong đợi |
|---|---|---|
| Quét dọc nhanh | `nmap -Pn -p 1-200 -T4 10.30.30.21` | D1 |
| Quét dọc chậm | `nmap -Pn -p 1-60 --scan-delay 5s 10.30.30.21` (khoảng 5 phút) | D1 |
| Quét ngang | `nmap -Pn -p 502 10.30.10.0/24 10.30.30.0/24` | D2 |
| Dò mật khẩu | Ability dò SSH của Caldera vào máy **có agent Wazuh** | D3 |

Lưu ý:
- HMI không có agent nên không có log đăng nhập. D3 trên HMI chỉ dựa vào alert Suricata T1110, loại này **không phụ thuộc ngưỡng**. Muốn đo ngưỡng D3, phải dò vào máy có agent.
- Lab chỉ có vài máy nên D2 khó đạt ngưỡng cao. Số đo D2 ở lab chỉ để minh hoạ cách làm.

### 10.3 Viết tệp nhãn `labels.json` ☐
Giờ ghi theo **UTC**, có chữ `Z` ở cuối. Giờ Việt Nam trừ 7 tiếng. Nên nới mỗi đầu khoảng 1 phút.
```json
[
  { "name": "nmap nhanh", "actor": "10.30.20.50", "from": "2026-12-19T03:00:00Z", "to": "2026-12-19T03:03:00Z", "detectors": ["D1"] },
  { "name": "nmap chậm", "actor": "10.30.20.50", "from": "2026-12-19T03:20:00Z", "to": "2026-12-19T03:27:00Z", "detectors": ["D1"] },
  { "name": "quét ngang", "actor": "10.30.20.50", "from": "2026-12-19T03:40:00Z", "to": "2026-12-19T03:45:00Z", "detectors": ["D2"] }
]
```
`actor` là IP hoặc dải CIDR. Nếu chỉ muốn đo báo nhầm, để tệp là `[]`.

### 10.4 Chạy hiệu chỉnh (trên laptop, cần Node.js) ☐
Chép `scripts/calibrate-thresholds.js` của plugin về laptop. Mở PowerShell tại thư mục đó, nhập tài khoản OTSD (mật khẩu gõ ẩn):
```powershell
$env:OSD_USER = Read-Host "Tài khoản OTSD"
$s = Read-Host "Mật khẩu" -AsSecureString; $env:OSD_PASS = [Runtime.InteropServices.Marshal]::PtrToStringAuto([Runtime.InteropServices.Marshal]::SecureStringToBSTR($s))
```
Chạy, với `--from` / `--to` bao cả khoảng bình thường lẫn khoảng tấn công:
```powershell
node calibrate-thresholds.js --osd https://10.30.20.25 --from 2026-12-18T00:00:00Z --to 2026-12-20T00:00:00Z --labels labels.json --target-fp 1 --out calib-out --insecure
```
- `--insecure` chỉ dùng trong lab, vì OTSD dùng chứng chỉ tự ký.
- `--target-fp 1`: chấp nhận tối đa 1 báo nhầm mỗi ngày.
- Kết quả nằm ở `calib-out\calibration.md`, `calibration.csv` và `calibration.json`.

### 10.5 Đọc kết quả và chọn ngưỡng ☐
Với mỗi D, script in bảng: ngưỡng → số đợt cảnh báo, đúng, nhầm, nhầm/ngày, tỉ lệ phát hiện. Kèm theo đó là:
- **Dải an toàn:** các mức vừa trong giới hạn báo nhầm, vừa đạt tỉ lệ phát hiện cao nhất.
- **Đề xuất:** mức ở **giữa dải**. Có biên ở cả hai phía: traffic bình thường tăng lên vẫn không báo nhầm, kẻ tấn công quét chậm hơn vẫn bị bắt.
- Chưa có nhãn cho D đó: đề xuất mức thấp nhất không báo nhầm, cộng 50% biên, và ghi rõ chưa biết tỉ lệ phát hiện.

Duyệt bảng xong thì đưa đoạn cấu hình đề xuất (cuối `calibration.md`) vào `attackChain.detectors` trong `config.json`. Cách chép cấu hình vào .25 xem mục 1.5. Sau đó khởi động lại Dashboards.

**Đưa vào báo cáo:** bảng CSV vẽ được đường cong "tỉ lệ phát hiện theo số báo nhầm" cho từng D. Đây là số liệu định lượng cho phần đánh giá. Lab nhỏ nên con số chỉ minh hoạ phương pháp; nhà máy thật phải chạy lại trên dữ liệu của chính nó, và chạy lại mỗi khi mạng thay đổi.

Nếu báo cáo ghi "dữ liệu bị cắt bởi maxQueryDocs", hãy chia khoảng thời gian nhỏ hơn hoặc tăng `attackChain.maxQueryDocs`.
