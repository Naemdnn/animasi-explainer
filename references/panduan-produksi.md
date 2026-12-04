# Panduan Produksi Animasi Explainer

Gunakan hanya bahagian yang sesuai dengan brief dan tool yang tersedia. Spesifikasi ini disusun semula daripada prompt sumber; ia panduan teknikal, bukan tetapan wajib. Simpan keputusan khusus setiap projek dalam profil projek.

## Profil projek

Rekodkan: topik, tujuan, penonton, bahasa narasi/teks, durasi, kata sasaran, saiz/aspek, platform, gaya/palet, watak utama, lokasi, suara, model/connector imej, kaedah animasi, muzik/SFX, bajet/kuota, peringkat kelulusan, format output.

Contoh profil asal prompt: “Hargai Masa”, lebih kurang 3 minit, Bahasa Melayu Malaysia, 1080×1920 9:16, dua watak utama, ilustrasi rata berwarna yang disimpan sebagai aset raster, narasi dan grafik dianimasikan melalui kod. Angka 471 kata pada 150–165 kata/minit ialah anggaran sumber dan perlu disesuaikan dengan jeda, sebutan serta rentak sebenar.

## Bahasa visual dan komposisi

- Gunakan bentuk rata, geometri ringkas, tepi bersih dan palet terhad; elakkan tekstur/gradien jika gaya flat telah dipilih.
- Beri setiap babak satu tempat dan satu gagasan visual utama. Latar yang relevan lebih baik daripada kad warna kosong.
- Untuk 9:16, reka dalam bingkai tegak dari awal. Lindungi zon yang tertutup UI platform; letakkan teks dan wajah di zon selamat. Watak biasanya berada di bahagian tengah/bawah dengan ruang berdiri yang cukup.
- Sesuaikan skala teks untuk skrin kecil. Elakkan elemen terlalu padat dan jangan crop komposisi lebar menjadi portrait.
- Jangan gunakan logo, maskot atau identiti visual pihak ketiga. Hasilkan bahasa visual asli.
- Sasaran sumber: lokasi baharu setiap 3–4 saat; elemen baharu kira-kira setiap 2 saat; jangan biarkan watak atau kamera beku. Ubah rentak mengikut kepadatan narasi.

## Aliran aset raster

Gunakan imej raster untuk semua latar, watak dan props. Format utama: PNG untuk sprite/alpha, JPEG atau WebP untuk latar penuh. Jangan bina semula ilustrasi sebagai bentuk code-native. Jika bahan visual dibekalkan dalam format lain, eksport atau render kepada imej raster sebelum animasi.

- Untuk seni flat, minta bentuk geometri, warna rata, tepi bersih dan palet terhad dalam imej raster. Ketajaman visual datang daripada reka bentuk sumber dan resolusi yang mencukupi.
- Reka setiap imej pada nisbah sasaran; jangan crop komposisi lebar menjadi portrait jika ia memotong watak, ruang lantai atau papan tanda.
- Latar utama: minta tiada manusia/haiwan, pandangan jelas, ruang lantai dan permukaan kosong (papan, skrin, muka surat) untuk watak serta teks animasi.
- Helaian watak: satu deskripsi tepat bagi umur, rambut/tudung, wajah dan setiap pakaian dengan warna. Ulang deskripsi yang sama dalam semua helaian. Buat hanya pandangan, emosi dan pose yang diperlukan skrip.
- Untuk latar telus, jana PNG dengan alpha jika tool menyokongnya. Jika tidak, gunakan chroma key rata yang tiada pada pakaian atau props.
- Periksa dimensi sebenar setiap output; jangan andaikan generator mematuhi nisbah yang diminta. Crop ke sasaran hanya jika tidak memotong kandungan penting. Tile kecil sesuai untuk shot ringkas dan zoom rendah.
- Simpan ikut folder seperti `assets/refs/`, `assets/plates/`, `assets/sheets/`, `assets/props/`, `assets/vo/`, `assets/sfx/`; simpan juga log nama fail, sumber asal dan ringkasan prompt.
- Bentangkan contact sheet setiap kelompok dengan nama aset yang boleh dibaca.

HyperFrames, HTML/CSS/JS dan FFmpeg boleh digunakan sebagai renderer/timeline. Grafik ringkas, teks dan label boleh dilukis oleh kod di atas imej raster; watak dan latar kekal sebagai aset raster. Jangan pasang repositori atau skill pihak ketiga tanpa keperluan jelas; periksa sumber, kebergantungan dan arahan sebelum menggunakannya.

## Reka bentuk dan jana aset raster

1. Mulakan setiap prompt seni dengan style core projek yang stabil. Kunci masa, tempat, bahan dan sumber cahaya dalam satu ayat.
2. Gunakan 1–3 rujukan gaya yang dibenarkan, dengan komposisi konsisten; buang/crop logo jika tidak relevan.
3. Latar utama: minta tiada manusia/haiwan, pandangan jelas, ruang lantai dan permukaan kosong (papan, skrin, muka surat) untuk animasi teks.
4. Helaian watak: satu deskripsi tepat bagi umur dewasa/kanak-kanak, rambut/tudung, wajah dan setiap pakaian dengan warna. Ulang deskripsi yang sama dalam semua prompt. Buat pandangan/emosi/pose hanya yang diperlukan skrip.
5. Helaian watak/props untuk chroma key: latar hijau rata hanya jika warna itu tidak muncul pada subjek; ruang antara objek; badan penuh; tiada objek terpotong atau bersentuhan.
6. Quad sheet boleh memuatkan empat adegan portrait dalam grid 2×2 dengan gutter putih. Periksa garis belah, trim gutter, tepi setiap tile dan resolusi selepas crop. Tile yang kecil hanya sesuai untuk shot ringkas dan zoom rendah.
7. Periksa dimensi sebenar setiap output; jangan andaikan model mematuhi nisbah diminta. Crop ke sasaran hanya jika ia tidak memotong kaki, papan tanda atau maklumat penting. Jika crop merosakkan komposisi, jana semula hanya selepas kelulusan yang sesuai.
8. Simpan ikut folder seperti `assets/refs/`, `assets/plates/`, `assets/sheets/`, `assets/props/`, `assets/vo/`, `assets/sfx/`; simpan juga log nama fail, sumber asal dan ringkasan prompt.
9. Bentangkan contact sheet setiap kelompok, dengan nama aset yang boleh dibaca.

## Potong dan rig watak

- Jika chroma key digunakan, tentukan warna latar daripada kawasan border yang bersambung dahulu supaya warna pakaian gelap tidak terpadam. Guna alpha lembut di tepi dan nyahhijau fringe secara konservatif.
- Key lubang tertutup (ruang antara kaki, roda, bawah kerusi) hanya jika warnanya hampir sama dengan latar. Semak setiap potongan pada latar kontras.
- Kelompokkan potongan ikut watak, buang speck kecil, namakan sprite dan bentangkan contact sheet.
- Untuk rig kepala/badan, cari garis leher, pusat bahu, kotak mata dan warna kulit/lengan daripada piksel wajah/pakaian, bukan kawasan yang tertutup tudung atau kolar. Isi ruang yang terbuka di bawah kepala supaya gerakan tidak mendedahkan lubang.
- Gunakan panjang lengan relatif kepada tinggi watak dan two-bone IK jika puppet diperlukan. Kunci penyelesaian siku bagi setiap pose dan interpolasi sudut sendi supaya siku tidak flip. Gunakan tangan ringkas yang konsisten (rehat, tunjuk, terbuka, genggam).
- Pakaian berlengan panjang menutup lengan hingga pergelangan; tudung perlu berada di hadapan sambungan bahu. Untuk pose sisi/belakang, kekalkan sprite penuh jika pemisahan anggota tidak perlu.

## Timeline, shot dan kamera

- Jadikan masa sebagai sumber kebenaran. Setiap shot mempunyai t mula/akhir, narasi yang dicakupi, aset, aksi, grafik, gerakan kamera dan event bunyi.
- Jika menggunakan perkataan tepat sebagai anchor, bezakan ulangan melalui indeks kejadian. Mulakan visual sedikit sebelum frasa supaya gerak/teks tidak lewat.
- Sediakan satu fungsi/komponen bagi setiap shot dan kumpulkan mengikut bab. Pastikan shot kekal boleh dilukis sedikit di luar sempadan untuk transisi.
- Pastikan setiap frame boleh dibina semula daripada masa `t` (contohnya API seek) supaya render, semakan dan eksport konsisten. Rekod READY/END dan event bunyi jika renderer memerlukannya.
- Gunakan spring, pop, squash, puff atau transisi yang sesuai. Elakkan fade rata sebagai satu-satunya bahasa gerak.
- Gerakkan kamera dari satu kedudukan ke kedudukan lain dengan easing. Simpan kamera dan kandungan shot dalam transform yang sama; jangan keluar dari sempadan imej.
- Untuk aset quad beresolusi rendah, hadkan zoom; gunakan hero plate beresolusi penuh untuk close-up.
- Push boleh membawa shot lama keluar dan shot baharu masuk; transisi bab boleh menggunakan bentuk grafik berulang. Tetapkan durasi/event bunyi agar tidak menutup perkataan penting.

## Tingkah laku watak

- Beri nafas halus, angguk, kelip mata dengan sela rawak berseed, walk bob, entry/exit, dan reaksi yang berpadanan dengan baris narasi.
- Watak bercakap bertindak pada idea yang disebut: tunjuk, persembah, terkejut, mengangkat bahu atau meraikan.
- Tambah bayang sentuhan di lantai. Padankan kecerahan sprite dengan pencahayaan latar.
- Pastikan kaki berpijak, arah pandang betul dan pose sesuai dengan objek. Jangan tambah reaksi simbolik yang tidak sesuai dengan nada.

## Teks dan grafik

- Semua teks dalam bahasa yang ditetapkan. Taip teks mengikut masa jika gaya memerlukannya; saiz/posisi mesti jelas pada telefon.
- Letakkan label pada permukaan kosong latar apabila munasabah. Petakan segi empat papan/skrin terlebih dahulu agar perspektif/sempadan tidak lari.
- Kit grafik boleh merangkumi papan, tag berleader, kad nombor, tanda silang, cop, banner, gelembung dialog, tanda tanya/seru, puff, garis laju dan tint mood. Pilih sedikit elemen bagi setiap shot.
- Gunakan tarikh/tempat hanya jika kandungan benar-benar memerlukan. Gunakan ikon/warna konsisten dan hierarki teks yang mudah dibaca.
- Elakkan sari kata terbakar, emoji, panel UI berkilat dan fakta pada kad kosong jika narasi boleh digambarkan dalam tempat.

## Narasi dan bunyi

- Tulis untuk didengar: ayat pendek, jeda semula jadi, istilah/nama sukar dieja secara fonetik untuk TTS sambil mengekalkan ejaan betul pada skrin. Tulis nombor sebagai perkataan dalam skrip suara jika TTS lebih jelas.
- Jangan gunakan TTS untuk tilawah al-Quran. Semak sebutan nama dan istilah sensitif secara manual.
- Jana satu klip per bab atau segmen logik. Gunakan satu take dahulu; jangan ulang panggilan berbayar tanpa kebenaran. Periksa tempoh setiap fail.
- Sasarkan kadar pertuturan sesuai untuk bahasa dan gaya. Jangan mempercepatkan audio secara ekstrem untuk mengejar durasi; ringkaskan skrip.
- Potong jeda panjang dengan teliti, tinggalkan ruang di pertukaran bab, dan letak lead-in pendek. Hasilkan timestamp perkataan daripada audio akhir yang telah diedit, kemudian bandingkan transkrip dengan skrip sebelum animasi akhir.
- Letakkan 2–3 trek muzik bebas royalti jika durasi memerlukan variasi, crossfade pada perubahan besar. Duck muzik ketika suara. Letakkan SFX pada puncak peristiwa dan rendahkan semasa pertuturan. Simpan sumber dan lesen dalam `credits.txt`.
- Periksa imbangan: suara jelas melebihi latar; normalkan mengikut sasaran platform (contoh sumber: -14 LUFS, true peak -1 dBFS) jika sesuai.

## Semakan dan render

Sebelum render penuh, hasilkan contact sheet setiap bab dengan sampel sekala (contoh sumber: satu frame setiap dua saat). Cari: teks kosong/overflow, teks atas muka, tepi hitam, kaki terapung, latar berturut-turut yang membosankan, tempoh panjang tanpa elemen baharu, salah eja, mismatch narasi, dan bunyi yang tersasar.

Render pada fps/resolusi sasaran. Gunakan motion blur hanya jika gaya dan kapasiti renderer sesuai. Pecahkan render panjang kepada bahagian yang boleh dijana semula; simpan salinan shot sebelum perubahan besar. Selepas render, semak audio/video, bingkai tunggal yang meloncat, cut tidak sengaja, tempoh keseluruhan, dan kesesuaian nisbah.

## Susunan kelulusan yang dicadangkan

Untuk projek seperti prompt sumber, gunakan dua pintu:

1. Tunjukkan skrip + papan cerita ringkas; tunggu OK sebelum seni.
2. Tunjukkan look test 10 saat dan contact sheet; tunggu OK sebelum aset penuh.
3. Teruskan secara kelompok dengan contact sheet untuk semakan berkala.
4. Sebelum render akhir, tunjukkan sampel babak atau contact sheet.

Jangan berhenti menunggu kelulusan yang tidak diminta. Jika ada kos/kuota nyata, nyatakan dan minta kebenaran apabila arahan pengguna belum meliputinya.
