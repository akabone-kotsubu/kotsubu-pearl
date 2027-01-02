# kotsubu-pearl — NVIDIA GPU'ları için resmî olmayan bir PearlHash madencisi (Windows ve Linux)

[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [Русский](README.ru.md) | [Українська](README.uk.md) | [Español](README.es.md) | [Português (Brasil)](README.pt-BR.md) | **Türkçe** | [한국어](README.ko.md) | [Tiếng Việt](README.vi.md)

> Bu, README.md dosyasının (İngilizce) çevirisidir. Aralarında fark varsa İngilizce metin geçerlidir.

**Resmî değildir.** Bu bir hobi projesidir. Bu proje Pearl projesiyle, NVIDIA'yla veya herhangi bir madencilik
havuzuyla bağlantılı değildir ve bunların hiçbiri tarafından onaylanmamıştır.

*blackwell_pearl_miner* (bpm) projesine katkıda bulunanların geliştirdiği yazılıma (ISC lisansı) dayanır ve kotsubu
tarafından yapılan değişiklikleri içerir.
https://github.com/pushsoftnow/blackwell_pearl_miner

Her pay, havuza gönderilmeden önce resmî Pearl doğrulayıcısı (`zk-pow`) ile denetlenir.

Sorular ve hata bildirimleri için lütfen bu projenin GitHub'daki Issues sayfasını kullanın: https://github.com/akabone-kotsubu/kotsubu-pearl/issues

## Bu pakette neler var

| Dosya | Ne olduğu |
|---|---|
| `kotsubu-pearl.exe` | Madenci. Tek bir dosyadır: yanında başka hiçbir dosyaya ihtiyaç duymaz. |
| `start-example.bat` | Örnek bir başlatma dosyası. Kopyalayın, kopyaya havuzunuzu ve cüzdanınızı yazın ve kopyaya çift tıklayın. |
| `README.md` | Bu açıklamanın İngilizce aslı (`README.<language>.md`: çeviriler). |
| `LICENSE` | Bu programın lisansı (ISC). |
| `THIRD_PARTY_NOTICES.md` | Bu programın dayandığı bileşenler (Pearl, CUTLASS, CUDA çalışma zamanı). |
| `THIRD_PARTY_LICENSES.txt` | Programa dahil edilen Rust kitaplıklarının lisans metinleri. |
| `SHA256SUMS.txt` | Bu paketteki dosyaların SHA-256 değerleri. |

Tablo Windows paketini gösterir. Linux paketinde, tablodaki ilk iki dosyanın yerine başka üç dosya vardır: aşağıdaki "Linux" bölümüne bakın.

## Gereksinimler

* Windows 10 veya 11, 64 bit
* NVIDIA GeForce RTX 50 serisi GPU (compute capability 12.0) ve en az 2 GiB boş GPU belleği
* Güncel bir NVIDIA grafik sürücüsü (CUDA 12.8 veya daha yenisini destekleyen bir sürücü). CUDA Toolkit **gerekmez**.

Tek bir RTX 50 serisi kartta denenmiştir. Serinin diğer kartlarında da çalışması beklenir, ancak bunlar
denenmemiştir.
Son deneme NVIDIA sürücüsü 621.47 ile yapılmıştır.

Bu derleme yalnızca RTX 50 serisi içindir. Daha eski kartlar (RTX 40 serisi ve öncesi) için kod içermez.

Linux için aşağıdaki "Linux" bölümüne bakın.

## Başlamadan önce

* **İndirdiğiniz dosyayı doğrulayın.** PowerShell'de `Get-FileHash .\kotsubu-pearl.exe` komutu, `SHA256SUMS.txt` içindeki
  SHA-256 değerini yazdırmalıdır (eski komut isteminde: `certutil -hashfile kotsubu-pearl.exe SHA256`).
  Yalnızca şuradan indirin: https://github.com/akabone-kotsubu/kotsubu-pearl/releases.
* **Antivirüs.** Madencilik programları, kim yazmış olursa olsun, antivirüs yazılımları tarafından sıkça
  işaretlenir. Antivirüsünüzü kapatmayın. İtiraz ederse yukarıdaki hash denetimini yapın ve kararı kendiniz verin.
* **Windows uyarısı.** `kotsubu-pearl.exe` dosyasında kod imzası yoktur. İndirilen bir kopyayı ilk kez başlattığınızda Windows
  "Windows protected your PC" ("Windows kişisel bilgisayarınızı korudu") iletisini gösterebilir. Çalıştırmaya karar
  vermeden önce yukarıdaki hash denetimini yapın.
* **Isı ve güç.** Madencilik, GPU'yu sürekli tam yük altında tutar. Sıcaklığı ve güç tüketimini izleyin. GPU 85 °C'ye ulaştığında
  madenci kendiliğinden madenciliği durdurur ve sonlanır (`--max-temp`). GPU'nun ne güç sınırını ne de saat hızlarını değiştirir.

## Hızlı başlangıç

1. `kotsubu-pearl.exe` dosyasının bulunduğu klasörde PowerShell'i açın.

2. Yerleşik kendi kendine testi çalıştırın. Çevrimdışı çalışır, havuz ve cüzdan gerektirmez ve yaklaşık on saniye
   sürer:

   ```powershell
   .\kotsubu-pearl.exe --self-test
   ```

   `self-test passed` ile bitmelidir. Böyle bitmezse bu bilgisayarda bu derlemeyle madencilik yapmayın.

3. Madenciliği başlatın. Havuz adresini havuzunuzun kendi sayfasından alın:

   ```powershell
   .\kotsubu-pearl.exe --pool HOST:PORT --wallet YOUR_ADDRESS --worker rig1
   ```

   `YOUR_ADDRESS`, havuzunuzun istediği değerdir (bir Pearl adresi veya bir havuz hesap kimliği). `rig1`, bu
   bilgisayar için herhangi bir addır.

   Bazı havuzlar `--worker` değerini okumaz: adresin arkasına yazılan adı okur, örneğin `YOUR_ADDRESS/rig1`.
   Havuzunuzun sayfası sizin vermediğiniz bir ad gösteriyorsa `--wallet YOUR_ADDRESS/rig1` yazın (`--worker` olduğu
   gibi kalabilir). Havuzun hangi biçimi istediği kendi sayfasında belirtilir.

   Komutu her seferinde yazmak yerine `start-example.bat` dosyasını kopyalayabilir, aynı değerleri bir metin
   düzenleyiciyle kopyaya yazabilir ve kopyaya çift tıklayabilirsiniz.

4. Ctrl+C ile durdurun. Madenci, devam eden adımı bitirir ve havuzun son yanıtlarını bekler.
   İkinci bir Ctrl+C programı hemen kapatır.

## Seçenekler

| Seçenek | Anlamı |
|---|---|
| `--pool URL` | Havuz adresi: `HOST:PORT`, `stratum+tcp://HOST:PORT` veya `stratum+ssl://HOST:PORT` (TLS). Her yedek havuz için seçeneği yeniden verin |
| `--wallet`, `--worker` | Oturum açılırken havuzun istediği değerler |
| `--password TEXT` | Havuz parolası, havuzunuz isterse. Bu seçenek verilmezse madenci, `POOL_PASSWORD` ortam değişkeni ayarlıysa onun değerini, ayarlı değilse `x` değerini kullanır |
| `--seconds N` | N saniye madencilik yaptıktan sonra ya da havuz ilk N saniye içinde hiç iş göndermediğinde durur (varsayılan: sınırsız) |
| `--device N` | GPU numarası (varsayılan 0) |
| `--list-devices` | GPU'ları `--device` için numaralarıyla listeler ve sonlanır |
| `--max-temp C` | Bu GPU sıcaklığında madenciliği durdurur ve sonlanır (varsayılan 85 °C) |
| `--resume-temp C` | Bu seçenekle madenci `--max-temp` değerinde sonlanmaz: bekler ve GPU burada verilen sıcaklığa kadar soğuyunca madenciliğe devam eder. Bir bekleme en az bir dakika sürer; madencilik yeniden başladıktan kısa süre sonra sınıra yeniden ulaşıldığı her seferde bekleme uzar. |
| `--max-rejects N` | Art arda N pay reddedilirse havuzda yeniden oturum açar (varsayılan 10; 0 = hiçbir zaman) |
| `--watchdog-seconds N` | Madencilik N saniye boyunca ilerlemezse, örneğin GPU yanıt vermeyi bıraktığı için, çıkış kodu 4 ile sonlanır (varsayılan 300; 0 = kapalı) |
| `--api-port PORT` | Durumu `http://127.0.0.1:PORT/` adresinde JSON olarak sunar (varsayılan olarak kapalı; yalnızca bu bilgisayardan, salt okunur) |
| `--background` | Başka bir program GPU'da hesaplama yaparken madenci duraklar. Windows'ta madenci, bu seçenekle çalıştığı sürece ayrıca GPU'daki kendi işine en düşük önceliği verir; böylece diğer programların işi önce yapılır. Bu, hiçbir Windows ayarını değiştirmez; düşük öncelik, madenci sonlanınca kalkar. |
| `--tune` | Programla birlikte gelen kernel türlerini GPU'nuzda bir kez ölçer ve o andan itibaren en hızlısını kullanır |
| `--log PATH` | JSON satırları biçiminde olay günlüğü (varsayılan `logs\kotsubu-pearl-<time>.jsonl`) |
| `--cpu` | GPU yerine işlemcide madencilik yapar (deneysel, GPU'dan çok daha yavaş; AVX2 gerekir) |
| `--json` | Olayları normal ekran çıktısı yerine JSON satırları olarak yazdırır (izleme araçları için) |

`.\kotsubu-pearl.exe --help` daha fazla seçenek listeler.

`kotsubu-pearl.exe` programının çıkış kodu, bir betiğe bir madencilik çalıştırmasının nasıl bittiğini bildirir:

| Çıkış kodu | Anlamı |
|---|---|
| 0 | Ctrl+C'ye bir kez bastınız; ya da `--seconds` süresi doldu ve havuz o ana kadar en az bir pay kabul etmişti |
| 1 | Bir hata. Komut satırındaki seçeneklerde yapılan bazı hatalarda da program bu kodla sonlanır |
| 2 | Komut satırındaki seçeneklerde yapılan diğer hatalar, örneğin var olmayan bir seçenek; ya da `--seconds` süresi doldu ve havuz o ana kadar hiç pay kabul etmemişti |
| 3 | GPU, `--max-temp` sınırına ulaştı veya GPU'nun güç sınırı `--power-limit` ile verilen değerden farklıydı |
| 4 | Madencilik, `--watchdog-seconds` süresi boyunca ilerlemedi |
| 130 | Ctrl+C'ye ikinci kez bastınız |

`stratum+ssl://` kullanıldığında havuzun sertifikası, genel (public) sertifika yetkililerine ve ana bilgisayar adına göre
denetlenir. Bu denetimi atlamak için bir seçenek yoktur: kendinden imzalı sertifika kullanan bir havuz reddedilir.

Varsayılan olarak madenci gelen bağlantılar için port açmaz. `--api-port PORT` ile durumunu
`http://127.0.0.1:PORT/` adresinde JSON olarak sunar (hız, paylar, havuz, GPU sıcaklığı). Ona yalnızca bu
bilgisayardaki programlar erişebilir, salt okunurdur (onun üzerinden hiçbir şey durdurulamaz veya
değiştirilemez) ve cüzdan adresi gösterilmez (yerini olay günlüğündekiyle aynı maske alır). Bir izleme aracı
`--json` çıktısını veya olay günlüğünü de okuyabilir.

## Birden fazla GPU

Bir `kotsubu-pearl.exe` işlemi tek bir GPU'da madencilik yapar. Birden çok GPU'su olan bir bilgisayarda her GPU için bir işlem
başlatın: `--device 0`, `--device 1` ve böyle devam eder. `start-example.bat` dosyasını kullanıyorsanız her GPU için
dosyanın bir kopyasını oluşturun ve seçeneği her kopyanın `EXTRA` satırına yazın. Havuzun onları ayrı göstermesi için
her işleme kendi `--worker` adını verin. Her birine kendi `--log` dosyasını da verin.
Adresin arkasına yazılan adı okuyan bir havuzda ("Hızlı başlangıç" bölümüne bakın) her işlem için adresin arkasına
ayrı bir ad yazın.

Bu, birden fazla GPU'su olan bir bilgisayarda denenmemiştir.

## Linux

Linux paketi `kotsubu-pearl-0.1.4-linux64.tar.gz`, aynı madenciyi içerir. Bu açıklamanın geri kalanı onun için de
geçerlidir. Bu bölümde farklı olanlar sıralanır.

**Yalnızca WSL2 altında denetlendi.** Linux derlemesi WSL2 altında (Windows içinde Ubuntu 24.04, Windows NVIDIA
sürücüsüyle) derlenmiş ve denenmiştir. Doğrudan Linux ile açılan bir bilgisayarda çalıştırılmamıştır, bir madencilik
işletim sisteminde de çalıştırılmamıştır. Lütfen bunu deneysel olarak değerlendirin.

### Linux paketinde neler var

| Dosya | Ne olduğu |
|---|---|
| `kotsubu-pearl` | Madenci. Tek bir dosyadır: yanında başka hiçbir dosyaya ihtiyaç duymaz. |
| `start-example.sh` | Örnek bir başlatma dosyası. Kopyalayın, kopyaya havuzunuzu ve cüzdanınızı yazın ve kopyayı çalıştırın. |
| `kotsubu-pearl.service.example` | Madenciyi hizmet olarak çalıştırmak için örnek bir systemd kullanıcı birimi. |

Diğer dosyalar Windows paketindekilerle aynıdır.

### Linux'ta gereksinimler

* x86-64 işlemcide çalışan, glibc 2.34 veya daha yenisini içeren 64 bit Linux (örneğin Ubuntu 22.04 veya sonrası)
* Yukarıdaki "Gereksinimler" bölümünde belirtilen bir GPU ve Linux için NVIDIA sürücüsü (CUDA 12.8 veya daha yenisini destekleyen bir sürücü).
  CUDA Toolkit **gerekmez**.
* Root yetkisi gerekmez. Madenci bu yetkiyi istemez.

### İndirdiğiniz dosyayı doğrulayın ve paketi açın

```bash
sha256sum kotsubu-pearl-0.1.4-linux64.tar.gz
tar -xzf kotsubu-pearl-0.1.4-linux64.tar.gz
cd kotsubu-pearl-0.1.4-linux64
sha256sum -c SHA256SUMS.txt
```

İlk komut, sürüm sayfasında gösterilen SHA-256 değerini yazdırmalıdır. Son komut her dosya için `OK` yazdırmalıdır.
Yalnızca şuradan indirin: https://github.com/akabone-kotsubu/kotsubu-pearl/releases.

### Başlatma

```bash
./kotsubu-pearl --self-test
./kotsubu-pearl --pool HOST:PORT --wallet YOUR_ADDRESS --worker rig1
```

Kendi kendine test `self-test passed` ile bitmelidir. Böyle bitmezse bu bilgisayarda bu derlemeyle madencilik yapmayın.
Madenciyi, Windows'ta olduğu gibi Ctrl+C ile durdurun.

Komutu her seferinde yazmak yerine `start-example.sh` dosyasını kopyalayabilir (örneğin `start.sh` olarak), aynı
değerleri bir metin düzenleyiciyle kopyaya yazabilir ve kopyayı `sh start.sh` ile çalıştırabilirsiniz. Madenciyi hizmet
olarak çalıştırmak için `kotsubu-pearl.service.example` dosyasının ilk satırlarına bakın.

### Başka neler farklı

* Bu açıklamada `kotsubu-pearl.exe` yazan yerlerde Linux'taki dosyanın adı `kotsubu-pearl` olur. Onu `./kotsubu-pearl` olarak başlatın.
* GPU kernel kitaplığı bellekten yüklenir: madenci geçici bir klasöre hiçbir kitaplık dosyası yazmaz.
* `--tune` sonucu `~/.cache/kotsubu-pearl/tune.json` dosyasına yazılır. `XDG_CACHE_HOME` ayarlıysa bunun yerine
  `$XDG_CACHE_HOME/kotsubu-pearl/tune.json` dosyasına yazılır.
* Olay günlüğü, geçerli klasördeki `logs/kotsubu-pearl-<time>.jsonl` dosyasıdır.
* Antivirüs yazılımlarına ve Windows uyarısına ilişkin notlar geçerli değildir.
* `--background` seçeneği WSL (Windows içinde Linux) altında kullanılamaz. Orada NVIDIA sürücüsü, madencinin kendi
  işini başka bir programın işinden ayırt etmez; bu nedenle madenci bu seçenekle çalışsaydı kendi işi yüzünden tekrar
  tekrar duraklardı. Madenci, WSL altında `--background` ile başlamayı reddeder. Bir Windows bilgisayarında
  `--background` istiyorsanız Windows paketini kullanın.
* Doğrudan Linux ile açılan bir bilgisayarda bu derleme `--background` ile çalıştırılmamıştır.
* Linux derlemesinde bir seçenek daha vardır, `--priority PATH`: adı verilen program GPU'da hesaplama yaparken
  madenci duraklar. WSL altında bu seçenek çalışmaz: oradaki NVIDIA sürücüsü, GPU'da hangi programın hesaplama
  yaptığını bildirmez; bu yüzden madenci adı verilen program için duraklamaz ya da bir anlığına duraklar ve o program
  hâlâ hesaplama yaparken madenciliğe devam eder. Madenci, WSL altında `--priority` ile başlatıldığında `--priority`
  seçeneğinin orada çalışmadığını bildiren bir not yazdırır. Doğrudan Linux ile açılan bir bilgisayarda bu derleme
  `--priority` ile çalıştırılmamıştır.
* Bir sorun bildiriminde, Windows sürümü yerine Linux dağıtımınızı ve dağıtımın sürümünü belirtin.

## Pay satırları ne anlama gelir

| Ekranda | Anlamı |
|---|---|
| `SHARE ACCEPTED` | Havuz payı kabul etti. |
| `SHARE STALE` | Pay ulaştığında havuz bir sonraki işe geçmişti. Bir sorun yoktur: bu, her havuzda ara sıra olur. |
| `SHARE REJECTED` | Havuz payı başka bir nedenle reddetti. Bunun olmaması gerekir. Sürekli oluyorsa durdurun ve bildirin. Art arda 10 kez olursa madenci havuzda kendiliğinden yeniden oturum açar (`--max-rejects`). |

Havuzla bağlantı koparsa madenci, bağlantı geri gelene kadar birkaç saniyede bir yeniden dener.

## Bir sorun olursa

| Ne görüyorsunuz | Ne yapmalı |
|---|---|
| `kotsubu-pearl.exe` dosyasına çift tıklayınca pencere hemen kapanıyor | Madenci seçeneklere ihtiyaç duyar. PowerShell'den veya `start-example.bat` dosyasının bir kopyasından başlatın. |
| Windows "Windows protected your PC" ("Windows kişisel bilgisayarınızı korudu") iletisini gösteriyor | Dosyada kod imzası yoktur ve dosya Windows için yenidir. Önce SHA-256 değerini denetleyin, sonra kararı kendiniz verin. |
| `kotsubu-pearl.exe` veya `%TEMP%\kotsubu-pearl\pearlkernels-*.dll` kayboldu | Antivirüsünüz dosyayı kaldırmıştır. "Başlamadan önce" bölümüne bakın. |
| `this build has no kernels for ...` | GPU, RTX 50 serisi bir kart değildir. Bu derleme onu kullanamaz. |
| `invalid device ordinal` | `--device` için verilen numarada bir GPU yoktur. İlk GPU 0 numaradır. |
| Başka bir `CUDA ... failed` | NVIDIA sürücüsünü güncelleyin, bilgisayarı yeniden başlatın ve `--self-test` seçeneğini yeniden çalıştırın. |
| `TLS handshake ... invalid peer certificate` | Havuzun sertifikası denetimden geçmedi. Ana bilgisayar adını ve portun havuzun TLS (SSL) portu olup olmadığını denetleyin. |
| `pool did not authorize` | Havuz oturum açmayı kabul etmedi. `--wallet` ve `--worker` değerlerini havuzun kendi sayfasıyla karşılaştırın. |
| `mining stopped: GPU temperature ...` | GPU, `--max-temp` sınırına ulaştı. Yeniden başlatmadan önce soğutmayı iyileştirin. Bu durumda kotsubu-pearl çıkış kodu 3 ile sonlanır; böylece onu yeniden başlatan kendi betiğiniz bu duruşu bir hatadan ayırt edip durmuş halde bırakabilir. `--resume-temp C` ile madenci burada sonlanmaz: bekler ve GPU o sıcaklığa kadar soğuyunca madenciliğe devam eder. Madencinin bir soğutma sorunundan sonra durmuş halde kalmasını istiyorsanız bu seçeneği kullanmayın. |
| `WATCHDOG: mining made no progress ...` | GPU yanıt vermeyi bıraktı ve madenci çıkış kodu 4 ile sonlandı. `start-example.bat` onu kendiliğinden yeniden başlatır (en fazla 5 kez). Tekrar tekrar oluyorsa NVIDIA sürücüsünü güncelleyin, GPU'da hız aşırtma (overclock) veya voltaj düşürme yapılmışsa bunu varsayılana döndürün ve bilgisayarın güç kaynağı ünitesini ve soğutmayı denetleyin. |
| Payların çoğu `SHARE STALE` | İnternet bağlantınızı denetleyin veya size daha yakın bir havuz sunucusu seçin. |
| Pencerede yeni satır görünmüyor | Pencere çıktıyı bekletiyor: pencerenin içine tıkladığınızda ve metin seçildiğinde böyle olur. Esc veya Enter tuşuna basın. Bu sırada madencilik devam etti ve olay günlüğünde bütün satırlar var. |

Bir sorun bildirirken lütfen şunları ekleyin: `diag:` ile başlayan satır (madenci bunu bir hatadan sonra
yazdırır), GPU'nuzun adı, Windows sürümünüz, çalıştırdığınız komut (cüzdan adresiniz çıkarılmış olarak) ve `logs\`
klasöründeki olay günlüğü.
Sorun bildirme kılavuzu, bunların her birini nerede bulacağınızı ve neleri paylaşmamanız gerektiğini anlatır:
https://github.com/akabone-kotsubu/kotsubu-pearl/blob/main/SUPPORT.md

## Geliştirici ücreti

Bu derleme, sürenin %1'inde geliştirici için madencilik yapar: sizin için yapılan yaklaşık her bir saatlik madencilikten sonra 36 saniye boyunca geliştirici için madencilik yapar. Havuz madenciliğinde
madenci, düzenli aralıklarla kısa bir zaman dilimi için aynı havuzda ikinci bir oturum açar (worker adı `devfee`) ve
ardından sizin oturumunuza döner; bu sırada bağlantınız açık kalır. Her dilim ekranda ve olay günlüğünde
(`fee_slice`) gösterilir.
İlk dilim, başlangıçtan yaklaşık 30 dakika sonra gelir.
Sayım, program her başlatıldığında sıfırdan başlar. İlk dilimden önce biten bir çalıştırmada hiç dilim olmaz. İlk dilimden kısa süre sonra biten bir çalıştırmada, geliştirici için yapılan madencilik o çalıştırmanın süresinin en fazla yaklaşık %2'si kadar olur.
Madencinin madencilik yapmadığı süre sayılmaz: örneğin bilgisayarın uyku modunda olduğu süre veya `--resume-temp` ya da `--background` seçeneğinin yol açtığı bir duraklamanın süresi. Bu iki seçenekten biri, madenci geliştirici için madencilik yaparken madenciyi duraklatırsa, geliştirici için yapılan madencilik o anda biter ve 36 saniyenin kalan kısmı sonradan telafi edilmez.
Oran bu derlemede sabittir; onu değiştirmek veya kapatmak için bir seçenek yoktur. `.\kotsubu-pearl.exe --fee-info` bu derlemenin ücretini yazdırır.
Geliştiricinin adresi ekranda gösterilmez. Olay günlüğünde, sizin adresinizle aynı biçimde maskelenir.

## Madencinin bilgisayarınıza yazdıkları

* `%TEMP%\kotsubu-pearl\pearlkernels-*.dll` — GPU kernel kitaplığı. İlk başlatmada `kotsubu-pearl.exe` içinden yazılır; dosya eksikse
  veya programın içindeki kopyadan farklıysa yeniden yazılır.
  Kitaplığı değişmiş yeni bir program sürümü, başka bir adla yeni bir dosya yazar ve eski dosya yerinde kalır. Eski dosyaları, madenci çalışmıyorken silebilirsiniz.
* `%LOCALAPPDATA%\kotsubu-pearl\tune.json` — `--tune` sonucu.
* `logs\kotsubu-pearl-<time>.jsonl` (geçerli klasörde) — olay günlüğü. Cüzdan adresiniz buna yazılmaz: günlükte onun yerine
  yalnızca her Pearl adresinin başındaki ön ek ve adresin uzunluğu bulunur, örneğin `prl1...(63 characters)`. 8 karakterden kısa bir oturum açma adı (örneğin kısa bir havuz hesap adı) olduğu gibi yazılır. Günlükte worker
  adınız ve havuzun adresi yine de yer alır; bu yüzden bir günlüğü paylaşmadan önce okuyun. `--background` veya `--priority` ile çalıştırıldığında günlükte, madencinin duraklamasına neden olan programların adları da yer alır (Linux'ta klasörleriyle birlikte).
* `accepted-pool-proof.json` (olay günlüğünün klasöründe) — havuzun kabul ettiği son pay. Madenci bu dosyayı yazarken, yanında kısa bir süre için geçici bir dosya bulunur (`accepted-pool-proof.json.<number>.tmp`).

Yalnızca sizin belirttiğiniz havuza veya havuzlara bağlanır. Güncelleme denetimi yapmaz ve kullanım verisi göndermez.

## Durum

Neler sınandı, neler sınanmadı:

* Sınandı: kendi kendine test ve üç havuzda havuz madenciliği, tek bir RTX 50 serisi kartta: ilk havuzda düz
  TCP ve TLS üzerinden (en uzun çalıştırma: 2 saat), ikinci ve üçüncü havuzda düz TCP üzerinden her birinde 15 dakika.
* Gerçek bir havuzda değil, yalnızca madencinin içindeki bir test havuzunda sınandı: bağlantı koptuktan
  sonra yeniden bağlanma.
* `--background` yalnızca tek bir bilgisayarda (Windows 11 yüklü) sınandı. Madencinin içindeki bir test havuzunda başka bir
  program 13 kez GPU'da hesaplama yapmaya başladı ve madenci her seferinde durakladı. İlk havuzda bu 6 kez oldu:
  madenci her seferinde durakladı ve her duraklamadan sonra paylar yeniden kabul edildi.
* Windows derlemesinin kendisi ilk havuzda TLS üzerinden, `--background` ile 35 dakika çalıştı. Bu 35 dakika içinde bu derleme bir kez
  ücret oturumuna geçip geri döndü. Kullanıcının oturumunda biri dışında her pay kabul edildi; o pay ulaştığında havuz bir sonraki işe geçmişti (`SHARE STALE`). Ücret oturumundaki 36 saniye boyunca hiç pay bulunmadı. Diğer çalıştırmalar daha önceki birkaç derlemeyle yapıldı.
* Linux derlemesi: yalnızca WSL2 altında sınandı (kendi kendine test, madencinin içindeki bir test havuzu ve ilk
  havuzda TLS üzerinden 35 dakikalık bir çalıştırma). Bu 35 dakika içinde bu derleme bir kez ücret oturumuna geçip
  geri döndü. Kullanıcının oturumunda her pay kabul edildi. Ücret oturumunda bir pay bulundu ve bu pay kabul edildi.
  Bu derleme, doğrudan Linux ile açılan bir bilgisayarda çalıştırılmadı.
* Henüz sınanmadı: 2 saatten uzun çalıştırmalar, başka havuzlar, başka GPU'lar, birden fazla GPU,
  CUDA Toolkit'in de Visual Studio'nun da hiçbir zaman kurulmadığı bir bilgisayar.

Lütfen bunu erken bir derleme olarak değerlendirin.

## Lisans

ISC, bkz. `LICENSE`. Üçüncü taraf bileşenler kendi lisanslarını korur: bkz. `THIRD_PARTY_NOTICES.md` ve
`THIRD_PARTY_LICENSES.txt`.

Bu yazılım olduğu gibi, garanti verilmeksizin sunulur. Kullanım riski size aittir.
