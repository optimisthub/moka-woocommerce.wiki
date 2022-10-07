## Moka Pos WooCommerce Eklentisinde, Abonelik Özelliğini Aktif Etmek 

Siteniz üzerinden Abonelikli satış yapabilmeniz için sırası ile ;
* Eklentinizi aktif ettikten sonra, **WooCommerce, > Ayarlar > Ödemeler > Moka by Isbank** Seçeneklerine tıklayın. 
* Karşınıza çıkan ayarlar kısmından, resimdeki gibi Abonelikli satış özelliğini aktif ediniz.  

![image](https://user-images.githubusercontent.com/2514952/192623311-ec92d26e-fd9d-4d1b-8f35-7710c750c7ad.png)

**Not** : Abonelikli satışların ödeme zamanları geldiğinde sisteminizin sorunsuz ödeme alabilmesi için; lütfen Moka müşteri temsilcinize, 3D olmadan ödeme alınabilme servisinin sizin için tanımlanmasını talep ediniz. 

**Önemli** : Aboneliklerin ödeme zamanı geldiğinde sistem tarafından otomatik çekilebilmesi için, `WP_CRON` yapısının kapatılmaması gerekmektedir. Eğer Cache eklentileriniz bunu kapatmış ise, `WP_CRON` yerine bu durumu manuel olarak aktifleştirmeniz gerekir. İlgili hosting firmanızdan bu durumla alakalı bilgi talep edebilirsiniz.

### WP_CRON Aktifleştirme 

`* * * * * wget https://siteadresiniz.com/wp-cron.php`

şeklindeki yönergeyi, hosting kontrol panelinizden Zamanlanmış eylemler menüsünden kendiniz iş olarak tanımlayabilirsiniz.


## Yeni Ürün Ekleme

Abonelikli ürünler normal ürünlerden farklıdırlar. Dolayısı ile ürün eklerken ürün tipini değiştirmeniz gerekmektedir.

Görseldeki gibi, öncelikle **Ürünler > Yeni Ekle** menüsüne gidildikten sonra, ürün tipinizi **Abonelikler** olarak seçmelisiniz. 

![image](https://user-images.githubusercontent.com/2514952/192623395-91b055ee-1d67-461b-887c-2797d02ca60d.png)

Abonelikli ürün tipini seçtikten sonra, ürününüzle alakalı yinelenme periyodunuzu ve ürün satış fiyatınızı açılan **Abonelik Özellikleri** alanından düzenleyiniz ve ürünü kaydediniz / yayınlayınız. 

![image](https://user-images.githubusercontent.com/2514952/192624571-ae3f8a69-6360-4b92-82fa-ba1f1e098bf5.png)

Abonelik özelliği olan ürünleriniz, Sepete Ekleme, Listeleme, Ödeme Sayfası gibi alanlarda, kendi karakterize özelliği ile farklı olarak görüntülenecektir. 

![image](https://user-images.githubusercontent.com/2514952/192625018-74a55e46-16bc-4a7a-a7ff-74c265fead0f.png)

## Aktif Aboneliklerin Kullanıcı Tarafından İptal Edilmesi Listelenmesi 

Kullanıcınız, satın aldığı abonelikleri Hesabım > Abonelikler menüsünden düzenleyebilir ve görebilir.

![image](https://user-images.githubusercontent.com/2514952/192625169-903d6b4a-8310-41b6-a455-6e9e78321bc8.png)

## Aboneliklerin Admin Panel'de düzenlenmesi 

Yöneticiler, kullanıcıların satın aldığı abonelikleri Abonelikler menüsünden düzenleyebilir ve görebilir.

![image](https://user-images.githubusercontent.com/2514952/192626248-3d19a392-d643-470a-8813-65587e55919b.png)


 
