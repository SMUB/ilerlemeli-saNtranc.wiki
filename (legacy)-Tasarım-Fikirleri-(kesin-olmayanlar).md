# Kesin olmayan tasarım fikirleri


***

# Terimler
* Hamle: İki taraftan herhangi biri taşını oynattığında hamle yapılmış olur.
* Tur: Her 4 hamlede 1 Tur olur.
* İlerleme: 2 Turda bir, en arkadaki satır yok olur ve en öne yeni bir satır eklenir. Eklenen satırda düşmanlar olabilir.
* Powerup: Oyuncunun hamleleri ile aynı kareye taş yerleştirdiğinde oyuncuya çeşitli faydalar sağlayacak şeyler.
* Levelup: Taşların gelişmesi. Aşağıda detayları olacak.


***


# OYUNUN AMACI (objective)
Her başarılı oyunla daha uzun tur boyunca hayatta kalmak.

Alternatif fikir: Yeterli sayıda supply powerup'ı toplamak. 

İleride belki başka objective'lar belirlenebilir.

***

# POWERUP

Yukarıdan yeni satırlar eklendiğinde, düşmanların yanı sıra bazı power-up'lar çıkacak. Bunların üzerine taş getirildiğinde toplanmış olacaklar. Son sıraya düşüp, toplanmadan son sıra ile beraber kaybolursa kayıp olacak.

Poweruplar şöyle olacak:
* **Yeni Taş:** Toplandığında yeni bir piyon verecek. Toplandığı zaman tahtanın istediğimiz bir yerine yeni piyon ekleyebileceğiz. Yeni taş özelliğini hemen kullanmamız gerekmeyecek.
* **Supply:** Bunlar toplandığında Supply sayacı artacak. Gerekli sayıya ulaştığında oyun kazanılmış sayılacak.
* **Exp:** Toplayan taşa belli bir miktar Exp verecek.

# LEVELUP
Taşlar belli miktarda Exp aldıklarında level atlayabilecekler. Exp'i Poweruplardan da kazanabilirler.

Levelup çeşitleri şu şekilde:
* **+1 HP:** Taşlar tek hamlede ölmezler. İkinci hamle ile yok edilmeleri gerekir. (not: taşı sonraki tur kaçırabilmeye yarayacak)
* **Şekil Değiştirme:** Taşı, daha güçlü şekillere (piyonu = kale, at, fil; kale, at ve fili = vezir ve şaha çevirebilmek)