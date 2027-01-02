# kotsubu-pearl — phần mềm đào PearlHash không chính thức cho GPU NVIDIA (Windows và Linux)

[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [Русский](README.ru.md) | [Українська](README.uk.md) | [Español](README.es.md) | [Português (Brasil)](README.pt-BR.md) | [Türkçe](README.tr.md) | [한국어](README.ko.md) | **Tiếng Việt**

> Đây là bản dịch của README.md (tiếng Anh). Nếu có chỗ khác nhau, bản tiếng Anh là bản đúng.

**Không chính thức.** Đây là một dự án làm vì sở thích. Dự án không liên kết với dự án Pearl, NVIDIA hay bất kỳ
pool đào nào, và cũng không được các bên đó công nhận hay hậu thuẫn.

Phần mềm dựa trên *blackwell_pearl_miner* (bpm) của những người đóng góp cho bpm (giấy phép ISC), có chỉnh sửa của kotsubu.
https://github.com/pushsoftnow/blackwell_pearl_miner

Mọi share đều được kiểm tra bằng trình xác minh chính thức của Pearl (`zk-pow`) trước khi gửi lên pool.

Để đặt câu hỏi và báo lỗi, vui lòng dùng trang Issues của dự án này trên GitHub: https://github.com/akabone-kotsubu/kotsubu-pearl/issues

## Trong gói này có gì

| Tệp | Nội dung |
|---|---|
| `kotsubu-pearl.exe` | Phần mềm đào. Đây là một tệp duy nhất: nó không cần tệp nào khác đặt bên cạnh. |
| `start-example.bat` | Tệp khởi động mẫu. Hãy sao chép tệp này, điền pool và ví của bạn vào bản sao, rồi nhấp đúp vào bản sao. |
| `README.md` | Bản gốc tiếng Anh của tệp README này (`README.<language>.md`: các bản dịch). |
| `LICENSE` | Giấy phép của phần mềm này (ISC). |
| `THIRD_PARTY_NOTICES.md` | Các thành phần mà phần mềm sử dụng (Pearl, CUTLASS, CUDA runtime). |
| `THIRD_PARTY_LICENSES.txt` | Nội dung giấy phép của các thư viện Rust được liên kết vào phần mềm. |
| `SHA256SUMS.txt` | SHA-256 của các tệp trong gói này. |

Bảng này cho thấy gói Windows. Gói Linux có ba tệp khác thay cho hai tệp đầu tiên trong bảng: xem "Linux" bên dưới.

## Yêu cầu

* Windows 10 hoặc 11, 64-bit
* GPU NVIDIA GeForce RTX dòng 50 (compute capability 12.0), còn trống ít nhất 2 GiB bộ nhớ GPU
* Driver đồ họa NVIDIA bản mới (bản có hỗ trợ CUDA 12.8 trở lên). **Không** cần cài CUDA Toolkit.

Mới chỉ thử trên một card dòng RTX 50. Các card khác cùng dòng dự kiến chạy được nhưng chưa được thử.
Lần thử gần nhất dùng driver NVIDIA 621.47.

Bản này chỉ dành cho dòng RTX 50. Bản này không chứa mã cho các card đời cũ hơn (dòng RTX 40 trở về trước).

Với Linux, xem "Linux" bên dưới.

## Trước khi bắt đầu

* **Kiểm tra tệp tải về.** Trong PowerShell, lệnh `Get-FileHash .\kotsubu-pearl.exe` phải in ra đúng SHA-256 ghi trong
  `SHA256SUMS.txt` (trong Command Prompt kiểu cũ: `certutil -hashfile kotsubu-pearl.exe SHA256`).
  Chỉ tải từ https://github.com/akabone-kotsubu/kotsubu-pearl/releases.
* **Phần mềm diệt virus.** Phần mềm đào thường bị phần mềm diệt virus cảnh báo, bất kể ai viết ra. Đừng tắt phần
  mềm diệt virus. Nếu nó cảnh báo, hãy kiểm tra mã hash như trên rồi tự quyết định.
* **Cảnh báo của Windows.** `kotsubu-pearl.exe` không có chữ ký số. Khi bạn chạy một bản tải về lần đầu, Windows có thể
  hiện "Windows protected your PC". Hãy kiểm tra mã hash như trên trước khi quyết định chạy.
* **Nhiệt độ và điện năng.** Khi đào, GPU chạy hết tải liên tục. Hãy theo dõi nhiệt độ và công suất tiêu thụ.
  Khi GPU đạt 85 °C, phần mềm tự dừng đào và thoát (`--max-temp`). Phần mềm không thay đổi giới hạn công suất của GPU, cũng không thay đổi xung nhịp của GPU.

## Bắt đầu nhanh

1. Mở PowerShell trong thư mục chứa `kotsubu-pearl.exe`.

2. Chạy phần tự kiểm tra có sẵn. Nó chạy ngoại tuyến, không cần pool hay ví, và mất khoảng mười giây:

   ```powershell
   .\kotsubu-pearl.exe --self-test
   ```

   Đầu ra phải kết thúc bằng `self-test passed`. Nếu không, đừng đào bằng bản này trên máy này.

3. Bắt đầu đào. Hãy lấy địa chỉ pool từ chính trang của pool:

   ```powershell
   .\kotsubu-pearl.exe --pool HOST:PORT --wallet YOUR_ADDRESS --worker rig1
   ```

   `YOUR_ADDRESS` là thông tin pool yêu cầu (địa chỉ Pearl hoặc ID tài khoản của bạn tại pool). `rig1` là tên bất kỳ
   đặt cho máy này.

   Một số pool không đọc `--worker` mà đọc tên được viết sau địa chỉ, theo dạng `YOUR_ADDRESS/rig1`. Nếu trang của
   pool hiển thị một tên mà bạn không đặt, hãy viết `--wallet YOUR_ADDRESS/rig1` (có thể giữ nguyên `--worker`). Trang
   của chính pool đó cho biết pool cần dạng nào.

   Thay vì gõ lệnh mỗi lần, bạn có thể sao chép `start-example.bat`, dùng một trình soạn thảo văn bản để điền
   các giá trị giống như trên vào bản sao, rồi nhấp đúp vào bản sao.

4. Dừng bằng Ctrl+C. Phần mềm hoàn thành bước đang chạy và chờ các phản hồi cuối cùng của pool. Nhấn Ctrl+C lần
   nữa để thoát ngay.

## Tùy chọn

| Tùy chọn | Ý nghĩa |
|---|---|
| `--pool URL` | Địa chỉ pool: `HOST:PORT`, `stratum+tcp://HOST:PORT` hoặc `stratum+ssl://HOST:PORT` (TLS). Ghi thêm tùy chọn này một lần nữa cho mỗi pool dự phòng |
| `--wallet`, `--worker` | Thông tin pool yêu cầu khi đăng nhập |
| `--password TEXT` | Mật khẩu của pool, nếu pool yêu cầu. Khi không có tùy chọn này, phần mềm dùng biến môi trường `POOL_PASSWORD` nếu biến đó đã được đặt, và dùng `x` nếu chưa được đặt |
| `--seconds N` | Dừng sau N giây đào, hoặc khi pool không gửi công việc nào trong N giây đầu tiên (mặc định: không giới hạn) |
| `--device N` | Số thứ tự GPU (mặc định 0) |
| `--list-devices` | Liệt kê các GPU kèm số thứ tự dùng cho `--device`, rồi thoát |
| `--max-temp C` | Dừng đào và thoát khi GPU đạt nhiệt độ này (mặc định 85 °C) |
| `--resume-temp C` | Với tùy chọn này, phần mềm không thoát khi chạm `--max-temp`: nó chờ, rồi đào tiếp khi GPU đã nguội xuống đến nhiệt độ ghi ở đây. Mỗi lần chờ kéo dài ít nhất một phút, và thời gian chờ dài thêm mỗi khi lại chạm giới hạn không lâu sau khi việc đào bắt đầu lại. |
| `--max-rejects N` | Đăng nhập lại vào pool sau N share bị từ chối liên tiếp (mặc định 10; 0 = không bao giờ) |
| `--watchdog-seconds N` | Kết thúc với mã thoát 4 khi việc đào không tiến triển trong N giây, ví dụ vì GPU đã ngừng phản hồi (mặc định 300; 0 = tắt) |
| `--api-port PORT` | Trạng thái dạng JSON tại `http://127.0.0.1:PORT/` (mặc định tắt; chỉ từ máy tính này, chỉ đọc) |
| `--background` | Tạm dừng khi chương trình khác đang tính toán trên GPU. Trên Windows, trong lúc chạy với tùy chọn này, phần mềm còn đặt các tác vụ GPU của chính nó ở mức ưu tiên thấp nhất, để tác vụ của các chương trình khác được chạy trước. Việc này không thay đổi thiết lập nào của Windows, và mức ưu tiên thấp này hết hiệu lực khi phần mềm thoát. |
| `--tune` | Đo một lần trên GPU của bạn thời gian chạy của các biến thể kernel đi kèm phần mềm, và từ đó về sau dùng biến thể nhanh nhất |
| `--log PATH` | Nhật ký sự kiện dạng các dòng JSON (mặc định `logs\kotsubu-pearl-<time>.jsonl`) |
| `--cpu` | Đào bằng CPU thay vì GPU (thử nghiệm, chậm hơn GPU rất nhiều; cần AVX2) |
| `--json` | In các sự kiện dưới dạng các dòng JSON thay cho màn hình hiển thị thông thường (dành cho công cụ giám sát) |

`.\kotsubu-pearl.exe --help` liệt kê thêm các tùy chọn khác.

Mã thoát của `kotsubu-pearl.exe` cho một script biết việc đào đã kết thúc như thế nào:

| Mã thoát | Ý nghĩa |
|---|---|
| 0 | Bạn đã nhấn Ctrl+C một lần, hoặc thời gian của `--seconds` đã hết và pool đã chấp nhận ít nhất một share |
| 1 | Có lỗi. Chương trình cũng kết thúc bằng mã này với một số loại lỗi trong các tùy chọn trên dòng lệnh |
| 2 | Các lỗi khác trong các tùy chọn trên dòng lệnh, ví dụ một tùy chọn không tồn tại; hoặc thời gian của `--seconds` đã hết và pool chưa chấp nhận share nào |
| 3 | GPU đã chạm giới hạn của `--max-temp`, hoặc giới hạn công suất của GPU khác với giá trị đặt bằng `--power-limit` |
| 4 | Việc đào không tiến triển trong suốt thời gian của `--watchdog-seconds` |
| 130 | Bạn đã nhấn Ctrl+C lần thứ hai |

Với `stratum+ssl://`, chứng chỉ của pool được kiểm tra dựa trên các tổ chức cấp chứng chỉ công khai và dựa trên
tên máy chủ. Không có tùy chọn nào để bỏ qua bước kiểm tra này: pool dùng chứng chỉ tự ký sẽ bị từ chối.

Theo mặc định, phần mềm không mở cổng nào cho kết nối đến. Với `--api-port PORT`, phần mềm cung cấp trạng thái
dạng JSON tại `http://127.0.0.1:PORT/` (tốc độ, share, pool, nhiệt độ GPU). Chỉ các chương trình trên máy tính
này truy cập được, chỉ đọc (không thể dừng hay thay đổi gì qua đó), và địa chỉ ví không được hiển thị (địa chỉ được thay bằng
cùng một chuỗi che như trong nhật ký sự kiện). Công cụ giám sát cũng có thể đọc đầu ra của `--json` hoặc nhật ký sự kiện.

## Nhiều hơn một GPU

Một tiến trình `kotsubu-pearl.exe` đào trên một GPU. Trên máy có nhiều GPU, hãy chạy mỗi GPU một tiến trình: `--device 0`,
`--device 1`, v.v. Với `start-example.bat`, hãy tạo cho mỗi GPU một bản sao của tệp và ghi tùy chọn đó vào dòng `EXTRA` của từng bản sao.
Hãy đặt cho mỗi tiến trình một tên `--worker` riêng, để pool hiển thị chúng riêng biệt. Cũng hãy đặt cho mỗi tiến trình một tệp `--log` riêng.
Với pool đọc tên được viết sau địa chỉ (xem "Bắt đầu nhanh"), hãy viết sau địa chỉ một tên riêng cho mỗi tiến trình.

Việc này chưa được thử trên máy có nhiều hơn một GPU.

## Linux

Gói Linux, `kotsubu-pearl-0.1.4-linux64.tar.gz`, chứa cùng một phần mềm đào. Phần còn lại của tệp README này
cũng áp dụng cho gói đó. Mục này liệt kê những điểm khác biệt.

**Mới chỉ kiểm tra trên WSL2.** Bản Linux đã được dựng và thử trên WSL2 (Ubuntu 24.04 bên trong Windows,
với driver NVIDIA của Windows). Chưa có ai chạy bản này trên máy tính khởi động trực tiếp vào Linux, và cũng chưa
có ai chạy bản này trên hệ điều hành dành cho việc đào. Xin hãy coi bản này là bản thử nghiệm.

### Trong gói Linux có gì

| Tệp | Nội dung |
|---|---|
| `kotsubu-pearl` | Phần mềm đào. Đây là một tệp duy nhất: nó không cần tệp nào khác đặt bên cạnh. |
| `start-example.sh` | Tệp khởi động mẫu. Hãy sao chép tệp này, điền pool và ví của bạn vào bản sao, rồi chạy bản sao. |
| `kotsubu-pearl.service.example` | Một unit người dùng mẫu của systemd, dùng để chạy phần mềm đào dưới dạng dịch vụ. |

Các tệp còn lại giống như trong gói Windows.

### Yêu cầu trên Linux

* Linux 64-bit trên CPU x86-64, có glibc 2.34 trở lên (ví dụ Ubuntu 22.04 hoặc mới hơn)
* GPU như đã liệt kê trong "Yêu cầu" ở trên, kèm driver NVIDIA cho Linux (bản có hỗ trợ CUDA 12.8 trở lên).
  **Không** cần cài CUDA Toolkit.
* Không cần quyền root. Phần mềm đào không yêu cầu quyền này.

### Kiểm tra tệp tải về và giải nén

```bash
sha256sum kotsubu-pearl-0.1.4-linux64.tar.gz
tar -xzf kotsubu-pearl-0.1.4-linux64.tar.gz
cd kotsubu-pearl-0.1.4-linux64
sha256sum -c SHA256SUMS.txt
```

Lệnh đầu tiên phải in ra đúng SHA-256 hiển thị trên trang phát hành. Lệnh cuối cùng phải in ra `OK` cho mọi tệp.
Chỉ tải từ https://github.com/akabone-kotsubu/kotsubu-pearl/releases.

### Khởi động

```bash
./kotsubu-pearl --self-test
./kotsubu-pearl --pool HOST:PORT --wallet YOUR_ADDRESS --worker rig1
```

Phần tự kiểm tra phải kết thúc bằng `self-test passed`. Nếu không, đừng đào bằng bản này trên máy này.
Dừng phần mềm đào bằng Ctrl+C, giống như trên Windows.

Thay vì gõ lệnh mỗi lần, bạn có thể sao chép `start-example.sh` (ví dụ thành `start.sh`), dùng một trình soạn thảo
văn bản để điền các giá trị giống như trên vào bản sao, rồi chạy bản sao bằng `sh start.sh`. Để chạy phần mềm đào
dưới dạng dịch vụ, hãy xem những dòng đầu tiên của `kotsubu-pearl.service.example`.

### Những điểm khác biệt còn lại

* Ở những chỗ tệp README này ghi `kotsubu-pearl.exe`, tệp trên Linux là `kotsubu-pearl`. Hãy chạy nó bằng `./kotsubu-pearl`.
* Thư viện kernel cho GPU được nạp từ bộ nhớ: phần mềm đào không ghi tệp thư viện nào ra thư mục tạm.
* Kết quả của `--tune` được ghi vào `~/.cache/kotsubu-pearl/tune.json`. Nếu `XDG_CACHE_HOME` đã được đặt, thay vào đó
  kết quả được ghi vào `$XDG_CACHE_HOME/kotsubu-pearl/tune.json`.
* Nhật ký sự kiện là `logs/kotsubu-pearl-<time>.jsonl` trong thư mục hiện tại.
* Các lưu ý về phần mềm diệt virus và về cảnh báo của Windows không áp dụng.
* `--background` không dùng được trên WSL (Linux bên trong Windows). Ở đó driver NVIDIA không phân biệt phần việc của chính
  phần mềm đào với phần việc của chương trình khác, nên nếu chạy với tùy chọn này thì phần mềm đào sẽ tạm dừng hết lần này đến lần khác do phần việc của chính nó.
  Trên WSL, phần mềm đào từ chối khởi động khi có `--background`. Nếu bạn muốn dùng `--background` trên máy tính Windows, hãy dùng gói Windows.
* Trên máy tính khởi động trực tiếp vào Linux, chưa có ai chạy bản này với `--background`.
* Bản Linux có thêm một tùy chọn, `--priority PATH`: phần mềm đào tạm dừng trong lúc chương trình được chỉ định
  đang tính toán trên GPU. Trên WSL tùy chọn này không hoạt động: driver NVIDIA ở đó không cho biết chương trình nào
  đang tính toán trên GPU, nên phần mềm đào không tạm dừng vì chương trình được chỉ định, hoặc tạm dừng trong chốc lát
  rồi đào tiếp trong khi chương trình đó vẫn đang tính toán. Khi được khởi động với `--priority` trên WSL, phần mềm đào
  in ra một lưu ý rằng `--priority` không hoạt động ở đó. Trên máy tính khởi động trực tiếp vào Linux, chưa có ai chạy bản này với `--priority`.
* Khi báo lỗi, hãy cho biết bản phân phối Linux của bạn và phiên bản của nó, thay cho phiên bản Windows.

## Ý nghĩa của các dòng share

| Trên màn hình | Ý nghĩa |
|---|---|
| `SHARE ACCEPTED` | Pool đã chấp nhận share. |
| `SHARE STALE` | Khi share đến nơi, pool đã chuyển sang công việc tiếp theo. Không có gì sai: việc này thỉnh thoảng xảy ra ở mọi pool. |
| `SHARE REJECTED` | Pool từ chối share vì một lý do khác. Việc này lẽ ra không xảy ra. Nếu nó cứ lặp lại, hãy dừng đào và báo lỗi. Sau 10 lần liên tiếp, phần mềm tự đăng nhập lại vào pool (`--max-rejects`). |

Nếu mất kết nối tới pool, phần mềm sẽ thử lại vài giây một lần cho đến khi kết nối trở lại.

## Nếu có sự cố

| Bạn thấy gì | Cần làm gì |
|---|---|
| Cửa sổ đóng ngay khi bạn nhấp đúp vào `kotsubu-pearl.exe` | Phần mềm cần có tùy chọn. Hãy chạy nó từ PowerShell, hoặc từ một bản sao của `start-example.bat`. |
| Windows hiện "Windows protected your PC" | Tệp không có chữ ký số và Windows chưa từng gặp tệp này. Hãy kiểm tra SHA-256 trước, rồi tự quyết định. |
| `kotsubu-pearl.exe` hoặc `%TEMP%\kotsubu-pearl\pearlkernels-*.dll` biến mất | Phần mềm diệt virus của bạn đã loại bỏ nó. Xem "Trước khi bắt đầu". |
| `this build has no kernels for ...` | GPU không phải là card dòng RTX 50. Bản này không dùng được GPU đó. |
| `invalid device ordinal` | Không có GPU nào mang số đã ghi ở `--device`. GPU đầu tiên là số 0. |
| Một lỗi `CUDA ... failed` khác | Hãy cập nhật driver NVIDIA, khởi động lại máy và chạy lại `--self-test`. |
| `TLS handshake ... invalid peer certificate` | Chứng chỉ của pool không vượt qua bước kiểm tra. Hãy kiểm tra tên máy chủ, và kiểm tra xem cổng có đúng là cổng TLS (SSL) của pool không. |
| `pool did not authorize` | Pool không chấp nhận phiên đăng nhập. Hãy so `--wallet` và `--worker` với chính trang của pool. |
| `mining stopped: GPU temperature ...` | GPU đã chạm giới hạn của `--max-temp`. Hãy cải thiện việc tản nhiệt trước khi chạy lại. Trong trường hợp này kotsubu-pearl kết thúc với mã thoát 3, nên một script của riêng bạn dùng để khởi động lại kotsubu-pearl có thể phân biệt lần dừng này với lỗi và để kotsubu-pearl ở trạng thái dừng. Với `--resume-temp C`, phần mềm không kết thúc ở đây: nó chờ và đào tiếp khi GPU nguội xuống nhiệt độ đó. Đừng dùng tùy chọn này nếu bạn muốn phần mềm vẫn ở trạng thái dừng sau một sự cố tản nhiệt. |
| `WATCHDOG: mining made no progress ...` | GPU ngừng phản hồi nên phần mềm đã kết thúc với mã thoát 4. `start-example.bat` tự khởi động lại phần mềm (tối đa 5 lần). Nếu việc này cứ lặp lại, hãy cập nhật driver NVIDIA, đưa mọi thiết lập ép xung hay giảm điện áp của GPU trở về mặc định, và kiểm tra bộ nguồn của máy tính cùng tản nhiệt. |
| Phần lớn share là `SHARE STALE` | Hãy kiểm tra kết nối internet của bạn, hoặc chọn máy chủ pool gần bạn hơn. |
| Cửa sổ không hiện dòng mới | Cửa sổ đang giữ lại đầu ra của nó: điều này xảy ra khi bạn bấm vào trong cửa sổ và có chữ đang được chọn. Hãy nhấn Esc hoặc Enter. Trong lúc đó việc đào vẫn tiếp tục, và nhật ký sự kiện có đủ mọi dòng. |

Khi báo lỗi, vui lòng gửi kèm: dòng bắt đầu bằng `diag:` (phần mềm in dòng này sau khi có lỗi), tên GPU của bạn, phiên bản
Windows của bạn, lệnh bạn đã chạy (đã bỏ địa chỉ ví của bạn đi), và nhật ký sự kiện trong `logs\`.
Bản hướng dẫn báo lỗi cho biết có thể tìm từng mục nêu trên ở đâu và những gì bạn không được đăng:
https://github.com/akabone-kotsubu/kotsubu-pearl/blob/main/SUPPORT.md

## Phí nhà phát triển

Bản này đào cho nhà phát triển trong 1 % thời gian: cứ sau khoảng một giờ đào cho bạn, nó đào cho nhà phát triển trong 36 giây. Khi đào ở pool, theo chu kỳ đều đặn,
phần mềm mở một phiên đăng nhập thứ hai tại cùng pool đó (tên worker `devfee`) trong một khoảng thời gian ngắn rồi quay lại
phiên đăng nhập của bạn; trong lúc đó kết nối của bạn vẫn được giữ. Mỗi lần chuyển đều hiện trên màn hình và
trong nhật ký sự kiện (`fee_slice`).
Lần chuyển đầu tiên diễn ra khoảng 30 phút sau khi khởi động.
Việc tính thời gian bắt đầu lại từ 0 mỗi lần phần mềm khởi động. Một lần chạy kết thúc trước lần chuyển đầu tiên thì không có lần chuyển nào. Một lần chạy kết thúc không lâu sau lần chuyển đầu tiên thì đã đào cho nhà phát triển tối đa khoảng 2 % thời gian của lần chạy đó.
Thời gian phần mềm không đào thì không được tính, ví dụ thời gian máy tính ở chế độ ngủ, hoặc thời gian tạm dừng do tùy chọn `--resume-temp` hay `--background`. Nếu một trong hai tùy chọn này làm phần mềm tạm dừng trong lúc nó đang đào cho nhà phát triển thì việc đào cho nhà phát triển kết thúc ngay lúc đó, và phần còn lại của 36 giây sẽ không được đào bù về sau.
Tỷ lệ này là cố định trong bản này; không có tùy chọn nào để thay đổi hay tắt nó. Lệnh `.\kotsubu-pearl.exe --fee-info` in ra mức phí của bản này.
Địa chỉ của nhà phát triển không được hiển thị trên màn hình. Trong nhật ký sự kiện, địa chỉ đó được che giống như địa chỉ của chính bạn.

## Phần mềm ghi gì lên máy của bạn

* `%TEMP%\kotsubu-pearl\pearlkernels-*.dll` — thư viện kernel cho GPU. Tệp này được ghi ra từ `kotsubu-pearl.exe` ở lần khởi động đầu
  tiên, và được ghi ra lần nữa mỗi khi tệp bị thiếu hoặc khác với bản sao bên trong phần mềm.
  Một phiên bản mới của phần mềm có thư viện đã thay đổi sẽ ghi ra một tệp mới với tên khác, còn tệp cũ vẫn được giữ lại. Bạn có thể xóa các tệp cũ khi phần mềm không chạy.
* `%LOCALAPPDATA%\kotsubu-pearl\tune.json` — kết quả của `--tune`.
* `logs\kotsubu-pearl-<time>.jsonl` trong thư mục hiện tại — nhật ký sự kiện. Địa chỉ ví của bạn không được ghi vào đó: thay cho
  địa chỉ, nhật ký chỉ có phần tiền tố mà mọi địa chỉ Pearl đều có ở đầu, cùng với độ dài của địa chỉ, như trong `prl1...(63 characters)`. Tên đăng nhập ngắn hơn 8 ký tự (ví dụ một tên tài khoản pool ngắn) được ghi nguyên văn. Nhật ký vẫn có tên worker của bạn và địa chỉ của
  pool, vì vậy hãy đọc nhật ký trước khi chia sẻ. Khi chạy với `--background` hoặc `--priority`, nhật ký còn có tên của các chương trình đã khiến phần mềm tạm dừng (trên Linux, kèm cả thư mục).
* `accepted-pool-proof.json` trong thư mục của nhật ký sự kiện — share gần nhất được pool chấp nhận. Trong lúc phần mềm ghi tệp này, bên cạnh nó có một tệp tạm trong chốc lát (`accepted-pool-proof.json.<number>.tmp`).

Phần mềm chỉ kết nối tới pool hoặc các pool mà bạn chỉ định. Phần mềm không kiểm tra bản cập nhật và không gửi dữ liệu sử dụng.

## Tình trạng

Những gì đã kiểm tra và chưa kiểm tra:

* Đã kiểm tra: phần tự kiểm tra, và việc đào ở ba pool, trên một card dòng RTX 50: ở pool thứ nhất qua TCP không
  mã hóa và qua TLS (lần chạy dài nhất: 2 giờ), ở pool thứ hai và pool thứ ba qua TCP không mã hóa, 15 phút ở mỗi pool trong hai pool này.
* Mới chỉ kiểm tra trên một pool kiểm thử tích hợp sẵn trong phần mềm, chưa kiểm tra trên pool thật: việc kết nối lại sau
  khi mất kết nối.
* `--background` mới chỉ được kiểm tra trên một máy tính duy nhất chạy Windows 11. Trên một pool kiểm thử tích hợp sẵn trong
  phần mềm, một chương trình khác đã 13 lần bắt đầu tính toán trên GPU, và lần nào phần mềm cũng tạm dừng. Ở pool thứ
  nhất, việc này xảy ra 6 lần: lần nào phần mềm cũng tạm dừng, và sau mỗi lần tạm dừng, share lại được chấp nhận.
* Chính bản Windows đã chạy ở pool thứ nhất trong 35 phút qua TLS, với `--background`. Trong 35 phút đó, bản Windows đã một lần chuyển sang
  phiên đăng nhập thu phí rồi quay lại. Ở phiên đăng nhập của người dùng, mọi share đều được chấp nhận, trừ một share; share đó đến nơi khi pool đã chuyển sang công việc tiếp theo (`SHARE STALE`). Trong 36 giây ở phiên đăng nhập thu phí, không có share nào được tìm thấy. Các lần chạy còn lại được thực hiện bằng một số
  bản dựng trước đó.
* Bản Linux: mới chỉ kiểm tra trên WSL2 (phần tự kiểm tra, một pool kiểm thử tích hợp sẵn trong phần mềm, và một lần chạy ở pool
  thứ nhất trong 35 phút qua TLS). Trong 35 phút đó, bản Linux đã một lần chuyển sang phiên đăng nhập thu phí rồi quay lại.
  Ở phiên đăng nhập của người dùng, mọi share đều được chấp nhận. Ở phiên đăng nhập thu phí, có một share được tìm thấy, và share đó đã được chấp nhận. Chưa có ai chạy bản Linux trên máy tính khởi động trực tiếp vào Linux.
* Chưa kiểm tra: chạy lâu hơn 2 giờ, các pool khác, các GPU khác, nhiều hơn một GPU,
  máy chưa từng cài CUDA Toolkit và cũng chưa từng cài Visual Studio.

Xin hãy coi đây là một bản dựng ở giai đoạn đầu.

## Giấy phép

ISC, xem `LICENSE`. Các thành phần của bên thứ ba giữ giấy phép riêng: xem `THIRD_PARTY_NOTICES.md` và
`THIRD_PARTY_LICENSES.txt`.

Phần mềm được cung cấp nguyên trạng, không có bảo hành. Bạn tự chịu rủi ro khi sử dụng.
