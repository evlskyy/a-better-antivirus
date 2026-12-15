**Catatan:** Halaman GitHub ABA sempat ditangguhkan sebentar. Sekarang sudah kembali, tapi butuh beberapa hari untuk mengembalikan semuanya di sini sampai paling mutakhir. Versi terbaru selalu ada di [abetterantivirus.com](https://abetterantivirus.com).

<div align="center">

# A Better Antivirus

ABA adalah detector infostealer gratis untuk Windows, macOS dan Linux. ABA menanamkan password, dompet kripto, token Discord dan login browser palsu di tempat-tempat yang dicari stealer, lalu mengbekukan (freeze) setiap program yang membukanya. Gunakan bersama Windows Defender.

**Bukan antivirus. Tapi antivirus yang lebih baik.**

**[abetterantivirus.com](https://abetterantivirus.com)**

[![Download](https://img.shields.io/badge/download-abetterantivirus.com-30d158?style=flat-square)](https://abetterantivirus.com/download/)
[![Windows | macOS | Linux](https://img.shields.io/badge/Windows%20%7C%20macOS%20%7C%20Linux-0078D6?style=flat-square)](https://github.com/vulnix0x4/a-better-antivirus#install)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-lightgrey?style=flat-square)](LICENSE)
[![Discord](https://img.shields.io/badge/Discord-join%20the%20community-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/9SBt5BvGjh)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-support%20ABA-FF5E5B?style=flat-square&logo=kofi&logoColor=white)](https://ko-fi.com/vulnix)

<a href="docs/demo.mp4"><img src="docs/demo.gif" alt="Stealer token Discord yang nyata, Windows Defender mati: ABA memblokirnya sesaat setelah membuka bait" width="800"></a>

<sub>Stealer token Discord yang nyata dengan Windows Defender mati. Stealer itu mencari token Discord palsu dan langsung diblokir 158 ms kemudian.<br><a href="docs/demo.mp4">Tonton videonya penuh dengan suara (46 detik)</a></sub>

</div>

Meskipun namanya begitu, **jangan matikan Windows Defender.** Antivirus berusaha menghentikan malware agar tidak berjalan; ABA adalah wire tripwire untuk kalau sesuatu lolos lewat itu, dan justru bagian itulah yang lemah pada antivirus. ([Cara ABA dibandingkan](https://abetterantivirus.com/aba-vs-antivirus/))

**Mari sapa di [Discord](https://discord.gg/9SBt5BvGjh)**: ngobrol dengan pengembang, usulkan hal apa yang seharusnya ABA tangkap berikutnya, atau belajar soal malware dan reverse engineering di komunitas yang menyenangkan. ABA gratis dan dikerjakan di waktu luang; kalau bermanfaat, kamu bisa [mendukungnya](#dukung-aba) di [Ko-fi](https://ko-fi.com/vulnix).

**Temukan bug?** Sampaikan di [Discord](https://discord.gg/9SBt5BvGjh) atau lewat email [hello@abetterantivirus.com](mailto:hello@abetterantivirus.com). Masalah keamanan: [security@abetterantivirus.com](mailto:security@abetterantivirus.com) (lihat [SECURITY.md](SECURITY.md)).

<p align="center"><img src="docs/app-frozen.webp" alt="Aplikasi ABA setelah tertangkap: judul besar “Frozen.”, dan program yang membuka login Discord palsu ditampilkan sebagai virus merah di dalam bloi es, dengan tombol Kill it, Unfreeze once dan It's mine" width="800"></p>

ABA ikut dilengkapi aplikasi desktop di Windows, macOS dan Linux: aplikasi ini menampilkan baits-mu, menampilkan setiap tangkapan saat terjadi, dan membiarkanmu membunuh program itu, membiarkannya lewat sekali, atau mempercayainya. [Coba di browser](https://abetterantivirus.com/#demo) dengan data palsu.

<p align="center"><img src="docs/app-home.webp" alt="Layar beranda aplikasi: Protected, 14 baits aktif, tampil sebagai permata berkilau di atas jaringan hijau" width="395">&nbsp;<img src="docs/app-report.webp" alt="Laporan lengkap aplikasi saat tertangkap: timeline dua detik yang penting, apa yang harus dilakukan sekarang, dan ke mana program itu mengirim data" width="395"></p>

## Instal

Di Mac atau Linux? Lihat [Linux dan macOS](#linux-dan-macos-belum-matang).

### Penginstal (Windows 10/11, 64-bit)

Unduh **[ABA-Setup.exe](https://abetterantivirus.com/download/)** lalu klik gandanya. File ini memuat kedua build x64 dan Arm64 dari `aba.exe`, tidak bertanya apa-apa, dan langsung melindungi PC dengan baits rekomendasi, proteksi Balanced dan pembaruan otomatis. Setelah itu aplikasi ABA terbuka dengan tur pengantar singkat yang diakhiri dengan **uji aman (safe test)**. Menjalankan Setup lagi pada instalasi yang sudah ada akan memperbarui atau memperbaiki ABA tanpa mengubah setelanmu.

> Rilis tidak ditandatangani kode, jadi Windows SmartScreen menampilkan peringatan bahwa penerbitnya tidak diketahui. Cek SHA-256 file tersebut terhadap `SHA256SUMS.txt` di [halaman unduhan](https://abetterantivirus.com/download/) lebih dulu:
> ```powershell
> (Get-FileHash .\ABA-Setup.exe -Algorithm SHA256).Hash
> ```
> Kalau cocok, klik **More info → Run anyway**.
>
> Kalau Windows Defender atau antivirus lain **memblokir** ABA-Setup.exe, pakai perintah [PowerShell](#powershell) di bawah untuk menginstal.

### PowerShell

Suka terminal (atau ingin memilih setiap bait dan respons sendiri)? **Atau apakah Windows Defender atau antivirus lain memblokir ABA-Setup.exe?** Antivirus kadang memblokir penginstal baru selama beberapa hari, sampai cukup banyak orang menjalankannya (tiap rilis dilaporkan ke mereka sebagai false positive). Perintah ini menginstal ABA yang sama, termasuk aplikasinya, dan memperbaruinya dengan cara yang sama. Di PowerShell (klik kanan Start, lalu **Terminal**):

```powershell
irm https://update.abetterantivirus.com/install.ps1 | iex
```

Perintah ini mengunduh rilis terbaru untuk PC-mu, memastikan daftar checksum-nya memuat tanda tangan valid kunci rilis ABA, mengunduhnya dan mencocokkannya, lalu menginstal dengan cara yang sama seperti ABA-Setup.exe ([baca script-nya dulu](install.ps1) kalau mau): tanpa pertanyaan, sekitar satu menit, lalu aplikasi ABA terbuka dengan tur pengantar dan **uji aman** (sebuah stealer palsu yang tidak berbahaya membaca satu bait dan kamu melihat ABA memblokirnya). Setelah itu `aba` bekerja di jendela PowerShell yang sama. Kalau mau memilih setiap bait dan respons lewat terminal, set `$env:ABA_ARGS = 'install'` lebih dulu (atau jalankan `aba configure` nanti).

<p align="center"><img src="docs/setup.png" alt="Akhir instalasi: semua langkah tercentang, lalu kartu ringkasan yang bilang kamu terlindungi" width="720"></p>

<details>
<summary><b>Cara lain menginstal (flag senyap, VM uji, manual)</b></summary>

**Penginstal senyap** (sama seperti klik ganda: baits rekomendasi, respons Balanced, pembaruan otomatis aktif, dan fitur tambahan mati kecuali diminta; flag yang kamu berikan juga tidak ditanyakan lagi di tur pengantar aplikasi):

```powershell
.\ABA-Setup.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART
```

Flag opsional (hanya saat instalasi pertama; instalasi yang sudah ada mempertahankan setelannya):

| Flag | Arti |
|---|---|
| `/NTFYTOPIC=my-topic` | Kirim notifikasi ponsel ke topik [ntfy](https://ntfy.sh) ini (huruf, angka, `-`, `_`) |
| `/AUTOUPDATE=0` | Jangan perbarui otomatis (`1`, defaultnya, melakukan) |
| `/CLIPPERS=1` | Deteksi clipper lewat bait clipboard (`0` atau tidak diberikan: mati) |
| `/MINERS=1` | Deteksi crypto miner tersembunyi lewat jebakan miner (`0` atau tidak diberikan: mati) |
| `/UNDO=1` | Undo ransomware (`0` atau tidak diberikan: mati) |
| `/NETSHIELD=malware,ads` | Blok situs dengan NetShield: daftar dipisah koma (`malware`, `ads`, `telemetry`, `adult`, `gambling`, `social`, `piracy`, `bypass`), atau `default`, `all`, `off` (tidak diberikan: mati) |
| `/PRESET=alert\|balanced\|strict` | Preset respons (default `balanced`) |
| `/LEARNING=3` | Hari mode pembelajaran; hanya mengubah sesuatu dengan `strict` (default `0`) |
| `/CANARYEMAIL=me@example.com` | Buat token canary yang mengirim email ke alamat ini |
| `/BAITS=id,id` | Tanam bait tertentu alih-alih set rekomendasi (`aba bait catalog` menampilkan daftarnya) |
| `/LOG=setup.log` | Tulis log Inno Setup, termasuk output ABA (jaga rahasia: log ini mencatat baris perintahmu dan folder user) |

**VM uji, tanpa pertanyaan** (mode strict, tanpa masa pembelajaran):

```powershell
$env:ABA_ARGS = 'install --yes --preset strict --learning 0'; irm https://update.abetterantivirus.com/install.ps1 | iex
```

**Manual:** unduh `aba_<version>_windows_amd64.exe` (atau `arm64`) dari `https://update.abetterantivirus.com/releases/v<version>/`, verifikasi SHA-256-nya terhadap `SHA256SUMS.txt`, lalu jalankannya dengan `install`.

> Jangan pernah menyalin perintah `irm … | iex` dari sumber yang kamu percaya: itu juga cara banyak infostealer dipasang ("salin ini untuk memperbaiki PC"). Script ini terbuka, dan menolak menjalankan unduhan yang tidak ada di daftar checksum yang ditandatangani kunci rilis ABA.

</details>

## Dukung ABA

ABA gratis dan dikerjakan di waktu luang. Kalau bermanfaat, kamu bisa mendukungnya di [Ko-fi](https://ko-fi.com/vulnix) (via kartu, tanpa akun). Terima kasih!

Pertanyaan, ide, atau sekadar suka malware dan reversing? Gabung di [Discord](https://discord.gg/9SBt5BvGjh).

## Kenapa ini bekerja

Infostealer (Lumma, RedLine, Vidar, StealC…) adalah malware paling umum di PC pribadi. Mereka mengimbas browser, dompet, sesi Discord dan Telegram, serta dokumenmu, mengezip semuanya, lalu mengunggahnya — biasanya dalam hitungan detik. Kebanyakan **mengumpulkan dulu dan mengunggah di akhir**, dan mengumpulkan berarti membuka file di tempat-tempat yang dikenal. ABA menaruh wire tripwire tepat di tempat-tempat itu.

- **File palsu** di tempat grabber file mencari: daftar password di Desktop, di Documents dan di folder home-mu, frasa pemulihan dompet, kode backup 2FA, dan basis data KeePass. Nama-nama itu berbeda di setiap instalasi (diambil dari yang dicari grabber), jadi tidak bisa dilewati hanya berdasarkan nama.
- **Data aplikasi palsu untuk aplikasi yang tidak kamu pakai:** profil browser Opera, Vivaldi, Yandex dan Brave (database SQLite asli dengan login dan cookie tersimpan), dompet MetaMask, Exodus, Electrum dan Atomic, sesi Telegram, token Discord, server FileZilla, dan kunci AWS. Tidak ada yang sah membaca ini kalau aplikasinya tidak terpasang, jadi sinyalnya bersih. ABA memeriksa apa yang benar-benar terpasang dan tidak membuat data palsu untuk aplikasi-aplikasi itu. Kalau nanti kamu memasang salah satunya, ABA menyadarinya, menarik kembali decoy itu dan memberitahumu — yang harus beneran asli, ditandatangani penerbitnya di folder instalasinya; file yang sekadar mirip aplikasi asali dilaporkan saja.
- **Profil palsu di dalam browser yang memang kamu pakai:** folder `Profile 23` (atau serupa) di samping profil aslimu di Chrome, Edge dan Brave, lengkap dengan login dan cookie tersimpan. Stealer mengambil folder profil semua; browser itu sendiri hanya membuka profil yang dikenalnya, jadi tidak pernah menyentuh yang satu ini. Memeriksa apakah browser terpasang tidak membantu stealer menghindarinya. Begitu juga menjalankan kodenya di dalam browser asli untuk melewati enkripsi cookie browser itu: di Windows, browser yang membuka profil palsu dan dimulai dalam keadaan tertunda (suspended), tersembunyi, tanpa jendela di layarmu, atau diprogram sesuatu yang tidak dipercaya ABA, adalah salinan sandalan stealer, dan seluruhnya diblokir beserta apa yang memulainya. Kalau itu jendela browser yang sedang kamu pakai, ABA tidak memblokirnya (kamu kehilangan pekerjaan): ia memutus internet semua jendela browser itu dan memberitahumu, dan sekali klik memberikannya kembali. Program yang menyisipkan kodennya (ia punya cara masuk ke memori browser) diblokir dan diputus koneksinya, kalau ABA memang akan memblokirnya untuk membaca satu bait.
- **Canary tokens** (opsional): kunci palsu yang mengirim email ke kamu kalau nanti ada yang memakainya, meski PC-mu tidak pernah tersambung untuk memberitakannya.

ABA menangkap infostealer berdasarkan **apa yang mereka lakukan**, bukan dengan mengenali file-nya, jadi tetap bekerja untuk yang baru benar-benar muncul dan belum ada antivirus yang punya signature untuknya.

Panduan lebih panjang di situs: [Apa itu infostealer?](https://abetterantivirus.com/what-is-an-infostealer/) · [Cara mengecek PC-mu untuk infostealer](https://abetterantivirus.com/check-for-infostealers/) · [File canary untuk infostealer](https://abetterantivirus.com/canary-files/) · [ABA vs antivirus](https://abetterantivirus.com/aba-vs-antivirus/)

```
> aba test

 Sebuah salinan ABA yang tidak berbahaya di folder Temp-mu akan membaca passwords.txt di Desktop,
 persis seperti yang dilakukan stealer. Tidak ada yang keluar dari PC-mu dan jaringanmu tidak disentuh.

 ✓ Tertangkap   kritis: program tanpa tanda tangan berjalan dari folder yang bisa ditulis user: khas stealer
 ✓ Diblokir    72 ms setelah membuka bait, sebelum bisa membaca satu byte pun
 ✓ Diberi tahu popup di desktop, dan ponselmu (ntfy)
 ✓ Dibersihkan stealer palsu itu dihentikan dan dihapus
```
## Cara kerjanya

```
 stealer membuka sebuah bait
        │
        ├──► bekuan instan: oplock putus langsung (~0,1 detik untuk diblokir) ──┐
        │                                                                    ▼
        └──► cadangan: aturan audit NTFS ──► event keamanan 4663 ──► layanan ABA (SYSTEM)
             (Windows meneruskannya dalam beberapa ms hingga ~1 detik)         │
               1. penilaian instan dari path/nama ───┤ tanpa tanda tangan + Temp/AppData/Downloads? host skrip?
               2. bekukan pohon proses ──────────────┤ (sudah diblokir di jalur instan)
               3. verifikasi tanda tangan kode ──────┤ app asli bertanda tangan? → buka lagi, cukup dicatat
               4. kumpulkan detail sambil terkunci ──┤ baris perintah, induk, hash, koneksi
               5. blokir / hentikan / isolasi ───────┤ sesuai setelan
               6. beri tahu ─────────────────────────┘ popup desktop + toast + ponsel
```

- **Bekuan instan** (aktif secara default, `aba instant on|off`): ABA memegang *opportunistic lock* eksklusif pada setiap bait sehingga Windows memberitahunya segera begitu satu bait dibuka. Kalau yang membuka mencurigakan, ABA memblokirnya langsung — biasanya sekitar 0,1 detik setelah pembukaan — alih-alih menunggu log event. Supaya tetap aman, ia hanya bertindak pada program biasa yang bukan admin dan berjalan sebagai kamu (never proses sistem atau ABA sendiri), dan kalau tidak bisa menentukan pelaku dengan pasti, ia tidak menebak.
- **Cadangan berbasis log event** memakai audit file bawaan Windows (aturan audit NTFS pada setiap bait, dibaca lewat log keamanan Keamanan). Tanpa driver kernel, tanpa pemindaian latar, dan penggunaan CPU praktis nihil saat tidak ada aktivitas. Malware yang berjalan sebagai kamu sama sekali tidak bisa melihat atau menghapus aturan audit, dan tidak bisa membaca file ABA untuk mencari tahu lokasi baits.

<details>
<summary><b>Di dalam: oplocks, pembukaan non-blocking, pemetaan execute-only dan hard link</b></summary>

- **Menemukan pembuka dari sebuah oplock:** ketika sebuah program membuka bait yang dikunci, Windows menahan program itu di dalam pemanggilan open dan memberitahukan ABA, tanpa menyebut PID. ABA menyalin (snapshot) semua thread yang masuk menunggu di kernel pada saat itu dan masih menggantung beberapa milidetik kemudian, lalu melepas oplocknya. Pembuka bangun di detik yang persis itu; thread orang lain yang menunggu hal lain (misalnya pipe) tetap menggantung. Identifikasi yang presisi, bukan tebakan — kalau lebih dari satu program bangun sekaligus, ABA serahkan ke log event. (Kalau ada program yang sudah diketahui sedang mengimbas di antara thread yang tertahan, ABA memutuskan masih sambil open-nya belum dilepas.)
- **Pembukaan non-blocking ("ghost"):** sebuah program bisa meminta Windows *tidak* menahannya (`FILE_COMPLETE_IF_OPLOCKED`), sehingga tidak ada thread yang menggantung. Pembukaan itu tetap meninggalkan handle, dan ABA menanyakannya (`NtQueryInformationFile`) untuk mencari siapa yang baru saja memegang bait itu sebelum program itu bisa membaca lewat handle. Menolak untuk ditahan justru ditandai sebagai pengelakan (**kritis**).
- **Pemetaan execute-only:** sebuah program bisa membuka bait hanya dengan akses execute (`FILE_EXECUTE`) lalu memetasinya ke memori untuk membaca byte-bynya tanpa pernah meminta akses baca. Baik pengunci oplock maupun aturan audit NTFS ABA menganggap akses execute pada bait sebagai pembacaan, jadi ia tertangkap di kedua jalur (dan bila dipasangkan dengan pembukaan non-blocking, juga ditandai sebagai pengelakan).
- **Hard link:** apa pun yang berjalan sebagai kamu bisa membuat hard link ke sebuah bait dan membukanya di path yang belum pernah ABA lihat. Oplock dan aturan audit milik file di dalamnya, jadi ABA mencocokkan pembukaan yang diaudit berdasarkan ID file NTFS — dan kalau link-nya sudah dihapus sebelum event datang, ABA menghubungkannya dengan pembukaan oplock yang baru saja ia lihat. Membaca satu bait lewat hard link ditandai sebagai pengelakan (**kritis**).

</details>

- **Keparahan (severity) ditentukan otomatis.** Malware tanpa hak admin tidak bisa menulis ke `Program Files` atau `Windows`, dan infostealer hampir selalu binary tanpa tanda tangan di folder yang bisa ditulis user, atau menyalahkan host skrip seperti PowerShell atau mshta:

  | Pembaca | Keparahan |
  |---|---|
  | Apa pun yang melewati **data beberapa aplikasi** dalam 2 menit (satu imbasan/saga), sendiri atau terbagi di beberapa program | **kritis** |
  | Apa pun yang memakai **trik untuk membaca yang tak terlihat**: membuka bait supaya Windows tidak menahannya, hard link, salinan ABA sebagai topeng | **kritis** |
  | Program Windows yang menjalankan **kode disisipkan** (kode yang bukan dari file apa pun di disk) | **kritis** |
  | Program tanpa tanda tangan di Temp, AppData, Downloads, Desktop… atau di dalam folder Windows | **kritis** |
  | Program bertanda tangan di folder user yang menjalankan **DLL tanpa tanda tangan dari folder samanya** (sideloading) | **kritis** |
  | PowerShell, cmd, mshta, rundll32, wscript, alat Windows yang menyalin atau mengunggah file untukmu (certutil, extrac32, certreq, scp…), dan alat yang disembunyikan stealer di dalamnya (RegAsm, AppLaunch, vbc, MSBuild, more.com…) | **kritis** |
  | Java, Python, Node… yang menjalankan skrip atau `.jar` dari Desktop, Downloads atau Temp-mu (sebuah "game" yang kamu klik gandanya) | **kritis** |
  | Java, Python, Node… yang dimulai oleh **program tanpa tanda tangan di folder-mu** (game, aplikasi film atau alat palsu di AppData yang membawa Java-nya sendiri), langsung atau lewat cmd/PowerShell. Program itu dan salinan-salinan lainnya juga diblokir | **kritis** |
  | Browser asli yang membuka **profil palsu di dalamnya** (Windows): kode berjalan di dalamnya. Dimulai tertunda, tersembunyi, tanpa jendela, atau oleh program tak dipercaya: diblokir seluruhnya, beserta apa yang memulainya. Browser yang sedang kamu pakai: dibiarkan jalan, internetnya diputus, dan program tak dipercaya yang punya cara masuk ke memori diblokir | **kritis** |
  | App bertanda tangan di folder user, runtime skrip (Python, Node, Java) yang kamu jalankan sendiri (terminal, editor, Explorer, launcher bertanda tangan, launcher alat pip dan uv), program Windows lain di sesi-mu, pembacaan berbagi jaringan | **peringatan** |
  | Codex, Claude Code atau Gemini CLI **diparasang dengan npm**, dimulai dari terminal yang kamu ketik | **peringatan**, tidak pernah diblokir |
  | **Coding agent** yang dikenal ABA lewat tanda tangan penerbitnya (Claude Code, aplikasi Claude, Codex, Cursor, VS Code, Windsurf, Antigravity, T3 Code, Zed), beserta shell dan alat sistem yang ia jalankan | **info**, tidak pernah diblokir di tingkat apa pun |
  | Perangkat lunak terpasang dan bertanda tangan (Program Files), layanan Windows, pane pratinjau | **info**: dicatat senyap, tanpa popup |
  | Defender, Windows Search, aturan percakapanmu | diabaikan |

- **Perilaku lebih penting daripada identitas.** Infostealer sering bersembunyi di dalam program sah (sisipan/hollowing), jadi *siapa* yang membuka bait bisa bohong. *Apa* yang ia buka tidak bisa: app asli hanya menyentuh datanya sendiri, sedangkan stealer mengambil semuanya dalam hitungan detik. Proses yang membaca bait beberapa aplikasi berbeda (file password-mu hitung satu; browser, Discord, dompet… masing-masing hitung sendiri) dihentikan sebagai stealer apa pun klaimnya — bertanda tangan, kamu yang mempercayainya, atau bagian dari Windows. Hanya Defender, Windows Search, program yang kamu izinkan secara eksplisit membaca semuanya (seperti alat backup) dan coding agent yang dikenal ABA yang dikecualikan. Ketika program Windows membaca satu bait, ABA juga memeriksa di dalamnya untuk program utuh yang berjalan dari memori tanpa file pendukung, yaitu jejak kode disisipkan.

- **Menghancurkan sebuah bait sama dengan membacanya.** Program yang membuka satu bait hanya untuk menulisnya, atau menghapusnya, tidak akan memakai isinya: itulah yang dilakukan ransomware dan wiper terhadap sebuah file. Jadi program yang akan diblokir karena membaca bait (program tanpa tanda tangan di folder yang bisa ditulis user, host skrip) juga diblokir dengan cara yang sama untuk menulis ulang atau menghapusnya, di dalam open di mana sistem bisa memegangnya. Dan program yang akan menimpa *dokumenmu* di dua folder berbeda dalam dua menit dihentikan sebagai ransomware apa pun kepadanya atau bertanda tangan apa pun, kecuali sinkron sendiri sistem (OneDrive dan iCloud mengembalikan Desktop dan Documents kamu file per file). Program yang terlihat sah menghapus satu bait (kamu di Explorer, alat pembersih) hanya dilaporkan, dan bait itu dikembalikan; begitu pula host skrip yang menghapus satu (kamu di prompt, atau skrip milikmu), tapi skrip yang menghapus dokumenmu di dua folder dihentikan sebagai wiper.

- **Respons per keparahan:**

  | Preset | Kritis | Peringatan |
  |---|---|---|
  | Hanya beri tahu | notifikasi | notifikasi |
  | **Balanced** (default) | bekukan + blokir internet program itu | notifikasi |
  | Strict | bekukan + blokir + isolasi PC | bekukan |

  Isolasi memakai Windows Filtering Platform (mesin yang sama yang dipakai fitur "isolate device" di enterprise). Ia bertahan melewati reboot supaya malware tidak bisa menunggu, dan tetap mengizinkan notifikasi ponsel ABA sendiri lewat. `aba release` membatalkan semuanya.

- **Bekukan berarti benar-benar terkunci.** Stealer jarang satu proses, dan apa pun yang berjalan sebagai kamu bisa membatalkan pembekuan proses yang tertunda. ABA mengbekukan semuanya — pembacanya dan apa yang ia jalankan, loader tanpa tanda tangan atau host skrip yang memulainya, dan salinan program yang sama yang masih berjalan — lalu memenuhkannya di job object terkunci yang hanya layanan ABA yang bisa menjangkainya, jadi tidak ada pendukung yang bisa mencairkannya (`aba resume` dan `aba release` meminta layanan melakukan itu). Proses milik Windows sendiri tidak pernah diblokir, dicek lewat file aslinya di disk: stealer yang menyebut dirinya `svchost.exe` tetap diblokir.

## Pemakaian sehari-hari

```
aba              dasbor live
aba test        simulasi stealer dengan aman dan lihat ia tertangkap
aba alerts      yang menyentuh baits-mu (aba alerts menampilkan <id> untuk semuanya)
aba doctor      cek semuanya terpasang (--fix untuk memperbaiki)
aba learn       percayai beberapa aplikasi milikmu sekaligus
```

Saat sesuatu memicu:

```
aba trust <id>       ini milikku: batalkan semuanya dan berhenti memberi tahu soal itu
aba kill <id>        ini malware: hentikan apa yang diblokir alert (tetap terputus)
aba resume <id>      belum yakin: biarkan jalan lagi, tanpa mempercayainya
aba release          batalkan semua respons: internet kembali, semua dibuka lagi/dibelokkan
aba report <id>      apakah datamu asli ikut diambil? laporan penuh, sebagai halaman di browsermu
```

Penyetelan:

```
aba configure    ubah baits, respons, mode pembelajaran, notifikasi ponsel, pembaruan, token canary
aba update       cek versi baru dan pasang (--check hanya untuk melihat)
aba bait list | show <id> | add <path atau id katalog> | remove <id> | rename | catalog
aba ignore list | add <pola> [--signer X] | remove <n>
aba instant [on|off]
aba agents [on|off]            percayai agen coding AI (on)
aba uninstall [--purge]
```

Sebagian besar perintah butuh hak administrator (klik kanan di Windows): apa yang menyentuh bait mana, dan di mana baits berada, persis hal yang dicari infostealer untuk dibaca, jadi file ABA ditutup untuk semua yang tidak berjalan sebagai admin. `aba` biasa tetap bekerja tanpa itu: ia menampilkan apakah kamu terlindungi dan apakah ada yang menunggumu.

**Jangan buka file bait-mu**: itu adalah pembacaan. Pakai `aba bait show <id>` alih-alih; ia menampilkan isinya tanpa menyentuh file. Kalau tetap membukanya, Windows menambahkannya ke *Berkas terbaru*, dan app seperti Copilot kemudian membacanya (itulah cara kami menemukannya). ABA menghapus shortcut itu otomatis.

## Kalau itu salah satu app-mu

Setiap alert menanyakan apakah program itu seharusnya membuka bait itu. Satu klik pada *It's mine* membatalkan apa pun yang dilakukan ABA (membuka blokirnya lagi, memulihkan internetnya) dan menghentikan pemberitahuan soal itu. Pembacaan oleh program yang sudah terlihat sah (bertanda tangan, perangkat lunak terpasang, seperti Edge membuka daftar password di Desktop-mu setelah start) tidak sama sekali menanyakan: itu dicatat senyap di `aba alerts`, tanpa popup, dan kamu bisa mempercayainya dari sana dengan `aba trust <id>` kalau mau riwayat yang bersih. Kalau program yang sama kemudian mengubah atau menghapus satu bait, kamu akan diberi tahu. Kepercayaan dijaga sesempit mungkin supaya malware tidak bisa memakainya:

- ia hanya menutupi **bait(s) yang benar-benar dilihat program itu membaca**: kode disisipkan ke app terpercaya yang mengincar hal lain tetap tertangkap;
- program bertanda tangan dikunci ke **foldernya** **dan** penerbit penanda tangannya;
- program tanpa tanda tangan dikunci ke **file persis itu** (SHA-256-nya), bukan ke path-nya, karena apa pun bisa diletakkan di path yang sama nanti;
- host skrip atau runtime (`python.exe`, `powershell.exe`, `java.exe`…) dikunci ke **baris perintah persisnya**: mempercayai skripmu tidak berarti mempercayai semua skrip;
- program Windows (atau host skrip) yang melewati data beberapa aplikasi tidak pernah dipercaya permanen, hanya dibuka blokirnya sekali itu;
- apa pun yang memakai trik membaca tak terlihat tidak pernah dipercaya permanen dari satu alert, dan sebuah trik meniadakan kepercayaan yang kamu berikan sebelumnya. Kalau alat backup atau keamananmu memang membaca file begitu, izinkannya sebagai administrator dengan `aba ignore add "<path>" --signer <publisher> --allow-tricks`.

Kalau sesuatu **diblokir**, popup bertanya "Kill it?" dan mengingatkanmu bahwa game, mod, cheat dan crack sama sekali tidak perlu membaca ini, alih-alih bertanya "apakah ini milikku?" (kamu *memang* memulai game bajakan itu sendiri). Hanya program bertanda tangan yang bisa dipercaya dalam satu klik; yang lain hanya dibuka blokirnya sekali (`aba trust <id>` di terminal tetap mempercayainya, dikunci ke file-nya). Program yang terus menyentuh satu bait tanpa jawabanmu hanya muncul sekali setiap 12 jam, kecuali host skrip dan apa pun yang kritis; sisanya masuk ke `aba alerts`.

**Coding agent** (Claude Code, Codex, Cursor, VS Code, Windsurf, Antigravity, T3 Code, Zed, aplikasi Claude) membaca dan menelusuri berkasmu sepanjang hari, dan begitu pula shell serta alat yang ia jalankan. ABA mengenali mereka lewat tanda tangan kode penerbitnya (di Linux, lewat paket yang memasangnya), bukan nama, dan hanya mencatat pembacaannya senyap: tanpa popup, tidak pernah diblokir di tingkat apa pun, bahkan ketika ia melewati data beberapa aplikasi. Hal yang sama berlaku untuk shell atau `grep` yang dijalankan agent, selama tidak ada yang tanpa tanda tangan di antara keduanya (skrip proyek, satu-liner `python -c`, program dari folder-mu) dan agent itu sendiri tidak dimulai oleh sesuatu yang tidak dipercaya ABA. Codex, Claude Code dan Gemini CLI yang dipasang dengan `npm install -g` tidak bisa diperiksa cara itu: dimulai dari terminalmu, mereka menerima peringatan yang tidak pernah memblokirnya.

**Mode pembelajaran** (setelan Strict dan custom, 3 hari secara default): ancaman kritis dihentikan sejak menit pertama, sedangkan program yang sekadar mencurigakan hanya memberi peringatan supaya kamu bisa menandai app-mu sendiri sebelum Strict mulai memblokirnya. Kamu mendapat notifikasi saat mode pembelajaran selesai. `aba learn` menampilkan semuanya yang memicu, supaya kamu bisa mempercayai beberapa sekaligus.

## Setelah tertangkap: apakah datamu asli ikut diambil?

Setelah satu tertangkap, laporan ABA memberi tahu apakah program itu sudah membuka data browser, dompet atau kunci aslimu, apakah ada yang keluar dari PC, dan apa yang harus dilakukan untuk masing-masing, sekarang.

## Bait clipboard (Windows)

Menangkap clipper: malware yang menukar alamat dompet kripto yang kamu salin dengan alamat penyerang. Mati sampai kamu mengaktifkannya.

## Jebakan miner (Windows)

Menangkap crypto miner tersembunyi ketika mereka mencoba menyentuh kolam penambangan, dan memberitahumu dompet mana yang mereka tambang. Mati sampai kamu mengaktifkannya.
## Jendela password palsu (macOS)

Memblokir jendela-jendela "masukkan password" palsu yang ditampilkan stealer Mac (Atomic/AMOS, Poseidon, Odyssey, Banshee…) untuk mendapatkan password loginmu.

## Discord dipulihkan (Windows, macOS, Linux)

Mengembalikan aplikasi Discord ketika stealer telah menulis ulangnya agar tetap mengirim loginmu setelah stealer itu pergi.

## NetShield (Windows, Linux, macOS)

Memblokir situs malware, phishing dan penipuan, iklan dan pelacak (dan, kalau kamu mengaktifkannya, daftar lain) untuk semua program di PC, tanpa pernah bergantung pada ABA berjalan untuk internetmu.

## Undo ransomware (Windows, macOS)

Mengembalikan file yang diacak ransomware sebelum ABA memblokirnya. Mati sampai kamu sendiri mengaktifkannya, karena memakai ruang disk.

## Notifikasi ponsel

ntfy (gratis, tanpa akun), webhook Discord, Pushover atau email: ponselmu menerima apa yang ditampilkan PC-mu, dari tingkat yang kamu pilih, bahkan saat PC sedang terisolasi.

## Pembaruan

Di Windows ABA memperbaruinya sendiri otomatis sejak awal (matikan di tur pengantar aplikasi atau Settings, dengan `aba update auto off`, atau dengan `/AUTOUPDATE=0` milik Setup); penyetelan terminal (Linux, macOS) menanyakannya. Jalankan `aba update` sendiri kapan pun.

Bila aktif, layanan memeriksa situs pembaruan ABA (`update.abetterantivirus.com`) kira-kira satu kali sehari. Versi baru hanya dipasang jika:

1. `SHA256SUMS.txt` rilis memuat tanda tangan **ed25519** valid dari kunci rilis ABA (kunci publiknya terbawa di dalam ABA), dan
2. `.exe` yang diunduh cocok dengan hash-nya di daftar yang ditandatangani itu.

Jadi file rilis yang dicampur, cermin yang tercabut atau proxy tidak bisa menyelipkan kode ke PC-mu. Pembaruan menukar biner, merestart layanan, dan **otomatis kembali (rollback)** jika versi baru tidak mau berjalan. Ia tidak pernah menurunkan versi, mengabaikan pre-release (PC yang kamu pindahkan ke kanal beta juga ikut beta), dan tidak pernah membarui di tengah insiden (saat ada sesuatu yang terkunci atau PC terisolasi).

Mau versi baru beberapa hari lebih awal? Nyalakan **Get new versions early (beta)** di Settings → Updates aplikasi, atau jalankan `aba update channel beta`. Beta ditandatangani dan diperiksa persis seperti rilis, dan kamu pindah ke rilis saat itu keluar.

## Keterbatasan jujur

- **Ini wire tripwire, bukan tameng.** Ia menangkap infostealer yang mencari file. Stealer yang hanya mengambil data browser aslimu dan tidak pernah menyentuh bait tidak akan memicunya. Kode ABA terbuka, jadi stealer bisa dibuat tahu bahwa ia ada: yang tidak bisa ia lakukan dengan murah sekarang adalah membedakan file mana yang bait (nama-namanya berbeda tiap instalasi, catatan milik ABA sendiri tertutup untuknya, app palsu bertahan untuk sekadar tampak, dan memeriksa apakah browser benar-benar terpasang tidak membantu melawan profil palsu di dalamnya). Stealer yang membaca daftar profil masing-masing browser dan hanya mengambil itu, dan tidak ada apa pun lain di PC, masih tetap di bawah garis.
- **Untuk ransomware ini juga wire tripwire, dan terlambat.** ABA menghentikan ransomware saat ia mencapai satu bait, bukan sebelumnya: apa pun yang ia enkripsi di jalannya, dan sepersepuluh detik sebelum pemblokiran, sudah hilang, kecuali [undo ransomware](#undo-ransomware-windows-macos) aktif (dan tidak ada yang menghapus salinannya: ransomware yang berjalan sebagai administrator bisa). Baits berlokasi di tempat stealer mencari, bukan di awal setiap folder yang dilalui ransomware. Ransomware yang membaca satu file sebelum menulis ulangnya tertangkap sebagai pembaca; di dalam program yang kamu percayai ia hanya tertangkap oleh aturan dua folder, dan hanya di mana sistem menyatakan sebuah open untuk menulis (Windows dan macOS, bukan Linux).
- **Kecepatan.** Dengan pemblokiran instan, stealer diblokir sekitar 0,1 detik setelah membuka satu bait (ia mendapat isi bait palsu, bukan data aslimu). Tanpa itu, ABA menunggu log event: beberapa ms hingga sekitar 1 detik. Stealer yang mengunggah setiap item saat ia membacanya mungkin sudah mendapat sesuatu lebih dulu; pemblokiran menghentikan apa pun yang belum ia kirim.
- **Pembaca yang sudah pergi tidak bisa membantunya ke induknya.** ABA memblokir program yang memulai pembaca kritis dengan mencobanya saat program itu masih hidup (pemblokiran instan melakukan itu). Pembaca yang keluar sebelum event-nya datang, di PC tempat pemblokiran instan tidak bisa memisahkannya, dilaporkan dan diputus koneksinya, tetapi apa yang memulainya tidak diketahui. Internet filenya tetap terputus sama sekali.
- **Pemblokiran instan sengaja berhati-hati.** Ia melewati program yang berjalan sebagai administrator dan apa pun yang tidak bisa ditentukan dengan pasti; yang itu tetap tertangkap lewat jalur log event, hanya sedikit belakangan.
- **Kode di dalam browser yang sedang kamu pakai tidak diblokir.** Ketika jendela browser yang kamu pakai membuka profil palsu (satu add-on, atau stealer yang menyisipkan kodenya), ABA memutus internet semua jendela browser itu alih-alih, sampai kamu memberikannya kembali; ia tidak bisa menarik kode yang disisipkan (tutup browser dan buka lagi). Ia memblokir program yang menyisipkan kodenya hanya selama program itu masih punya cara masuk ke browser, dan hanya satu yang ABA akan memblokir untuk membaca satu bait (yang bertanda tangan disebut, bukan diblokir). Browser yang berjalan di latar tanpa jendela terbuka ("biarkan berjalan di latar" di Chrome, startup boost di Edge) dihitung sebagai yang tidak siapa pun pakai, dan diblokir jika ia membuka profil palsu. Browser milik stealer yang sudah keluar saat ABA memeriksa dilaporkan, tanpa ada yang lagi bisa diblokir. Semua ini untuk sekarang hanya Windows; di Linux dan macOS browser yang membuka profil palsu-nya hanya peringatan.
- **Malware admin.** Malware yang berjalan sebagai administrator bisa menghentikan layanan, menghapus kebijakan audit atau membuang filter. ABA memberi peringatan bila audit dimatikan, tetapi tidak bisa membela diri terhadap penyerang yang sudah memiliki PC itu.
- **Kalau layanan dimatikan di tengah insiden, apa yang ia blokir dihentikan.** Sebuah penahanan yang tidak ada lagi yang membukanya akan terblokir permanen. Itu hanya terjadi kalau layanan crash atau dimatikan; menghentikan, membarui atau menginstal ulangnya melepaskan penahanan dengan benar (program yang terkunci tetap tertunda).
- **Sisipan dinilai dari hasilnya, bukan ditonton saat berlangsung.** Melihat satu proses menulis kode ke proses lain butuh driver kernel atau penanda tangan antivirus terlindungi Microsoft, yang tidak ada pada ABA. Ia menangkap stealer yang disisipkan berdasarkan apa yang dibacanya (imbasan) dan, di dalam program Windows, oleh kode yang disisipkannya di memori. Stealer yang disisipkan ke app yang kamu percayai dan hanya membaca *satu* bait yang sama sekali kamu percayai app itu itu akan lolos; tidak ada yang nyata bekerja begitu, tapi mungkin terjadi. Pemeriksaan memori melewati program yang sah-sah saja menghasilkan kode (.NET, Java, browser), dan trik baru yang menyamarkan kode disisipkan sebagai file di disk (module stomping, process ghosting) tidak dideteksinya; aturan imbasan tetap berlaku untuk mereka. Proses desktop milik Windows sendiri (`explorer.exe` dan beberapa lain) tidak pernah diblokir bahkan dengan kode disisipkan di dalamnya: internetnya diputus alih-alih.
- **Popup desktop butuh kamu masuk login.** Deteksi selalu dicatat dan notifikasi ponsel selalu terkirim, dan respons tetap dijalankan dengan atau tanpa itu.
- **Ada perangkat lunak sah yang membaca file** (backup, sinkron, alat pencarian, Edge setelah start). Kalau itu bertanda tangan dan terpasang, ABA mencatatnya senyap dan tidak mengganggumu; yang lain menanyakan, dan satu klik pada *It's mine* menangani itu. Mencatat pembacaan senyap seperti ini juga berarti stealer yang bersembunyi di dalam program terpasang yang membaca satu bait lalu berhenti tidak memunculkan popup; yang melanjutkan membaca data beberapa aplikasi masih memunculkan. Alat backup yang menyalin seluruh AppData-mu terlihat seperti satu imbasan; izinkan membaca semuanya dengan `aba ignore add "<path>" --signer <publisher>` (atau *It's mine* pada alert imbasan, untuk program bertanda tangan).
- **Coding agent dipercaya untuk membaca.** Coding agent yang dikenal di kantor tidak pernah dihentikan, jadi apa pun yang membuat agen membaca untuknya juga tidak: prompt injection, perintah yang membuatmu menyalinnya, ekstensi jahat yang berjalan di dalam VS Code atau Cursor. Apa pun tanpa tanda tangan antara agen dan pembacaan, dan apa pun yang tak dipercaya yang memulainya, tetap dinilai seperti sebelumnya.
- **`~/.aws/credentials` dibaca oleh setiap AWS SDK** (OpenCode, Claude Code, VS Code, Terraform…), jadi program *bertanda tangan* yang membacanya hanya dicatat. Program tanpa tanda tangan, host skrip dan runtime tetap memicunya, dan bait lain tidak terpengaruh.
- **Laporan setelah tertangkap hanya bisa menyebut apa yang ABA bisa lihat**, dan mengatakannya begitu saat tidak bisa membedakan.
- **Profil rendah, bukan tersembunyi.** Layanan dan folder program disebut "File Access Monitor" agar tidak mengiklankan diri kepada malware yang mencari jebakan (honeypot), sementara daftar aplikasi terpasang dan menu Start Windows menampilkannya sebagai **A Better Antivirus** agar selalu mudah ditemukan, dan begitu juga properti file programnya (lihat [Apa itu famsvc.exe?](https://github.com/vulnix0x4/a-better-antivirus#what-is-famsvcexe-file-access-monitor)).

## Yang berubah di PC-mu

| Apa | Di mana | Dibatalkan oleh uninstall |
|---|---|---|
| Program | `C:\Program Files\File Access Monitor` | ✓ |
| Layanan | `FileAccessMonitor`, tampil sebagai "File Access Monitor", menjalankan `famsvc.exe` (salinan `aba.exe`; LocalSystem, otomatis mulai) | ✓ |
| Data, notifikasi, log | `C:\ProgramData\FileAccessMonitor` (hanya admin; ringkasan status di `public\`) | notifikasi disimpan kecuali `--purge` |
| Kebijakan audit | "Audit File System: Success" | ✓ dipulihkan seperti semula |
| Bukti | `C:\ProgramData\FileAccessMonitor\evidence` (hanya admin): satu folder per program yang tertangkap | disimpan kecuali `--purge` |
| Baits | folder-mu + folder app palsu | ✓ (file yang kamu buat sendiri disimpan) |
| Filter firewall | penyedia WFP "A Better Antivirus" (hanya saat memberi respons) | ✓ |
| Fitur tambahan yang kamu nyalakan (jebakan miner, undo ransomware, NetShield…) | setelannya sendiri, dicantumkan dalam status ABA | ✓ |
| Ikon di sebelah jam | ikon tray aplikasi ABA, dimulai sebagai kamu saat masuk (`aba tray off` menyembunyikannya) | ✓ ditutup oleh uninstall |
| Aplikasi terpasang & menu Start | entri **A Better Antivirus** di aplikasi terpasang dan menu Start Windows | ✓ |
| PATH | menambahkan folder program | ✓ |

**Yang keluar jaringan:** notifikasi ponsel yang kamu siapkan; kalau kamu mengizinkan, pembuatan token canary (emailmu dikirim ke canarytokens.org); dengan pembaruan otomatis aktif, permintaan harian ke `update.abetterantivirus.com` untuk rilis terbaru; daftar blok NetShield, kalau itu aktif; dan, kalau ada yang tidak ada di instalasinya, versi ABA sendiri dari daftar kolam jebakan miner atau aplikasi desktop, dari rilis yang sama di situs pembaruan dan diperiksa terhadap tandatangannya. Tidak ada lagi, tanpa telemetry.

## Pertanyaan umum

Jawaban lebih banyak ada di [situs](https://abetterantivirus.com), termasuk bagaimana ABA menyatu di samping Defender dan alat keamanan lain: [ABA vs antivirus](https://abetterantivirus.com/aba-vs-antivirus/).

### Apakah ABA memperlambat PC-ku?

Tidak, bukan cara antivirus tradisional. ABA tidak punya driver kernel, tidak memindai file-mu dan tidak memeriksa setiap file yang dibuka programmu. Ia menaruh beberapa sisikan bait dan membiarkan sistem operasi memantau hanya itu: di Windows, audit file bawaannya (aturan audit NTFS pada setiap bait) dan opportunistic lock pada setiap bait, keduanya bawaan Windows; di Linux, tanda fanotify; di macOS, eslogger Apple. Program yang tidak pernah menyentuh bait tidak pernah bertemu ABA. Selama tidak ada yang menyentuh satu pun, layanan sebagian besar hanya menunggu: dalam uji diam 10 menit pada mesin virtual Windows 11 ia memakai sekitar 0,4% satu inti processor dan 70 MB memori. Begitu satu bait dibuka, ABA memeriksa program itu saja (tandatangannya, dari mana ia berjalan), itu memakan milidetik. Di macOS, eslogger melaporkan setiap file yang dibuka di Mac dan ABA memilih bait-baitnya, itu sedikit lebih mahal pada Mac yang sibuk. Tampilan 3D beranimasi aplikasi desktop memakai processor dan grafis sebagian jendela terbuka; tutupnya dan ABA tetap melindungimu tanpa itu.

### Apa itu famsvc.exe ("File Access Monitor")?

Ini layanan latar ABA, bukan malware. `famsvc.exe` adalah salinan identik dari `aba.exe` yang dijalankan Windows sebagai layanan **File Access Monitor** (`FileAccessMonitor`), sebagai LocalSystem, dari `C:\Program Files\File Access Monitor\famsvc.exe`. Nama netral itu sengaja: stealer yang menyusun daftar layanan tidak melihat "antivirus" di situ, sementara aplikasi terpasang dan menu Start menampilkannya ABA dengan nama. Untuk mengecek yang milikmu:

- Klik kanan, **Properties → Details**: nama produk *A Better Antivirus*, nama file asli `aba.exe`, versinya, dan alamat proyek ini.
- `aba doctor` menyebut layanan dan program persis yang ia jalankan, dan mengatakan itu bila pernah diubah.
- Rilis tidak ditandatangani kode, jadi bandingkan SHA-256-nya dengan `SHA256SUMS.txt` rilis (baris untuk `aba_<version>_windows_amd64.exe`, atau `arm64`): `(Get-FileHash "C:\Program Files\File Access Monitor\famsvc.exe").Hash`. Daftar itu sendiri memuat tanda tangan rilis ABA, yang diperiksa updater.

Di macOS layanan yang sama adalah daemon launchd `com.fileaccessmonitor.service`, menjalankan `famsvc` di dalam `/Library/Application Support/File Access Monitor/File Access Monitor.app` (nama yang kamu nyalakan di bawah Full Disk Access). Di Linux itu unit systemd `file-access-monitor.service`, menjalankan `/usr/local/lib/file-access-monitor/famsvc`. `sudo aba doctor` menampilkan keduanya, dan `/usr/local/bin/aba` adalah tautan ke program yang sama.

## Linux dan macOS (belum matang)

Windows tempat ABA dimulai dan tempatnya paling lama dipakai. Perlindungan utamanya juga berjalan di Linux dan macOS, dan setiap perubahan dibangun dan diuji unit untuk keduanya. Keduanya masih baru: ceritakan bagaimana hasilnya di milikmu, di [Discord](https://discord.gg/9SBt5BvGjh) atau di [hello@abetterantivirus.com](mailto:hello@abetterantivirus.com).

### macOS 14 atau lebih baru

Unduh **[ABA-macOS.pkg](https://update.abetterantivirus.com/stable/ABA-macOS.pkg)** (Apple silicon dan Intel) lalu bukanya. Tidak ditandatangani kode, jadi kalau pertama kali macOS mengatakan tidak bisa memeriksa paketnya: buka *System Settings → Privacy & Security*, gulir ke bawah, klik **Open Anyway** di samping pesan tentang ABA-macOS.pkg, lalu buka lagi. Cek SHA-256-nya terhadap `SHA256SUMS-macos.txt` lebih dulu (`shasum -a 256 ABA-macOS.pkg`). Lalu nyalakan **Full Disk Access** untuk **File Access Monitor** di *System Settings → Privacy & Security → Full Disk Access*: tanpa itu, macOS tidak memberitahukan ABA siapa yang membuka file. Karena ABA tidak ditandatangani, macOS mungkin menganggap ABA yang diperbarui sebagai program lain dan menghentikan Full Disk Access-nya; ABA lalu memperingatkanmu di desktop dan ponselmu, dan `sudo aba doctor --fix` membuka setelan itu (matikan lalu nyalakan lagi). Di macOS 27 penginstal mungkin tidak diizinkan membuat beberapa folder bait di `~/Library/Application Support`; penyiapan lalu mengeluarkan bait-bait itu, dan ABA menanamkannya sendiri begitu ia punya Full Disk Access (`sudo aba doctor` menampilkan yang masih menunggu).

- **Yang berfungsi:** mendeteksi satu bait dibuka lewat **`eslogger`** Apple, beberapa milidetik setelah pembukaan, termasuk pembacaan lewat hard link dan salinan yang dibuat lewat Finder, lalu dihubungkan kembali ke skrip yang meminta Finder untuk itu (bantu salin Finder ikut diblokir bersama skrip itu, dan hanya saat itu). Pemblokiran dengan **`pid_suspend`**, yang pengguna program itu sendiri tidak bisa membatalkan. Memutus koneksi program yang terkunci, dan di mode Strict memutus seluruh Mac dengan **`pf`** sementara notifikasi ponsel ABA tetap terkirim. Menilai program berdasarkan **tanda tangan kodenya** (Apple, Developer ID, App Store) dan berdasarkan apa yang memulainya. Popup desktop, notifikasi ponsel, laporan setelah tertangkap, NetShield, layanan **launchd**, pembaruan otomatis, dan `aba uninstall [--purge]`. Kalau iCloud Drive menyinkronkan Desktop dan Documents-mu, penyiapan menanyakannya sebelum menanam decoy di sana, karena akan muncul di perangkat Apple lainmu.
- **Belum ada:** menahan pembuka di dalam open-nya, sebelum ia membaca (butuh entitlement Endpoint Security dari Apple, sudah diminta), memutus internet satu program saja (butuh entitlement Network Extension), dan pemeriksaan kode disisipkan. Rahasia disimpan di file yang hanya root bisa membaca, bukan di keychain sistem.

### Linux (dengan systemd)

```sh
curl -fsSL https://update.abetterantivirus.com/install.sh | sh
```

Script itu mengunduh rilis terbaru untuk mesinmu, memastikan daftar checksum-nya memuat tanda tangan valid dari kunci rilis ABA, mengunduh dan mencocokkannya, lalu menjalankan penyiapan ([baca dulu](install.sh)). Ada juga file `.deb`, `.rpm` dan tarball di [halaman unduhan](https://abetterantivirus.com/download/), untuk amd64 dan arm64: pasang salah satunya, lalu jalankan `sudo aba install`.

- **Yang berfungsi:** kernel (**fanotify**) menghentikan program di dalam `open()`-nya atas satu bait sampai ABA menilainya, jadi stealer diblokir sebelum membaca satu byte pun; hard link dan salinan yang diberi nama ulang dikenali. Pemblokiran di grup **cgroup v2** yang hanya root yang mengendalikan, sehingga pengguna program itu tidak bisa membukanya. Memutus program yang terkunci dari internet, dan di mode Strict mengisolasi mesin, dengan **nftables** (notifikasi ponsel ABA tetap terkirim). Linux tidak punya tanda tangan kode, jadi ABA bertindak berdasarkan **siapa yang memasang program** (satu paket: `dpkg`, `rpm`, `pacman`, `apk`, snap atau flatpak sistem, di folder yang hanya root bisa tulis) dan **apa yang memulainya**: `cat` yang diketik di terminalmu hanya peringatan, `cat` yang sama dijalankan skrip dari unduhan adalah stealer. Popup desktop dengan pilihan yang sama seperti di Windows, bait yang terhapus atau diganti dikembalikan dalam satu detik (menyebut siapa yang melakukannya), kepercayaan untuk backup terjadwal yang dikunci ke baris perintah persisnya, profil palsu di dalam Firefox dan browser berbasis Chromium aslimu, layanan **systemd**, pembaruan otomatis, dan `aba uninstall [--purge]`.
- **Belum ada:** rahasia disimpan di file yang hanya root bisa membaca, bukan dienkripsi dengan kunci mesin; tanpa nftables (sisi iptables saja) ABA tetap memblokir, tetapi tidak bisa memutus internet, dan mengatakannya.
- **SELinux** (Fedora, RHEL, CentOS Stream): penyiapan memberi label folder program ABA `bin_t`, sehingga systemd menjalankan layanan sebagai layanan biasa (dengan aturan `semanage fcontext` kalau `semanage` terpasang; `sudo aba uninstall` menghapusnya). Diuji pada Fedora 45 (enforcing) dan Ubuntu 24.04 serta 26.04 (AppArmor tidak butuh apa pun). `sudo aba doctor` menampilkan label dan domain layanannya.

## Membangun

Repositori ini berisi CLI ABA. Kamu butuh Go (lihat `go.mod`):

```
go test ./...
go build -o dist/aba.exe ./cmd/aba
```

Uji integrasi khusus admin (aturan audit asli, log Keamanan, WFP) dijalankan lokal dari shell yang berizin dengan `ABA_INTEGRATION=1 go test ./internal/integration/`, dan rangkaian end-to-end penuh (pasang → stealer palsu → bekukan/hentikan/isolasi → uninstall) dijalankan di mesin virtual Windows, Linux dan macOS sebelum rilis. Lihat [CONTRIBUTING.md](CONTRIBUTING.md).

## Keamanan

Temukan cara memblokir atau menyalahgunakan ABA? Laporkan secara pribadi: lihat [SECURITY.md](SECURITY.md).

## Lisensi

Kode di repositori ini dilisensikan di bawah GPL-3.0. Penginstal aplikasi ABA tercakup oleh [LICENSE-APP.md](LICENSE-APP.md).
