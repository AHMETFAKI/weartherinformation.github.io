# Wearther gizlilik politikası

28 Kasım 2026

Wearther seçtiğiniz şehirdeki hava durumuna, gardırobunuza ve ısı tercihinize göre kıyafet önerir. [Hesap silme talebi](#hesap-silme) uygulamayı kaldırdıktan sonra da kullanılabilir.

## Hesap silme

Wearther hesabınızı ve ona bağlı verileri silmek için uygulamada **Ayarlar → Hesabı sil** yolunu kullanın. Uygulamaya erişemiyorsanız, hesabınıza bağlı e-posta adresinden **[Wearther hesabımın silinmesini istiyorum](mailto:ahmet866rdf@gmail.com?subject=Wearther%20hesap%20silme%20talebi)** bağlantısıyla talep gönderin. E-posta uygulaması açılmıyorsa aynı talebi ahmet866rdf@gmail.com adresine yazabilirsiniz. Parolanızı veya doğrulama kodunuzu göndermeyin.

Hesabın size ait olduğu doğrulandıktan sonra oturum açma kaydınız, gardırobunuz, kombin geçmişiniz, profil ayarlarınız, öğrenilen tercihleriniz ve hesabınıza bağlı geri bildirim kayıtlarınız silinir. Cihazdaki yerel verileri Android ayarlarından uygulama depolamasını temizleyerek kaldırabilirsiniz. Kurulumla ilişkili çökme raporlarının saklanma süresi aşağıda açıklanmıştır.

## İşlenen veriler

| Veri | Kullanım |
|---|---|
| E-posta, kullanıcı kimliği ve varsa profil adı | Firebase Authentication ve isteğe bağlı Google ile giriş üzerinden kimlik doğrulama |
| Kıyafet özellikleri, yıkama durumu, giyim geçmişi ve tercih sinyalleri | Gardırop takibi ve kişisel öneriler |
| Seçilen şehir, enlem ve boylam | Hava tahmini almak ve sonraki açılışta aynı konumu kullanmak |
| Dil, görünüm ve sıcaklık tercihleri | Kullanıcının seçimlerini saklamak |
| İsteğe bağlı geri bildirim, puanlama ve ilgili uygulama bağlamı | Sorunları incelemek ve önerileri iyileştirmek |
| Çökme izleri, uygulama sürümü, cihazla ilgili teknik bilgiler ve kurulum kimlikleri | Firebase Crashlytics ile çökme nedenlerini incelemek |

Şehri elle seçebilirsiniz. Konum izni verirseniz Wearther cihazın sağladığı koordinatları kullanır. Seçilen konum profil ayarlarına kaydedilir ve tahmin isteğinde Open-Meteo’ya iletilir. Şehir aramasında arama metni ve seçilen dil de bu hizmete gönderilir.

## Saklama ve hizmet sağlayıcılar

Oturum açtığınızda Cloud Firestore gardırop, kombin geçmişi, ayarlar, tercih ve geri bildirim kayıtlarını hesabınız altında saklar. Son tahmin cihazda önbelleğe alınır. Çevrimdışı geri bildirim bağlantı kurulana kadar cihazda sıraya alınabilir. Demo modunda gardırop ve profil verileri cihazda tutulur.

Firebase App Check uygulamadan gelen isteklerin doğrulanmasında kullanılır. Firebase Crashlytics, çökme izlerinin ve ilişkili kurulum kimliklerinin silinme sürecini 90 gün sonra başlatır. [Firebase veri işleme ve saklama bilgileri](https://firebase.google.com/support/privacy)

## Kullanım koşulları
{: #kullanim-kosullari}

Wearther kombin önerilerini gardırobunuza eklediğiniz bilgiler ve Open-Meteo hava tahminleriyle oluşturur. Tahminler güncellenebilir. Özellikle çevrimdışıyken hava bilgisinin tarihini kontrol edin. [Hava verisi sağlayıcısı](https://open-meteo.com/)

## İletişim

Wearther ile ilgili gizlilik soruları için [geliştiriciye e-posta gönderin](mailto:ahmet866rdf@gmail.com).