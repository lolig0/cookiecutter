apply_overwrites_to_context() (generate.py:59-123) bazı sınır girdilerinde test edilmemiş veya
tutarsız davranıyor: (a) bool değişkene sayı (0) verilince değer bool'a dönüşmüyor; (b) çoklu
seçimde boş liste [] kabul ediliyor; (c) seçenekleri liste olan değişkende çoklu seçim denemesi
ham TypeError veriyor; (d) sözlük değişkenine metin verilince sözlük sessizce metinle değişiyor.

Beklenen sonuç
Her durum için parametreli pytest testi vardır; davranış testle belgelenir. (c) için ham
TypeError yerine ValueError tercih edilir (maintainer görüşüne göre).

Kabul kriterleri


(a)-(d) için ayrı parametreli testler

Beklenen sonuç/hata türü her testte açıkça yazılı

(c) için karar verilmiş ve testlenmiş

Mevcut apply_overwrites testleri ve tam paket geçer
