Açıklama
overwrite_if_exists=True hedef klasördeki dosyaları şablondaki içerikle ezer ama ilgisiz mevcut
dosyaları silmez; False iken OutputDirExistsException fırlar ve klasöre dokunulmaz
(generate.py:263-293). Bu davranış belgelenmemiş; 'ilgisiz dosya korunur' ve 'False iken
dokunulmaz' iddiaları testlenmiyor.

Beklenen sonuç
Davranış testlerle güvence altına alınır ve docstring/belgede açıkça yazılır.

Kabul kriterleri


True iken ilgisiz mevcut dosyanın korunduğunu doğrulayan test

False iken OutputDirExistsException ve mevcut içeriğin değişmediğini doğrulayan test

CLI: bayraksız -> çıkış kodu 1 ve 'already exists'; --overwrite-if-exists -> çıkış kodu 0

Davranış docstring/docs içinde yazılı

Mevcut testler ve tam paket geçer
