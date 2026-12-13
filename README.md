# Smart Campus and IoT Information Services Network (Case 13)

Simulasi dan perancangan arsitektur jaringan **Smart Campus** menggunakan **Cisco Packet Tracer 9** untuk mata kuliah *Computer Networks (Business-Oriented Information Systems Network Planning and Architecture)* — **Group PBI02**, **Faculty of Computer Science, UPN Veteran Jakarta (2026)**.

## 🏗️ Gambaran Umum Arsitektur

Topologi jaringan dirancang secara hierarkis dengan blok pengalamatan `10.13.0.0/16` untuk memisahkan zona pengguna, perangkat IoT, layanan server inti, dan manajemen jaringan:

* **Data Center / Core Layer:** `Core Router` (Cisco 2911) berfungsi sebagai gateway untuk `VLAN 40` (*Services Zone*: DHCP/DNS Server `10.13.40.2`, IoT Registration Server `10.13.40.3`, Access Control Server `10.13.40.4`) melalui `Switch3` dan `VLAN 50` (*Management Zone*: Admin PC `10.13.50.10`, SYSLOG Server `10.13.50.11`) melalui `Switch2`.
* **Building / Distribution Layer:** `Building Router` (Cisco 2911) menangani *inter-VLAN routing* (*router-on-a-stick* 802.1Q) untuk `VLAN 10` (*Smart Classroom*), `VLAN 20` (*Sensors*), `VLAN 30` (*Access Control*), `VLAN 60` (*FM-Staff*), dan `VLAN 70` (*Campus Users*), bertindak sebagai *DHCP Relay Agent* (`ip helper-address 10.13.40.2`), serta menegakkan kebijakan *Extended ACL*.
* **Access Layer:** `Access Switch` (2960-24TT), `Switch-PT VLAN Access Control`, `AP VLAN Smart Classroom`, dan `AP VLAN Sensors` yang menghubungkan sensor, aktuator, dan *workstation* pengguna.
* **Dynamic Routing:** **OSPF Area 0** dijalankan pada tautan *point-to-point* antar-*router* (`10.13.255.0/30`) dengan `passive-interface default` pada antarmuka yang menghadap ke VLAN klien/IoT.

## 👥 Peran Anggota (Group PBI02)

* **Nasywa Athiyyah Aufa (`2510512084`) — *Network Configuration***
  * Mengonfigurasi *router*, VLAN, pengalamatan IP, pengkabelan topologi, serta menyusun materi presentasi (PPT).
* **Adis Fawaz Guspandi (`2510512055`) — *IoT Application & Functional Testing***
  * Mengatur dashboard IoT, registrasi perangkat, aturan otomatisasi (*motion* & RFID), serta melakukan pengujian fungsional.
* **Kenny Tanna Haholongan Pandia (`2510512027`) — *Network Security & OAM Configuration***
  * Mengonfigurasi *Extended ACL* (`IOT-IN`, `ACCESS-IN`, `FM-IN`, `USER-IN`), akses manajemen SSHv2, pencatatan Syslog, serta verifikasi keamanan (*negative-path testing*).
* **Tiffana Ryadinka Zylastia (`2510512107`) — *Server & Endpoint Configuration***
  * Mengatur IP statis dan layanan server (DHCP/DNS, IoT, Syslog), konektivitas klien/perangkat IoT, serta dokumentasi validasi dan bukti pengujian.
