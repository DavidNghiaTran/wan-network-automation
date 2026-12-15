🌐 Tự Động Hóa Hạ Tầng Mạng Doanh Nghiệp Đa Chi Nhánh theo Mô Hình NetDevOps & GitOps

Kho lưu trữ mã nguồn thực nghiệm cho Đồ án tốt nghiệp ngành Kỹ thuật Điện tử – Viễn thông: thiết kế và xây dựng hệ thống tự động hóa cấp phát cấu hình, sao lưu đa luồng và kiểm soát sai lệch cấu hình (Configuration Drift) cho hạ tầng mạng doanh nghiệp đa chi nhánh theo kiến trúc lai (Hybrid NetDevOps/GitOps).

📋 Tổng quan kiến trúc

Hệ thống được thiết kế theo mô hình 3 lớp tách biệt hoàn toàn giữa mặt phẳng dịch vụ và mạng quản trị ngoài băng (OOB Management):

Lớp 1 – Điều khiển mã nguồn (GitHub Cloud): Lưu trữ Nguồn chân lý duy nhất (SSOT) bằng YAML, khuôn mẫu Jinja2, kho sao lưu chuẩn (backups/latest/) và 2 đường ống GitHub Actions (deploy.yml, drift_detection.yml).

Lớp 2 – Trạm tự động hóa (Ubuntu Server 26.04 LTS – 192.168.254.129/24): Vận hành dịch vụ thường trú GitHub Self-Hosted Runner (systemd), thực thi Ansible Engine và Nornir Framework thông qua kết nối HTTPS Outbound (không cần mở cổng tường lửa Inbound).

Lớp 3 – Hạ tầng mạng mô phỏng (PNETLab – 11 nút):

4 Router Cisco IOL L3 (R1-HQ, R2-Branch1, R3-Branch2, R4-Branch3): Định tuyến động OSPF Area 0, iBGP AS 65000 và Router-on-a-Stick (802.1Q).

4 Switch Cisco IOL L2 (SW1-HQ đến SW4-Branch3): Quản lý VLAN (10, 20, 30, 40), đường truyền trục Trunk 802.1Q, Access Port + STP PortFast và chế độ VTP Transparent.

3 Máy trạm VPCS (PC1-B1, PC2-B2, PC3-B3): Kiểm thử thông mạch đầu cuối (End-to-End).

✨ Tính năng chính

Infrastructure as Code (IaC) & SSOT: Quản lý tập trung toàn bộ tham số mạng trong inventory/hosts.yml và inventory/host_vars/, tự động thích ứng sai khác cổng vật lý giữa các chi nhánh (ví dụ Ethernet0/2 trên R2-Branch1 so với Ethernet1/0 trên các Router khác).

Triển khai lũy đẳng (Idempotent Provisioning): Sử dụng Ansible + Jinja2 đạt trạng thái changed=0 tuyệt đối trên cả 8/8 thiết bị khi chạy lặp lại, tích hợp save_when: modified và hỗ trợ mã hóa mật khẩu bằng Ansible Vault (AES-256).

Sao lưu đa luồng tốc độ cao: Sử dụng Nornir (ThreadedRunner, num_workers: 10) + Netmiko lưu trữ kép (backups/latest/ và backups/archive/), tích hợp bộ lọc loại bỏ dòng thời gian động của Cisco IOS để triệt tiêu cảnh báo Drift giả.

Đường ống CI/CD khép kín (deploy.yml): Tự động kiểm tra yamllint, --syntax-check, chạy thử --check (Dry-Run) trước khi triển khai CD và tự động đồng bộ mốc sao lưu mới về Git (dùng paths-ignore: ['backups/**'] chống vòng lặp vô hạn).

Giám sát sai lệch & Khôi phục tự động (drift_detection.yml): Quét định kỳ mỗi 30 phút (hoặc kích hoạt thủ công), dùng git diff --exit-code chỉ đích danh từng dòng cấu hình bị sửa trái phép qua CLI và hỗ trợ khôi phục nhanh về mốc chuẩn.

📁 Cấu trúc thư mục dự án

wan-network-automation/
├── .github/
│   └── workflows/
│       ├── deploy.yml              # Đường ống CI/CD (yamllint -> Dry-Run -> Deploy -> Auto-Backup)
│       └── drift_detection.yml     # Luồng giám sát Configuration Drift (Cron 30 phút / Manual)
├── backups/
│   ├── latest/                     # Mốc cấu hình chuẩn hiện hành của 8 thiết bị (đối chiếu Git Diff)
│   └── archive/                    # Kho lưu trữ lịch sử cấu hình gắn dấu thời gian
├── inventory/
│   ├── hosts.yml                   # Nguồn chân lý SSOT (nhóm thiết bị & tham số toàn cục)
│   ├── host_vars/                  # Biến riêng từng Router (Router-ID, WAN, lan_interface, BGP)
│   ├── nornir_hosts.yaml           # Danh mục thiết bị cho Nornir
│   └── nornir_groups.yaml          # Tham số kết nối nhóm cho Nornir
├── playbooks/
│   └── deploy_network.yml          # Playbook triển khai đa tầng (PLAY 1: L3 Router, PLAY 2: L2 Switch)
├── scripts/
│   └── backup_nornir.py            # Kịch bản sao lưu đa luồng Nornir + bộ lọc dòng động
├── templates/
│   ├── router_template.j2          # Khuôn mẫu Jinja2 sinh cấu hình Layer 3
│   └── switch_template.j2          # Khuôn mẫu Jinja2 sinh cấu hình Layer 2
├── ansible.cfg                     # Cấu hình vận hành Ansible
└── config.yaml                     # Cấu hình ThreadedRunner (num_workers: 10) cho Nornir


🚀 Hướng dẫn cài đặt và vận hành nhanh

1. Chuẩn bị môi trường trên Ubuntu Automation Gateway

git clone https://github.com/DavidNghiaTran/wan-network-automation.git
cd wan-network-automation
python3 -m venv ~/netdevops_env
source ~/netdevops_env/bin/activate

pip install ansible nornir nornir-netmiko nornir-utils yamllint paramiko==3.5.1
ansible-galaxy collection install cisco.ios


Lưu ý tương thích SSH/KEX (Ubuntu 26.04 LTS ↔ Cisco IOL 15.x):

Ghim phiên bản paramiko==3.5.1 cho Nornir/Netmiko và thêm khối tương thích giới hạn riêng cho dải OOB (Host 192.168.254.*) trong ~/.ssh/config để hỗ trợ các thuật toán KEX/Cipher của Cisco IOL mà không hạ bảo mật toàn máy chủ.

2. Kiểm thử CI và triển khai cục bộ

# Kiểm tra cú pháp YAML và Playbook
yamllint -d "{extends: relaxed, rules: {line-length: disable, trailing-spaces: disable, truthy: disable}}" inventory/ playbooks/
ansible-playbook playbooks/deploy_network.yml --syntax-check

# Chạy mô phỏng (Dry-Run) và triển khai thực tế
ansible-playbook playbooks/deploy_network.yml --check
ansible-playbook playbooks/deploy_network.yml


3. Chạy sao lưu đa luồng và kiểm tra Drift

python3 scripts/backup_nornir.py
git diff --exit-code backups/latest/


📊 Kết quả đo kiểm hiệu năng (Benchmarking)

Các phép đo được thực hiện trên cùng tập 8 thiết bị mạng qua kênh quản trị OOB (n = 5 lượt chạy liên tiếp):

Phương pháp sao lưu (8 thiết bị)

Công cụ đo

Trung bình ± SD (giây)

Mức tăng tốc của Nornir

Nornir (num_workers: 10)

time.perf_counter() (nội bộ Python)

1,651 ± 0,049

—

Nornir (num_workers: 10)

/usr/bin/time (Linux)

2,182 ± 0,101

1,00x (chuẩn)

Ansible -f 10 (ios_command)

/usr/bin/time (Linux)

9,260 ± 0,397

Nhanh gấp 4,24x

Ansible -f 5 (ios_command)

/usr/bin/time (Linux)

10,492 ± 0,255

Nhanh gấp 4,81x

Ansible -f 1 (ios_command)

/usr/bin/time (Linux)

23,894 ± 0,091

Nhanh gấp 10,95x

Thủ công qua CLI

Đồng hồ bấm giờ (ước lượng)

900,000 (15 phút)

Nhanh gấp 412,5x

Các chỉ số vận hành nổi bật khác

Cấp phát đồng bộ VLAN 40 qua GitOps CI/CD: 88 giây (CI: 36s, CD & Backup: 41s, điều phối: 11s).

Thời gian phát hiện Drift: 27 giây (chỉ đích danh dòng sai lệch qua git diff).

Thời gian khôi phục sự cố tự động (MTTR): 77 giây (chỉ tác động thiết bị bị lệch changed=1, 7 thiết bị còn lại changed=0).

Tài nguyên tiêu thụ trên PNETLab (11 nút): 2% CPU (4 Cores), 18% RAM (~1,43 GB / 7.965 MB), 0% Swap.

👤 Tác giả

Sinh viên thực hiện: Trần Trung Nghĩa , Hồ Ngọc Long

Ngành: Kỹ thuật Điện tử – Viễn thông

Kho lưu trữ: DavidNghiaTran/wan-network-automation
