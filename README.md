# BIL207 - Proje 3: Kargo Paketinde İşlem Etiketi

**Üniversite:** İstanbul Kent Üniversitesi  
**Ders:** BIL207 - Sayısal Mantık Tasarımı  
**Akademik Yıl:** 2025-2026  

## Grup Üyeleri
- Omar Alrweshdi (Öğrenci No: 2507020026)
- Nagham Ajami Zayed
- Haifa Faour

## 1. Problem Analizi ve Değişken Tanımları
Bu projede, bir dağıtım merkezindeki kargo paketlerinin özelliklerine göre **elleçleme ekibi çağırma ($Y_1$)** ve **ek ambalaj isteme ($Y_2$)** çıkışlarını üreten 4 girişli, 2 çıkışlı kombinasyonel mantık devresi tasarlanmıştır.

| Sembol | Tür | Açıklama |
| :--- | :--- | :--- |
| **A** | Giriş | Paket ağır ise `1`, değilse `0` |
| **B** | Giriş | Paket hacimli ise `1`, değilse `0` |
| **C** | Giriş | İçerik kırılabilir ise `1`, değilse `0` |
| **D** | Giriş | Koruyucu kasa varsa `1`, yoksa `0` (`D'` koruyucu kasa olmadığını gösterir) |
| **Y1** | Çıkış | Elleçleme ekibi çağır (`1`: Çağır, `0`: Çağırma) |
| **Y2** | Çıkış | Ek ambalaj iste (`1`: İste, `0`: İsteme) |

## 2. Doğruluk Tablosu (16 Satır)

| A | B | C | D | Y1 | Y2 |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 1 | 0 | 0 |
| 0 | 0 | 1 | 0 | 1 | 1 |
| 0 | 0 | 1 | 1 | 0 | 0 |
| 0 | 1 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 0 | 1 | 1 |
| 0 | 1 | 1 | 1 | 0 | 0 |
| 1 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 | 1 |
| 1 | 0 | 1 | 1 | 1 | 0 |
| 1 | 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 0 | 1 | 1 | 0 |
| 1 | 1 | 1 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 1 | 0 |

## 3. Boolean Denklemleri ve Karnaugh Haritası (K-Map) Sadeleştirme

### Y1 Çıkışı
- Mintermler: $\sum m(2, 6, 9, 10, 11, 12, 13, 14, 15)$
- Sadeleştirilmiş denklem:
  $$Y_1 = AB + AD + C\overline{D}$$

### Y2 Çıkışı
- Mintermler: $\sum m(2, 6, 10, 12, 14)$
- Sadeleştirilmiş denklem:
  $$Y_2 = C\overline{D} + AB\overline{D} = \overline{D}(C + AB)$$

## 4. CircuitVerse Devresi ve Görseller
- **CircuitVerse Bağlantısı:** https://circuitverse.org/users/501621/projects/bil207_proje3_kargo_etiketi-c61d71f0-5748-47b8-98f5-68952e979dea
- **Devre Görseli:**

![Devre Şeması](devre_semasi.png)
