## Gelecek Sürüm Planları

*
## v0.4 - 27 Haziran 2018

* Seriport haberleşmesi eklendi. Seriport üzerinden gönderilen 8 baytlık veri (4 bayt enlem ve 4 bayt boylam) programda işlenebiliyor.

## v0.3.8 - 11 Haziran 2018

* Hedef çerçeve .NET Framework 4.7.2 olarak güncellendi.
* GMap.NET kütüphaneleri 1.8.5 sürümüne güncellendi.
* İşaretçi tooltip'leri düzenlendi.
* İşaret sınıfının Enlem ve Boylam özellikleri set edilebilir.
* DataGridView'e yeni bir buton sütunu eklendi. Bu sütun vasıtasıyla listelenen işaretler silinebilir.
* DataGridView'de satır başlığına tıklandığında haritada tıklanılmış işaret merkezlenir.
* DataGridView üzerinden yeni bir İşaret eklenebilir.

## v0.3.5.1 - 28 Nisan 2018

* İşaretler çift sağ tıkla hızlıca silinebilir.

## v0.3.5 - 21 Nisan 2018

* İşaretlerin gösterildiği ListBox kaldırılıp yerine DataGridView eklendi.
* Yeni İşaret.cs sınıfı açıldı. İşaretlerle ilgili tüm işlemler bu sınıf üzerinden yürütüleceğinden daha önce yazılmış kodlar bu sınıfa göre tekrar düzenlendi.

## v0.2.7 - 16 Nisan 2018

* contextMenuStrip_işaret için başlık ve ilgili işareti silmek üzere sil Button eklendi.

## v0.2.2 - 14 Nisan 2018

* Form1'e üstteki imleç konumunu ve alttaki en son yapılan işlemi göstermek üzere 2 adet StatusStrip eklendi.
* gMapControl1'e kendisinde ve işaretinde geçerli olmak üzere 2 adet ContextMenuStrip eklendi.
* contextMenuStrip_harita için başlık ve işaret eklemek amacıyla hızlı işaret ekle Button eklendi. Bu buton isim ve simge belirlemeden hızlı şekilde işaret ekler. İsim ve simge girmek için buton alt denetimine işaret ekle Button ve simge seçmek için ComboBox eklendi. Button tıklanıldığında Input formu açılacaktır.

## v0.1.0 - 26 Mart 2018

* Aşağıda adı geçen nesneler ve bu nesnelerin üst denetimi olan GroupBox'lar eklendi.
   * gMapControl1
   * Koordinatlar için 3 adet TextBox ve Button.
   * Harita ayarları için 2 ComboBox.
   * İşaretlerin gösterildiği ListBox.