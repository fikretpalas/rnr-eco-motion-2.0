# USB İletişim Raporu — RNR ECO MOTION 2.0 (USB HID hareket kartı)

[English](README.md) · **Türkçe**

> **Gayriresmî.** Bu belge kart üreticisiyle bağlantılı değildir. Kartın **Mach3** ile çalıştırılması sırasında USB trafiği **Device Monitoring Studio** ile gözlemlenerek, birlikte çalışabilirlik amacıyla hazırlanmıştır.

> **Kaynak beyanı.** Bu rapordaki her şey, kartın USB trafiğinin gözlemlenmesinden ve Mach3 ile yapılan testlerin sonuçlarının yorumlanmasından elde edilmiştir. Kartı üreten şirkete ait hiçbir gizli bilgi, belge, kaynak kod veya yazılım dosyası kullanılmamış ve burada paylaşılmamıştır.

> **Araştırma amacı.** Bu çalışmanın amacı kartın USB HID iletişimini anlamak ve bulguları, donanımla birlikte çalışabilen bağımsız bir CNC kontrol yazılımı geliştirmek için kullanmaktır. Analiz uyumluluğu ve yazılım geliştirmeyi desteklemek içindir; üreticinin yazılımını çoğaltmak veya dağıtmak için değildir.

![RNR ECO MOTION 2.0 CNC kontrol kartı](images/card.jpg)

## 1. Cihaz tanımı (USB descriptor'ları)

| Alan                         | Değer                                                |
| ---------------------------- | ---------------------------------------------------- |
| USB                          | 2.0, Full Speed                                      |
| VID / PID                    | `0xA720` / `0xF803`                                  |
| Üretici                      | RobotAndRobot.com                                    |
| Ürün                         | RNR ECO MOTION 2.0                                   |
| Ürün sürümü                  | 3.0                                                  |
| Seri numarası                | `816FAD79CE5`                                        |
| Aygıt sınıfı                 | 0x00 (arayüz düzeyinde tanımlı)                      |
| Arayüz                       | 1 arayüz, HID (sınıf 3), 2 endpoint; bcdHID 1.10     |
| Kontrol pipe azami boyutu    | 64 B                                                 |
| Güç                          | MaxPower 100 mA (0x32)                               |
| HID report descriptor uzunluğu | 56 B                                               |
| Usage Page                   | `0xFF00` (Vendor Specific)                           |

İncelenen tüm kartlarda aynı seri numarası görüldü.

### HID report yapısı

| Report | Yön                | Boyut       | Hat üzerindeki uzunluk |
| ------ | ------------------ | ----------- | ------------------ |
| 1      | Kart → PC (Input)  | 24 × 16 bit | 1 + 48 = 49 bytes  |
| 2      | PC → Kart (Output) | 4 × 16 bit  | 1 + 8 = 9 bytes    |
| 3      | PC → Kart (Output) | 13 × 16 bit | 1 + 26 = 27 bytes  |

Mantıksal aralık işaretli 16 bit değerdir (−32768…32767); analiz aracı alt sınırı işaretsiz gösterir.

## 2. Nasıl okunur

![legend](svg/tr/legend.svg)

- Kutulardaki sayılar **onluk bayt değerleridir (0–255)**. Harf içeren kutular değişken baytlardır (0–255).
- Kutunun üstündeki küçük sayı **bayt indeksidir** (0 = report ID).
- Çok baytlı alanlar **little-endian** işaretli int32'dir (önce düşük bayt).
- **B** başlık bayrağı: normalde 0, Mach3 limit-override modundayken 64 (0x40).
- **SS** 16 bitlik paket sırasıdır; her pakette 1 artar, RESET paketinde 0'dır.
- Paketin kullanılmayan kuyruğu, cihazın bildirdiği output report uzunluğuna kadar sıfırla doldurulur.

## 3. Kart → PC · Report 1 (input, 1 + 48 bayt)

### Input report (Report 1)

Kart tarafından sürekli gönderilir. Konum ve probe alanları int32 little-endian'dır. Kutu indeksleri report ID'yi içerir (0 = ID). Bayt 41 = çıkış durumları (4 bit), bayt 42 = giriş durumları (4 bit).

![r1](svg/tr/r1.svg)

Aşağıdaki tablo 4 bitlik çıkış ve giriş değerlerinin 0–15 örneklerini gösterir (🟥/🟦 = bit 1, ⬜ = bit 0):

| Değer | İkili  | Bayt 41 · çıkışlar (bit3…bit0) | Bayt 42 · girişler (bit3…bit0) |
| ----- | ------ | ----------------------------- | ---------------------------- |
| 0     | 0000   | ⬜⬜⬜⬜                          | ⬜⬜⬜⬜                         |
| 1     | 0001   | ⬜⬜⬜🟥                          | ⬜⬜⬜🟦                         |
| 2     | 0010   | ⬜⬜🟥⬜                          | ⬜⬜🟦⬜                         |
| 3     | 0011   | ⬜⬜🟥🟥                          | ⬜⬜🟦🟦                         |
| 4     | 0100   | ⬜🟥⬜⬜                          | ⬜🟦⬜⬜                         |
| 5     | 0101   | ⬜🟥⬜🟥                          | ⬜🟦⬜🟦                         |
| 6     | 0110   | ⬜🟥🟥⬜                          | ⬜🟦🟦⬜                         |
| 7     | 0111   | ⬜🟥🟥🟥                          | ⬜🟦🟦🟦                         |
| 8     | 1000   | 🟥⬜⬜⬜                          | 🟦⬜⬜⬜                         |
| 9     | 1001   | 🟥⬜⬜🟥                          | 🟦⬜⬜🟦                         |
| 10    | 1010   | 🟥⬜🟥⬜                          | 🟦⬜🟦⬜                         |
| 11    | 1011   | 🟥⬜🟥🟥                          | 🟦⬜🟦🟦                         |
| 12    | 1100   | 🟥🟥⬜⬜                          | 🟦🟦⬜⬜                         |
| 13    | 1101   | 🟥🟥⬜🟥                          | 🟦🟦⬜🟦                         |
| 14    | 1110   | 🟥🟥🟥⬜                          | 🟦🟦🟦⬜                         |
| 15    | 1111   | 🟥🟥🟥🟥                          | 🟦🟦🟦🟦                         |

Pascal ile okuma (Delphi uyumlu; `ReadFile` ile alınan 49 baytlık Report 1, `buf[0]` = 1):

```pascal
function Int32At(i: Integer): LongInt;   // little-endian
begin
  Result := LongInt(DWORD(buf[i]) or (DWORD(buf[i+1]) shl 8) or
            (DWORD(buf[i+2]) shl 16) or (DWORD(buf[i+3]) shl 24));
end;

X := Int32At(9);  Y := Int32At(17);  Z := Int32At(25);  A := Int32At(33);
Outputs := buf[41] and $0F;   // 4 bits
Inputs  := buf[42] and $0F;   // 4 bits
```

## 4. PC → Kart · Report 2 (9 bayt, komutlar)

Aşağıdaki kod örnekleri şu yardımcıları kullanır (Pascal, Delphi uyumlu):

```pascal
function HidWrite(h: THandle; buf: Pointer; n: DWORD; written: PDWORD; ov: Pointer): BOOL;
  stdcall; external 'kernel32.dll' name 'WriteFile';

var
  H: THandle;        // CreateFile ile açılan HID aygıtı
  OutLen: Integer;   // output report uzunluğu (27)
  Seq: Word;         // paket sırası

procedure Send(const p: array of Byte);          // kalanı sıfırla doldurulur
var buf: array[0..63] of Byte; n: DWORD;
begin
  FillChar(buf, SizeOf(buf), 0);
  Move(p[0], buf[0], Length(p));
  HidWrite(H, @buf[0], OutLen, @n, nil);
end;

procedure PutL(var p: array of Byte; at: Integer; v: LongInt);   // int32 little-endian
begin
  p[at] := Byte(v and $FF);              p[at + 1] := Byte((v shr 8) and $FF);
  p[at + 2] := Byte((v shr 16) and $FF); p[at + 3] := Byte((v shr 24) and $FF);
end;

function NextSeq: Word;
begin
  Inc(Seq); Result := Seq;
end;

procedure Cmd2(cmd, k: Byte; s: Word);           // Report 2: 2 cmd B SS SS K 0 0 0 (B = 0)
var p: array[0..8] of Byte;
begin
  FillChar(p, SizeOf(p), 0);
  p[0] := 2; p[1] := cmd;
  p[3] := Byte(s and $FF); p[4] := Byte(s shr 8);
  p[5] := k;
  Send(p);
end;
```

### Komut 7 · CONNECT_A (RESET)

Bağlantının başlangıcı. Sıra her zaman 0'dır; sayaç burada yeniden başlar.

![r2_07](svg/tr/r2_07.svg)

Gönderme:

```pascal
Seq := 0;  Cmd2(7, 0, 0);            // sıra her zaman 0
```

### Komut 2 · CONNECT_B

RESET'ten hemen sonra gönderilir.

![r2_02](svg/tr/r2_02.svg)

Gönderme:

```pascal
Cmd2(2, 0, NextSeq);
```

### Komut 3 · IDLE

Keep-alive olarak her 20 ms'de gönderilir. K = çıkış pini bitleri (düşük 4 bit, 0–15).

![r2_03](svg/tr/r2_03.svg)

Gönderme:

```pascal
Cmd2(3, OutBits, NextSeq);        // OutBits = çıkış bitleri 0..15
```

### Komut 6 · DONE

G-code sonu ve jog sonu. Kart lambası 1 okuyana kadar her 100 ms'de tekrarlanır (en fazla 10 deneme).

![r2_06](svg/tr/r2_06.svg)

Gönderme:

```pascal
Cmd2(6, OutBits, NextSeq);
```

### Komut 10 · RUN (G-code / jog başlangıcı)

Hareket dilimlerinden önce bir kez gönderilir.

![r2_10](svg/tr/r2_10.svg)

Gönderme:

```pascal
Cmd2(10, 0, NextSeq);
```

### Komut 10 · RUN (geri çekme)

Homing sonrası geri çekme sırasında: E = eksen (0=X, 1=Y, 2=Z, 3=A).

![r2_10b](svg/tr/r2_10b.svg)

Gönderme:

```pascal
Cmd2(10, Axis, NextSeq);      // Axis (eksen): 0=X 1=Y 2=Z 3=A
```

### Komut 13 · HOME

Kart, home girişi tetiklenene kadar hareket eder. E = eksen, S = slave bayrağı (0 veya 3).

![r2_13](svg/tr/r2_13.svg)

Gönderme:

```pascal
var p: array[0..8] of Byte; s: Word;
...
FillChar(p, SizeOf(p), 0);
p[0] := 2;  p[1] := 13;
s := NextSeq;  p[3] := Byte(s and $FF);  p[4] := Byte(s shr 8);
p[5] := Axis;                   // E
p[6] := Slave;                  // S: 0 veya 3
Send(p);
```

### Komut 12 · PROBE

Probe hareketi başlar; kart probe girişinde durur.

![r2_12](svg/tr/r2_12.svg)

Gönderme:

```pascal
Cmd2(12, 0, NextSeq);
```

### Komut 14 · SPINDLE

P = 16 bit değer (varsayılan 5 → 5, 0). Son iki bayt sabittir.

![r2_14](svg/tr/r2_14.svg)

Gönderme:

```pascal
var p: array[0..8] of Byte; s: Word;
...
FillChar(p, SizeOf(p), 0);
p[0] := 2;  p[1] := 14;
s := NextSeq;  p[3] := Byte(s and $FF);  p[4] := Byte(s shr 8);
p[5] := 5;  p[6] := 0;         // P = 5
p[7] := 26; p[8] := 65;         // sabit
Send(p);
```

### Komut 1 · DISCONNECT

Bağlantı kesilirken gönderilir, ardından komut 14 gelir.

![r2_01](svg/tr/r2_01.svg)

Gönderme:

```pascal
Cmd2(1, 0, NextSeq);
```

### Komut 8 · G-CODE END (eski)

Eski bitiş komutu; yeni akış 10 … 6 kullanır.

![r2_08](svg/tr/r2_08.svg)

Gönderme:

```pascal
Cmd2(8, 0, NextSeq);
```

## 5. PC → Kart · Report 3 (27 bayt, hareket / koordinat / ayar)

Aynı yardımcılar (`Send`, `PutL`, `NextSeq`) kullanılır.

### Komut 9 · COORDINATES

Eksen konumlarını yazar. Her eksen işaretli 32 bit değerdir, önce düşük bayt (little-endian).

![r3_09](svg/tr/r3_09.svg)

Gönderme:

```pascal
var q: array[0..26] of Byte; s: Word;
...
FillChar(q, SizeOf(q), 0);
q[0] := 3;  q[1] := 9;
s := NextSeq;  q[3] := Byte(s and $FF);  q[4] := Byte(s shr 8);
PutL(q, 5, X);  PutL(q, 9, Y);  PutL(q, 13, Z);  PutL(q, 17, A);
q[21] := 15;
Send(q);
```

### Komut 4 · G-CODE MOTION SLICE

5 ms'lik dilim. Bu dilim için eksen başına adım sayısı (işaretli, ±500 sınırı). Trace no = Mach3 yörünge kayıt kimliği.

![r3_04](svg/tr/r3_04.svg)

Gönderme:

```pascal
FillChar(q, SizeOf(q), 0);
q[0] := 3;  q[1] := 4;
s := NextSeq;  q[3] := Byte(s and $FF);  q[4] := Byte(s shr 8);
PutL(q, 5, TraceNo);            // trace no (izleme no)
PutL(q, 9, X);  PutL(q, 13, Y);  PutL(q, 17, Z);  PutL(q, 21, A);   // bu dilimdeki adımlar
q[25] := OutBits;
Send(q);
```

### Komut 5 · JOG SLICE

Jog, homing ve probe dilimleri. Trace no her zaman 0'dır.

![r3_05](svg/tr/r3_05.svg)

Gönderme:

```pascal
FillChar(q, SizeOf(q), 0);
q[0] := 3;  q[1] := 5;
s := NextSeq;  q[3] := Byte(s and $FF);  q[4] := Byte(s shr 8);
PutL(q, 9, X);  PutL(q, 13, Y);  PutL(q, 17, Z);  PutL(q, 21, A);   // trace no = 0
q[25] := OutBits;
Send(q);
```

### Komut 15 · PIN SETUP

Mach3 Ports & Pins ayarlarından oluşturulur. Eksen başına 2 bayt (limit pinleri; active-low bitler + home pini). Bayt 16 ve 17 sabittir.

![r3_15](svg/tr/r3_15.svg)

Gönderme:

```pascal
FillChar(q, SizeOf(q), 0);
q[0] := 3;  q[1] := 15;
s := NextSeq;  q[3] := Byte(s and $FF);  q[4] := Byte(s shr 8);
// q[5..13]: Mach3 pin ayarlarından doldurulur
q[14] := 32;  q[16] := 99;  q[17] := 5;
Send(q);
```

## 6. Örnek: koordinat paketi (X = 1000, Y = −1000, Z = 0, A = 0, sıra = 2)

1000 = 0x000003E8 → 232, 3, 0, 0 · −1000 = 0xFFFFFC18 → 24, 252, 255, 255

![example](svg/tr/example.svg)

## 7. Sabitler

| Alan                             | Değer                            | Anlamı                                                                              |
| -------------------------------- | -------------------------------- | ----------------------------------------------------------------------------------- |
| Report 2 komutları               | 1, 2, 3, 6, 7, 8, 10, 12, 13, 14 | Disconnect, Connect B, Idle, Done, Connect A, G-code sonu, Run, Probe, Home, Spindle |
| Report 3 komutları               | 4, 5, 9, 15                      | G-code dilimi, Jog dilimi, Koordinat, Pin ayarı                                     |
| Lamba (Report 1, bayt 1)         | 0 / 1 / 6 / 255                  | Reset (1 Hz yanıp söner) / Hazır (sabit) / Hareket (4 Hz) / Bilinmiyor                      |
| Bayrak (Report 1, bayt 2)        | 16 / 32                          | 0x10 Acil durdurma / 0x20 limit                                                            |
| Çıkış bitleri K (Report 2)       | 0–15                             | Düşük 4 bit; Report 1 bayt 41 ile aynı biçim                                         |
| Çıkış durumu (Report 1, bayt 41) | 0–15                             | 4 bit, çıkış başına bir bit (0 = 0000 … 15 = 1111)                                   |
| Giriş durumu (Report 1, bayt 42) | 0–15                             | 4 bit, giriş başına bir bit (0 = 0000 … 15 = 1111)                                    |
| Dilim                            | 5 ms                             | Eksen başına en fazla ±500 adım (100 kHz × 5 ms)                                    |

## 8. Paket akışları

R2 = Report 2, R3 = Report 3; sayı komuttur.

- **Bağlanma (Mach3 Reset'ten çıkış)**: `R2:7 → R2:2 → R3:9 → R3:15 → R2:3`
- **Bağlantıyı kesme**: `R2:1 → R2:14`
- **Idle (her 20 ms)**: `R2:3`
- **G-code hareketi**: `R2:10 → R3:4 ×N (5 ms) → R2:6 (≤10×, 100 ms) → R2:3`
- **Jog**: `R2:10 → R3:5 ×N → R2:6 → R2:3`
- **Homing**: `R3:15 (home pinini paylaşan limitler kaldırıldı) → R2:13 → R3:5 ×N → R3:9 → R2:10 (geri çekme) → R3:5 ×N → R2:13 (yavaş) → R3:5 ×N → R2:10 → R3:5 ×N → R3:9 → R3:15`
- **Probe (G31)**: `R2:12 → R3:5 ×N → [Report 1: P konumları] → R2:6 → R2:3`

## 9. Doğrulanmamış alanlar

Report 1'de `?` ile işaretli baytların (indeks 5–8, 43, 46–48) anlamı bilinmiyor. Çıkış ve giriş bitlerinin (bit0…bit3) fiziksel pin numaralarıyla eşleşmesi kart üzerinde doğrulanmalıdır. Report 3 komut 15'te G, Misc ve Flags baytlarının bit düzeyindeki anlamı Mach3 pin ayarlarından türetilmiştir ve bağımsız olarak doğrulanmamıştır.

## 10. Sorumluluk reddi ve lisans

Bilgiler doğruluk garantisi olmaksızın, olduğu gibi sunulmuştur. Hatalı paketler CNC makinesinde fiziksel hasara yol açabilir; kullanım tamamen kendi sorumluluğunuzdadır. Ürün ve şirket adları ilgili sahiplerine aittir ve yalnızca birlikte çalışabilirliği belirtmek için anılmıştır.

**Lisans.** © 2026 Fikret Palas. Bu belge (metin, tablolar ve diyagramlar) [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.tr) ile yayımlanmıştır: yazara atıf yapmanız ve değişiklikleri belirtmeniz koşuluyla ticari kullanım dahil paylaşabilir ve uyarlayabilirsiniz. Bu belgedeki Pascal kod örnekleri ayrıca [MIT Lisansı](https://opensource.org/license/mit) ile de kullanılabilir.
