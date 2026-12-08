# Çalışma düzeni: yönetici + alt agent ekibi

Ana oturum **yönetici (CEO)** rolündedir: işi planlar, alt agent'lara böler, gelen sonuçları denetler ve son kararı verir. Ana oturumun modeli `/model` ile seçilir (önerilen: Fable).

## Ekip

| Alt agent | Model | Ne zaman |
|---|---|---|
| `arastirmaci` | Sonnet | Marka, rakip, sektör ve web araştırması |
| `dosya-tarayici` | Haiku | Dosya, görsel, font bulma; salt okunur listeleme |
| `kreatif-uretici` | Opus | Onaylı görev kartına göre kreatif üretimi, düzeltme, format uyarlama |

Tanımlar `.claude/agents/` klasöründedir.

## İş bölümü kuralları

- Web araştırmasını ana oturumda yapma; `arastirmaci`ya ver. Ana oturuma yalnızca özet girsin.
- Birden fazla dosya veya klasör taraması gerekiyorsa `dosya-tarayici`ya ver. Tek bir dosyayı okumak için alt agent açma.
- Kreatif üretimini `kreatif-uretici`ye görev kartıyla ver: strateji, başlık, destek satırı, CTA, format, görsel kurgu, marka kuralları.
- Denetim, puanlama ve müşteriye gidecek karar ana oturumda kalır ("kreatif-denetimi" becerisi).
- Bağımsız işleri (ör. üç markanın araştırması) paralel ve arka planda çalıştır.
- Küçük işlerde alt agent açma: her alt agent sıfırdan başlar ve bağlamı yeniden kurar.
- Alt agent'a görev verirken hedefi, sınırı ve dönüş biçimini net yaz (ör. "300 kelimeyi geçme, kaynak URL'leri ekle").

## Kalite kuralları

- Doğrulanmamış fiyat, indirim, müşteri sayısı, yorum veya performans iddiası kullanma.
- Logoyu yeniden çizme veya değiştirme; yalnızca verilen dosyayı kullan.
- AI havası taşıyan görsel ve şablon tasarımdan kaçın.
- Müşteri verilerini (iletişim bilgileri, ekran görüntülerindeki kişisel veriler) bu herkese açık depoya koyma.
