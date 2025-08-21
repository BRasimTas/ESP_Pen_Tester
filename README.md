# ESP_Pen_Tester
-- ESP32 ile bazı kablosuz iletişim protokollerindeki açıkları tespit eden bir cihaz. 

![bitmis](resimler/proje.png)


-- DİKKAT, Bu cihazın halka açık alanlarda kullanımı yasal değil. bunu sadece ev ve işyeri ortamlarımda kendi ağ güvenliğimi test etme ve kendi güvenlik açıklarımı kapatma amacıyla yapıyorum. projeyi benimle benzer amaçla kullanacak ve geliştirebilecek kişiler için GitHub'a yüklüyorum. yaptığınız cihazlar ve cihazlarla ne yaptığınızın sorumluluğu yalnızca size aittir. 

-- Bu cihazı yapmama ilham olan GitHub kulanıcısı risinek (https://github.com/risinek). onun kodu çok daha güçlü ve özellikleri çok daha fazla.

-- Bu cihazı yaparken ağ çerçeveleri konusunda çok bilgim yoktu o yüzden Deauthentication ve Fake Beacon çerçevelerini github kullancısı mjlee111'nin (https://github.com/mjlee111) yaptığğı benzer bir projedeki çerçevelerden sadece değişkenleri kendi projeme uyarlayıp aynı formatta aldım.

ben daha basit fakat tek başına kullanılabilien bir cihaz yapıyorum. bataryası, ekranı ve butonları olacak. ayrıca ESP-IDF ile cihaza yükleme yapmak yerine Arduino IDE ile bunu yapmak istiyorum çünkü python bilgime kıyasla c/c++ bilgim daha yüksek.

-- Cihazın donanımsal kısmını yaparken gerekenler kişiden kişiye değişir ama ana hatlarıyla lazım olan şeyler:
    - bir tür esp32     (esp32 dev module harici antenli)
    - bir ekran modülü  (64x128 sarı mavi oled ekran)
    - 4 adet buton
    - kablo (jumper veya normal kablo)
    - lehim teli ve havya (opsiyonel)
    - küçük breadboard    (opsiyonel)

![Kablolama](resimler/PEN_TEST_KABLOLAMA.png)



-- bu kod esp32 dev module ile ARDUINO IDE board manager kısmında esp 3.2.1 versiyonunda çalışıyor. üst veya alt sürümlerle ilgili çalışma garantisi veremem. ayrıca kodun hatasız çalışması için (özellikle Deauthentication çerçevelerinin hatasız iletilmesi için)  bir metin belgesinde kğçğk değişiklik yapmanız gerekiyor.

-- aradığımız dosyanın: "C:\Users\Baris\AppData\Local\Arduino15\packages\esp32\hardware\esp32\3.2.1\Platform.txt" konumunda olması gerekiyor. ben hazır haliyle bir platform.txt dosyasını buraya koyarım. siz bilgisayarınızda bu dizine gidip oraya yapıştırabilirsiniz.


-- platform.txt dosyasını kendisi düzenlemek isteyenler için yapmanız gerekenler.

-- platform.txt dosyası içerisinde ::         ## Combine gc-sections, archives, and objects
recipe.c.combine.pattern="{compiler.path}{compiler.c.elf.cmd}" {compiler.c.elf.flags} {compiler.c.elf.extra_flags} -Wl,--start-group {object_files} "{archive_file_path}" {build.extra_libs} {build.zigbee_libs} {compiler.c.elf.libs} {compiler.libraries.ldflags} -Wl,--end-group -Wl,-EL -o "{build.path}/{build.project_name}.elf"    :: şeklinde bir satır bulmanız gerekiyor.

bulduktan sonra {compiler.c.elf.extra_flags} ile "-Wl" arasına    -Wl,-zmuldefs    olduğu gibi yapıştırın. bu size ESP-IDF kütüphaneleri içerisinde bulunan ve ESp'nin çekirdeğindeki fonksiyonları ARDUINO IDE içerisinde tekrar tanımlayabilmenizi sağlıyor. (-z multiple definitions). normalde Deauth çerçevesine izin vermeyen Arduıno IDE bu satırı değiştirip kendi kaynak kodunuzun içerisinde izin vermeyen fonksiyonları geriye 0 döndğrecek şekilde (kodun içerisinde belirtmişim.) tanımlarsanız sistemde bir açık yaratmış oluyorsunuz.

Kablolamada, Kodlamada veya herhangi başka bir konuda sorun yaşarsanız. veya kodu geliştirip üstüne ekleme yapmak isterseniz buradan ulaşabilirsiniz. projeyle ilgili bir sonraki adımım Evil Twin Attack olacak, daha sonra cihaz belleğinde yer kalırsa monitor modda paket yakalamayı deneyebilirim.






