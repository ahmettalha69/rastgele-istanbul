# Rastgele İstanbul

İstanbul'da olta atanların sabah bülteni: **bugün balık tutulur mu?**

Sayfa: https://ahmettalha69.github.io/rastgele-istanbul/

Sayfayı açınca tek bir cevap görürsünüz: **"Rastgele!"**, **"Rüzgârı arkana al."** ya da **"Bugün evde otur."** Altında rüzgâr, dalga, deniz suyu sıcaklığı ve günün en uygun iki saati yazar.

## Sayfada neler var

- **Rüzgâr:** Balıkçıların bildiği adlarla (Yıldız, Poyraz, Gündoğusu, Keşişleme, Kıble, Lodos, Günbatısı, Karayel) pusula ve 24 saatlik rüzgâr.
- **Bu hafta:** Yedi günün her biri için balık havası mı, değil mi.
- **Meralar:** Galata Köprüsü, Sarayburnu, Arnavutköy, Rumeli Kavağı, Moda Burnu, Caddebostan ve Florya. Rüzgâr kıyının yüzüne mi vuruyor, sırtından mı geliyor?
- **Deniz ve gök:** Gün doğumu ve batımı, dalga, su sıcaklığı, ay evresi, basınç.
- **Ne geçiyor?** 14 balık için bol olduğu aylar, takım ve yem, yasal en küçük boy ve yasak dönem.
- **Kısa rehber:** Çapari, zoka, dip oltası, şamandıralı olta ve canlı yem.
- **Halk takvimi:** Denizcilerin eski fırtına takvimi ve tahminin o güne ne dediği.

## Veriler nereden geliyor

| Bilgi | Kaynak |
|---|---|
| Rüzgâr, hamle, sıcaklık, basınç, gün doğumu ve batımı | [Open-Meteo](https://open-meteo.com/) hava tahmini (CC BY 4.0) |
| Dalga ve deniz suyu sıcaklığı | [Open-Meteo](https://open-meteo.com/) deniz tahmini (CC BY 4.0) |
| En küçük boy, miktar, yasak dönemler | [6/2 Numaralı Amatör Amaçlı Su Ürünleri Avcılığı Tebliği](https://www.resmigazete.gov.tr/eskiler/2024/08/20240811-4.htm) (Resmî Gazete, 11.08.2024) ve [16.09.2026 değişikliği](https://www.resmigazete.gov.tr/eskiler/2026/09/20260916-5.pdf) |
| Fırtına takvimi | Denizcilerin geleneksel halk takvimi |
| Bol aylar, takım ve yem | Genel balıkçı bilgisi (resmi değildir) |

Hava verisi sayfayı açanın tarayıcısında doğrudan Open-Meteo'dan çekilir; sunucu, anahtar ya da üyelik gerekmez. Sayfa açık kaldıkça 30 dakikada bir yenilenir.

**Uyarı:** Hava ve deniz bilgileri ölçüm değil, model tahminidir. Kıyıya yakın yerlerde ve Boğaz gibi dar sularda yanılabilir. Tekneyle denize açılacaksanız Meteoroloji'nin deniz uyarılarına mutlaka bakın.

## Katkı

- **Mera eklemek:** `docs/index.html` içindeki `MERALAR` listesine bir satır. `bakis`, kıyının denize baktığı yön (derece). Kapalı sular (Haliç gibi) için `null`.
- **Balık, takım, yem:** `docs/data/baliklar.json`. Boy ve yasaklar sadece Resmî Gazete'ye göre değiştirilir.
- **Halk takvimi:** `docs/data/halk-takvimi.json`.

Yanlış ya da eksik gördüğünüz bir şey varsa issue açın.

## Yerelde çalıştırma

```bash
cd docs
python3 -m http.server 8000
# http://localhost:8000
```

## Lisans

Kod: MIT. Yazı tipi (Bricolage Grotesque): SIL Open Font License, `docs/fonts/OFL.txt`. Hava verisi: Open-Meteo, CC BY 4.0.
