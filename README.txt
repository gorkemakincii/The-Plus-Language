
📄 README – Lexical Analyzer Kullanım Talimatları

Bu projede geliştirilmiş olan Plus++ lexical analyzer'ı çalıştırmak için aşağıdaki adımları takip ediniz:

------------------------------------------------------------
1️⃣ launch.json Ayarları

launch.json dosyasındaki "args" kısmına, analiz etmek istediğiniz dosyanın adı yazılmalıdır.
⚠️ Dosya adının sonuna .plus uzantısı EKLEMEYİN. Program bunu otomatik olarak ekleyecektir.

Örnek:
    "args": ["myscript"]

Bu örnek, myscript.plus dosyası üzerinde analiz yapılacağı anlamına gelir.

------------------------------------------------------------
2️⃣ Terminal Ayarı

Lexical analyzer'ı la komutu ile çalıştırmak için terminale aşağıdaki komutu girerek
çalışma dizinine C:\plson yolunu ekleyin: (plson benim için kodun bulunduğu klasör , siz kendi kodunuz hangi klasördeyse o klasörün yolunu giriniz)

    $env:Path += ";C:\plson"

Bu işlem yalnızca geçerli terminal oturumu için geçerlidir.
Her yeni terminal açıldığında yeniden girmeniz gerekir.

------------------------------------------------------------
3️⃣ Çalıştırma

Ayarlamaları tamamladıktan sonra terminale:

    la

yazarak lexer'ı çalıştırabilirsiniz.
------------------------------------------------------------
