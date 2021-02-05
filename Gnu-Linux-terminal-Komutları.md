### **wget -nd -H -p -A jpg,jpeg,png,gif -e robots=off resim indirilicek adres**
### **//toplu**

### **#- pwd bulunduğun dizini gösterme //klasör**
### **/home/kullanıcı/burdayım**
### **-----------------------------------**
### **#- ls - klasör içini gösterme**
### **pc@kullanıcı:~$ ls**
###     **resim.jpg**
###     **metin**
###     **metin2**
###     **java-dosyası.jar**
###     **dersler.mp4**
### **bu şekilde bulunduğunuz klasördeki dosyaları gösterir **
### **#not clear ile terminali temizlersin**

### **#- parametre -l #liste olarak gösterme **
### **#linux mint de bu şekilde**
### **beyazlar metin belgesi**
### **maviler klasör**
### **yeşiller program ve jpg dosyası**
### **mor renkli olanlar png ve mp4 dosyası**
### **kırmızı ise sıkıştırılmış dosyalar**
### **xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx**
### **ls -a gizli dosyaları da göstermek içindir**
### **. ile başlayan dosyalar gizli dosyadır örnek .themes .icons dosyaları**
### **ls -r tersden listelemesi**
### **ls -t zamana göre listeleme**
### **xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx**
### **#- cd ile klasörler arasında gezinmeyi sağlar**
### **örnek - **
### **1: pwd**
### **/home/kullanıcı/burdayım**
### **2: ls**
###     **dosya1**
###     **dosya2**
###     **dosya3**
### **3:cd dosya3**
### **4:pwd**
### **/home/kullanıcı/burdayım/dosya3**
### **bu şekilde**
### **yada cd home/kullanıcı/Belgelerim/Videolar #böyle de oluyor**
### **veya cd .. iki nokta koyarak bir üst dizine geçebiliyorsun**
### **/home/kullanıcı/dosya**
### **cd ..**
### **/home/kullanıcı/**
### **böylelikle bir üst dizine geçdik**

### **xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx**

### **#- mkdir klasör oluşturmak için **
### **#mkdir klasor**
### **#veya: klasor/klasor/klasor bu şekilde klasör içinde klasör oluşturabilirsiniz**
### **yada birden fazla dosya oluşturmak için**
### **mkdir "klasör1" "klasör2" "klasör3"**

### **#- rm klasör ve dosya silmek için eğer klasör boş değilse kalıcı silmek için**
### **rm -r klasör **

### **#- cp dosya kopyalamak için**
### **örnek: cp dosya1 /home/kullanıcı/Belgelerim**
### **bulunduğun klasör içindeki dosya metin dosyasını belgelerime kopyalamış olduk kısaca ctrl+c ve ctrl+v yapmış olduk**
### **yada cp dosya .. ile buldunğun /home/kullanıcı/Videolar buradan**
###                                **/home/kullanıcı/ buraya gönderdik kopyasını**
### **#-mv basit olarak cp nin sadece dosya gönderme şekli kopyalamadan gönderiyorsun sadece - **
### **mv dosya dosya1 yazarsam ismi değişir**

### **#-find dosyanın yerini bulmak için **
### **find /home/kullanıcı/Documents/ -name dosya #burada nerde aramak istiyorsan**
### **find -name dosya #burada bütün sistem de aramak için**

### **man ls // ls --help ile komut hakkında yardım alabilirsiniz**

### **xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx**

### **#- touch boş dosya oluşturma**
### **touch "dosya adı" #bitti**

### **#- cat dosya**
### **dosya içindekiler #böylece metin dosyasına terminalden bakabilirsin**
### **cat > "metin dosyası"**
### **buraya istediğini yazabilirsin**
### **ctrl+d basınca bitiyor **
### **cat dosya #yazınca yazdıkların ekranda gözüküyor**

### **xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx**

### **#-  less dizini metin dosyası gibi göstermek içindir**
### **#örnek: ls -t | less**

### **linux notatları**
### **dosya dos**
### **Documents**
### **python notları**
### **test.py**
### **Downloads**
### **Desktop**
### **ders notları**
### **snap**
### **Videos**
### **VirtualBox VMs**
### **Pictures**
### **Music**
### **test**
### **test_proje**
### **Public**
### **Templates**
### **(END)**
### **bu şekilde bulunduğum klasör/dizin de olan klasör ve dosyaları sıralıyor çıkmak için q tuşuna basın tamamdır**

### **xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx**
### **date - tarihi gösterir**
### **cal  - takvimi gösterir**
### **cal 2020 yazarsanız o yılın takvimini gösterir**
### **exit - terminali kapat print('lol')**

### **sudo su - tamamen yetki almak için her seferin de sudo eklememek**
### **dd if=iso_dosyası.iso of=/dev/sda status=progress **
### **#son kısım işlemi görmek için**
### **#burada hangi cihaz adı ise**

### **sudo apt-get update listeyi güncellemek için**
### **sudo apt-get upgrade güncellenen listede yeni versiyon var ise yükseltme**

### **#sudo pacman -Syu / arch linux için güncelleme**

### **sudo apt-get dist-upgrade - sistemi yükseltme**

### **sudo apt-get install program_adı ile kurulum yapmak**
### **#yada adını tam bilmiyorsanız**
### **sudo apt-get install prog yazdıkdan sonra 2 kere tab tuşuna basarsanız liste olarak sunucak size **
### **örnek: sudo apt-get install prog**
###     **program_adı**
###     **programcı**
###     **programlar**
###     **program_var**
### **gibi bir liste**
### **# not güvenilir depodan program kurduğunuz için virüs mevzusu olmuyor**
### **sudo apt-get install program_adı -y yazarsan evet seçeneği vermiş olursun sormaz tekrar**

### **#- deb kurulumu yapmak tıklayıp .exe dosyası gibi kurulum yapabilirsiniz yada **
### **sudo dpkg -i kurulum_dosyası.deb ile kurulum yapabilirsiniz**

### **kurulan programın adını yazarak terminal ile çalıştırabilirsiniz**

### **#bu arada başka bir yerden program kuruyorsanız genelde kopyala yağıştır yapıyorsunuz**
### **örnek olarak https://snapcraft.io/ burası da güvenilir bir depodur tabi önce bu depoyu kurmanız gerekli**
### **//#- linux mint kullanıyorum ben**
### **#- sudo rm /etc/apt/preferences.d/nosnap.pref**
### **#- sudo apt update**
### **#- sudo apt install snapd**

